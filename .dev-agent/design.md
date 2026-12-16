# Design: SFTP knowledge-base sync connector on upstream 1.125.0

Refs fork issue #29. Dev-agent run `sftp-sync` (`.dev-agent/state.json`).
Base: `feat/sftp-sync-design` = upstream 1.125.0 (`dd2992550d`) plus one marker commit.
Contract for this run: `.dev-agent/requirements.md`.

## 0. How to read this document

Citations:

| Form | Meaning |
|---|---|
| `backend/app/x.py:12` | A line in the new work tree `/home/madany/agenticos-sftp` (1.125.0) |
| `old:sftp.py:762` | `/home/madany/agenticos-rework-sftp/backend/app/services/rag/connectors/sftp.py` on `feat/sftp-sync-connector` (`2387485c93`, base 1.27.0 `9fddeb0f0a`) |
| `old:<path>` | Any other path in that old work tree |
| `asyncssh connection.py:8243` | `backend/.venv/lib/python3.15/site-packages/asyncssh/` in the new tree, asyncssh 2.24.1 |
| `sftp-core.md §1` | `/home/madany/agenticos-studies/sftp-redo-1.125.0/reports/sftp-core.md` (also `sftp-surround.md`, `revision.md`, `README.md`) |
| `A22` | Amendment A22 in `/home/madany/repos/agenticos/.dev-agent/design-amendments.md` |
| `old design §X` | `/home/madany/repos/agenticos/.dev-agent/archive/sftp-sync-connector/design.md` |
| `real-servers.md`, `e2e-run.md` | Old run notes in `/home/madany/repos/agenticos/.dev-agent/` |

Names used in this document, one name per thing:

| Name | Thing |
|---|---|
| the connector | `SftpConnector` in `backend/app/services/rag/connectors/sftp.py` |
| the config | `SftpConfig`, the source's `config` JSONB |
| the SSH login | a vault secret of kind `ssh_credentials`, model `SshCredentialsSecret` |
| the host key | the pinned public host key in `SftpConfig.host_key` |
| the listing | the `RemoteListing` that `list_files` returns |
| the sync loop | `_sync_source` in `backend/app/worker/tasks/rag_tasks.py` |
| the allowlist | the setting `OUTBOUND_PRIVATE_ALLOWLIST`, read through `deployment_allowlist()` |
| Test connection | `SftpConnector.check()`, called by `SyncSourceService.check_connection` |
| L1, F1, F2, L2 | LSTAT before OPEN, FSTAT after OPEN, FSTAT after the reads, LSTAT after the reads |
| the in-process server | an asyncssh `SFTPServer` on loopback in the test's event loop |
| the whole-sync test | `backend/tests/integration/test_sftp_source_sync.py` |
| the key check | `backend/app/core/ssh_key_check.py`, run as a child process by its file path (section 4.3) |
| the check deadline | `CHECK_SECONDS`, the one deadline that every wait of Test connection shares (section 4.1.1) |

Facts probed for this design (read-only, in the new tree):

- `import asyncssh` costs 0.08 s in a fresh interpreter. An ed25519 public key parses in 0.04 s.
- `import app` runs only `backend/app/__init__.py`, which reads the version (0.03 s). `import app.core` also runs `backend/app/core/__init__.py`, which imports `app.core.config` and builds `settings`: 914 modules, 0.27 s, and `find_env_file` reads a `.env` in the working folder or its parent (`app/core/__init__.py:3`, `app/core/config.py:56-70`). So a child started with `-m app.core.<x>`, or one that imports any `app.core` module, loads the application settings.
- A file run by its path with `-I` runs no package initializer, and `-I` keeps its own folder out of `sys.path`. The old key-check module, copied to a scratch folder beside a decoy `logging.py` and run as `python -I <file>` in an empty environment, answered an ed25519 key in 0.11 s, loaded 66 modules, none of `app`, and did not import the decoy. Upstream runs `html_parse/_child.py` the same way, for the same reason (`workflows/nodes/html_parse/_child.py:11-13`, `_handler.py:128,314`).
- `asyncssh.connect()` builds its options again in an executor (`connection.py:7400-7407`, `9297-9299`), so `prepare` runs at each connect too: `getpass.getuser()` (`8236-8241`) and `saslprep` of the user name (`8322-8323`). asyncssh's `saslprep` refuses `us😀r` and `user‎` with `SASLPrepError`, a `ValueError`.
- Pydantic 2.14.4: the outermost model's `hide_input_in_errors` decides what `str()` of a `ValidationError` shows. An inner model's setting alone does not hide the input. A `ValidationError` raised in a model validator keeps its field location (`loc=('value', 'passphrase')`).
- The licence probe (current `python_license` against the ported SPDX rule, over every installed distribution) changes exactly four rows: `asyncssh` (new), `sniffio` (`MIT OR Apache-2.0`), `tqdm` (`MPL-2.0 AND MIT`), and `outcome`, which is not in the image.
- `packaging` 26.4 is locked (`backend/uv.lock:3297-3298`) and has `packaging.licenses._spdx.LICENSES` with 32 deprecated ids.

## 1. Scope and decisions

The requirements fix these decisions. This design does not reopen them.

| # | Decision, as a design rule |
|---|---|
| D1 | asyncssh `>=2.24.1` is a direct main dependency, as `asyncssh[bcrypt]>=2.24.1`. The connector calls it directly. No `mirage` code is shared. |
| D2 | An SSH login holds exactly one sign-in method: a private key with an optional passphrase, or a password, never both (user decision Q1, 2026-12-16, narrows requirement 7's "and/or"). A pasted key is opened in a child process at save time (`app/core/ssh_key_check.py`), with the old limits. |
| D3 | The revision is `f"{size}:{mtime}"` from the listing, whole seconds, compared for equality only. There is no settle window. The docs name the gap and the remedy (one run in `full`). Upstream's code comments that say an equal revision "is the same bytes" change to "is taken as unchanged". |
| D4 | `_fetch` returns `None`. A file whose state differs from the listing, or that changed while it was read, raises `ExternalServiceError`. The state is size and mtime (checked before the open and after the reads) and identity: owner, group and mode (checked at the open and again after the reads). Owner and group are compared with the listing. The mode is compared with L1, the LSTAT just before the OPEN, whose size and mtime are compared with the listing first: ProFTPD's `DirFakeMode`, a server variant the requirements name, puts a fake mode in the listing, so a mode compared with the listing would fail every file there (A28.1). A file that a directory listing confirms gone (`_gone`) raises `WithdrawnFile`. A folder that answers "no such file" confirms nothing unless the root still answers. No new shared exception. |
| D5 | Core rule, own commit: `StoredDocument.source_path` exists, and the sync loop's revision skip and `record_source_revision` act only when the stored document's `source_path` equals the listed file's. Dropbox behaviour does not change. |
| D6 | Private hosts go through the allowlist: `resolve_pinned_url(..., private_allowlist=deployment_allowlist())`, as `git.py` does. No new setting. The setting's comment and docs name SFTP as a reader. |
| D7 | A new host-bound secret kind `ssh_credentials`, modelled on `GitTokenSecret`. `SecretCreate` and `SecretUpdate` set `hide_input_in_errors=True`. Every refusal of our own in the kind carries no input (section 4.2). |
| D8 | A refused login, or a stored key that does not open, raises `SourceCredentialRefused`. A failed reconnect during the downloads stops the run. The sticky per-file `_refusal` cache goes. |
| D9 | `check()` signs in, verifies the host key and reads the root folder once, with shorter bounds than the sync's. One deadline, `CHECK_SECONDS`, bounds the name lookup, every dial and every request, so the check ends inside the API's 20 s limit (section 4.1.1). |
| D10 | `SftpConfig` has `extra="forbid"` and an SFTP-local extensions validator: at most 100 types, at most 16 characters each. SharePoint and the shared connector package do not change. |
| D11 | The licence script reads a valid SPDX `License` field (port of `591e9a6ea1`). The `tqdm` entry changes, an `asyncssh` entry is added, `THIRD_PARTY_NOTICES.md` is regenerated with `make licenses`. Own commit. |
| D12 | Out of this change: `Source.SFTP`, `docs/about/*`, README figures, S3, the sync-log colour fix, the shared A->B->A gap, SSRF address forms in `sanitize.py`. |

Hardening kept from the old design. Section 4.1.6 re-checks each item against asyncssh 2.24.1.

| # | Rule |
|---|---|
| K1 | `config=None` in the options and in `connect()` |
| K2 | `agent_path=None`, `agent_forwarding=False` |
| K3 | Explicit `client_keys` (the key, or `None` for a password) |
| K4 | Explicit `known_hosts` 7-tuple that holds only the host key |
| K5 | GSS off: `gss_host=None`, `gss_kex=False`, `gss_auth=False` |
| K6 | X.509 trust off: `x509_trusted_certs=None`, `x509_trusted_cert_paths=[]` |
| K7 | Dial each DNS-pinned address with `flags=socket.AI_NUMERICHOST` |
| K8 | `_call` aborts the connection before it waits for a cancelled request |
| K9 | LSTAT -> OPEN -> FSTAT -> reads -> FSTAT -> LSTAT, then CLOSE |
| K10 | Owner, group and mode identity check after OPEN, and again after the reads |
| K11 | Byte and count limits on the listing and on each file |
| K12 | No `get()`, `get(recurse=True)`, `mget()` or `copy()` |
| K13 | Every remote name goes through `_shown` before it reaches a sentence or a log line of the connector. The sync loop's per-file note writes the raw `remote_file.name` (`rag_tasks.py:2279-2282`). That is an upstream defect, recorded in `notes-for-user.md` and not changed here, so K13 does not cover that note |
| K14 | `source_path = sftp://<user>@<host>:<port><path>`, the port always written |

Other rules this design keeps from the project:

- No code, test or comment cites an amendment number or a design file (A31).
- No code comment cites the fork issue `#29`: in code a `#NNN` names an upstream issue. Upstream numbers stay (`#987`, `#2225`).
- No new page. SFTP is one more choice in the existing source wizard, so no onboarding or dashboard change (`AGENTS.md`, "Quality and scope").

## 2. Upstream contract on 1.125.0

Checklist from `sftp-core.md §2`, each line verified against the code.

| Contract item | Upstream evidence (1.125.0) | What SFTP does |
|---|---|---|
| Subclass `BaseSyncConnector`, set `CONNECTOR_TYPE`, `DISPLAY_NAME`, `SECRET_KIND`, `CONFIG_MODEL` | `backend/app/services/rag/connectors/__init__.py:142-160` | `"sftp"`, `"SFTP server"`, `SecretKind.SSH_CREDENTIALS`, `SftpConfig` |
| Write `list_files(config, credential) -> RemoteListing` | `__init__.py:162-177` | Login, connect, breadth-first walk. A partial walk answers `complete=False` with problems |
| Write `_fetch(file, dest_path, config, credential) -> None`, write only to `dest_path` | `__init__.py:201-209` | Reads `file.id`, writes `dest_path`, returns `None` |
| Never override `download_file`: it chooses `dest_path` with `destination_within` | `__init__.py:179-199`, `backend/tests/test_untrusted_remote_names.py:166-170` iterates the registry | Not overridden |
| `CONFIG_MODEL` finds documents and holds no credential | `docs/howto/add-sync-connector.md:67-81`, `backend/tests/test_sync_source_credentials.py:411-439` | Host, port, root, host key (a public value), subfolders, extensions. All drawable types |
| `validate_config`: `super()` first, then `model_validate`, first error as `ConfigRefusal(message, field)` | `__init__.py:255-269`, `sharepoint.py:544-562`, `git.py:260-288` | Same, then the address check in a thread |
| Credential arrives unsealed. `None` or another kind means `BadRequestError` | `rag_tasks.py:1280-1323` (`_connector_credential`), `rag_tasks.py:1917-1919` | `_login` refuses `None`, another kind, and a login bound to another host |
| `RemoteListing(files, complete, problems)`. Each problem counts as a failed file. Removal only on a complete listing | `__init__.py:49-66`, `rag_tasks.py:2084-2086`, `rag_tasks.py:1567-1574` | Bounds, unreadable folders and untyped entries set `complete=False`. Bad names add a problem and keep `complete` |
| `RemoteFile.source_path` is the dedup and removal key | `__init__.py:42`, `rag_tasks.py:2112-2116`, `rag_tasks.py:1578-1582` | `sftp://<pct-user>@<host>:<port><raw path>` |
| `RemoteFile.revision`: equal to the stored one skips the download, never in `full`, only with a stored document | `__init__.py:43-46`, `rag_tasks.py:2125-2137` | `size:mtime`, `None` without both or over the cap |
| After a download, an equal hash skips, and `record_source_revision` stores a new revision | `rag_tasks.py:2149-2170`, `ingestion.py:154-164` | Unchanged. The core rule (D5) adds the address condition |
| The stored revision is the listing's | `rag_tasks.py:2242` | The connector verifies that the bytes it wrote are the listed revision's, or raises (D4) |
| `WithdrawnFile` from `_fetch`: not a failure, left out of the listed set | `__init__.py:69-82`, `rag_tasks.py:2269-2272`, `rag_tasks.py:1581` | Raised when `_gone` confirms a deletion |
| `SourceCredentialRefused`: stops the run, removes nothing, flags the source | `__init__.py:85-93`, `rag_tasks.py:2265-2268`, `rag_tasks.py:2354-2355`, `rag_tasks.py:2444` | Refused login, key that does not open, on the first connect or a reconnect |
| `SourceChangedDuringSync`: stops the run with one sentence | `__init__.py:96-102`, `rag_tasks.py:2265-2268`, `rag_tasks.py:2351-2361` | A reconnect that fails for any other reason |
| A listing that succeeds clears an earlier credential refusal | `rag_tasks.py:2066-2069` | Nothing to do. A good login and listing clear the flag |
| Optional `check()`: the wizard offers Test connection only when overridden. 20 s limit, then `aclose`. Only an `AppException` becomes a finding (`sharepoint.py:695-702`): anything else is an HTTP 500 | `__init__.py:236-245`, `sync_source.py:63`, `sync_source.py:352-390`, `sync_source.py:1016`, route `api/routes/v1/knowledge_bases.py:601` | Implemented (D9). Every failure the check can meet is an `AppException` (section 4.1.4, `_connect`, `_options`, `_probe`) |
| Optional `remote_version()`, default `None` | `__init__.py:211-234` | Not overridden. Every run lists |
| Optional `aclose()`, called once in the sync's `finally`, after `check()` and after `validate_config` | `__init__.py:247-253`, `rag_tasks.py:2362-2363`, `sync_source.py:121-123`, `sync_source.py:384-385` | Closes the SSH connection with a bounded wait, safe twice |
| An `AppException` message reaches the sync log whole. Anything else is reduced to its type | `backend/app/services/rag/failures.py:74-104` | Every refusal is an `AppException` with our sentence. Server text goes to the log only. A local write failure (E40) and a stored config that no longer parses (E41) stay raw, as in upstream connectors |
| Per-file failure note is `"<name>: <sentence>"` | `rag_tasks.py:2273-2282` | Our sentences may name the file too, as SharePoint and Dropbox do (`sharepoint.py:671-679`, `dropbox.py:1054-1062`) |
| File cap is `settings.MAX_UPLOAD_SIZE_MB`, read at call time. Default is now 100 | `backend/app/core/config.py:177`, `sharepoint.py:671`, `dropbox.py:1054`, `git.py:475` | Read at call time in `_walk` and `_fetch` |
| Job limits: 4 h, 2 attempts, not cancellable by an admin. A user's cancel is checked between files | `backend/app/worker/jobs.py:848-856`, `rag_tasks.py:2094-2097` | Listing bound 1800 s. File bound read at call time from the cap, at least 1200 s (section 4.1.1) |
| Ingest pool memory watchdog | `backend/app/core/config.py:1116` (1536 MiB) | `LISTING_CONCURRENCY = 4` keeps a hostile listing under it (A28.2) |
| Register in `CONNECTOR_REGISTRY` | `__init__.py:272-299` | Append `sftp` after `dropbox` |
| Coverage include and ty override lists, same order | `backend/pyproject.toml:659-1756` (ty `include`), `backend/pyproject.toml:1816-2946` (coverage `include`), `backend/tests/test_coverage_gate.py:263-268` | `app/services/rag/connectors/sftp.py` after `dropbox.py` (lines 723 and 1880). `app/core/ssh_key_check.py` after `app/core/secret_kinds.py` (lines 687 and 1844) |
| Import heavy SDKs lazily | `backend/tests/test_import_cost.py:21-26` | `asyncssh` joins `DEFERRED` |
| Docs in four languages. `README.md` also has a Turkish translation that the i18n check gates (`make lint-backend` runs it, `Makefile:396`) | `AGENTS.md` "Documentation", `scripts/check_docs_i18n.py`, `scripts/docs_i18n.py:50` (`ROOT_EXTRA_LOCALES = {"README.md": ("tr",)}`) | Section 4.13 |

Two corrections to the study's line numbers: the revision skip is `rag_tasks.py:2125-2137` and the hash skip with `record_source_revision` is `rag_tasks.py:2149-2170`.

## 3. The map of old parts

Verdicts: PORT = copy with little change. ADAPT = keep the idea in a new shape. DROP = not carried over.
Function lists come from `grep -nE '^(class |def |async def |    def |    async def |[A-Z_]+ *[:=])'` on each old file.

### 3.1 `old:sftp.py` (1607 lines)

| Old part | Verdict | New home | Reason | Evidence |
|---|---|---|---|---|
| Module docstring (`old:sftp.py:1-91`) | ADAPT | `sftp.py` docstring | Keep the host binding, the address, `size:mtime` and its gap, the hardening, untrusted names, the key cost, the link race, `getpass`. Remove `fetch_file`, "returns the revision", `ChangedSinceListing`, `SYNC_ALLOWED_HOSTS`. In the link-race paragraph, the sentence "so it is compared only when that LSTAT's size or mtime is not the listing's" goes with the A30 branch (`old:sftp.py:69-72`): step 4 of `_fetch` now refuses such a file first. The `getpass` paragraph says that the connector names `LOGNAME` (E36). The bounds paragraph (`old:sftp.py:45-49`) says that one file's deadline grows with the cap from a floor of `FILE_SECONDS`. Add verify-or-raise, `WithdrawnFile`, the allowlist, Test connection and its deadline | `sftp-core.md §1` row 1, D3, D4, D6, A31 |
| Imports (`old:sftp.py:93-143`) | ADAPT | `sftp.py` | `spelled_host`, `STORED_CONFIG`, `saving`, `normalized_extensions`, `DEFAULT_EXTENSIONS`, `ChangedSinceListing` do not exist upstream. Import `deployment_allowlist`, `ssh_host`, `SourceCredentialRefused`, `SourceChangedDuringSync`, `WithdrawnFile`, `ConnectionCheck`, `ConfigurationError`, `getpass`, and `KEY_PARSE_ERRORS` from `app.core.ssh_key_check` | `__init__.py:69-139`, `sanitize.py:630-635`, `core/exceptions.py:250-258` |
| `CONNECT_SECONDS`, `KEEPALIVE_SECONDS`, `REQUEST_SECONDS` (`old:sftp.py:150-155`) | PORT | `sftp.py` | Per-connector bounds are upstream's norm. Add `CHECK_SECONDS`, `CHECK_CONNECT_SECONDS`, `CHECK_REQUEST_SECONDS`. Every bound is read from the module at call time, as the old `_call` and `aclose` read `REQUEST_SECONDS` (`old:sftp.py:870,1086,1094`), so a test that patches one after import reaches the wait (section 4.1.1) | `git.py:77-78`, D9 |
| `LISTING_SECONDS`, `FILE_SECONDS` (`old:sftp.py:158-159`) | ADAPT | `sftp.py` | `FILE_SECONDS` goes from 600 to 1200 and becomes the floor of the file deadline. The deadline is read at call time from the cap: `_file_seconds(cap)` = `max(FILE_SECONDS, math.ceil(cap / MIN_BYTES_PER_SECOND))`, with `MIN_BYTES_PER_SECOND = 85 * 1024`, the old floor rate (section 4.1.1). An operator can raise `MAX_UPLOAD_SIZE_MB` without a bound (`config.py:177`), and a fixed deadline would then fail every large file | `config.py:177`, `old:backend/app/core/config.py:108`, old design §Constants |
| `LISTING_CONCURRENCY` (`old:sftp.py:165`) | PORT | `sftp.py` | Four readers bound the decode memory under the ingest watchdog | A28.2, `config.py:1116` |
| `CHUNK_BYTES` (`old:sftp.py:167`) | PORT | `sftp.py` | OpenSSH's read size | old design §Constants |
| `MAX_DEPTH`, `MAX_FOLDERS`, `MAX_NAMES`, `MAX_FILES` (`old:sftp.py:170-173`) | PORT | `sftp.py` | Guards against a hostile server | old design §Bounds |
| `MAX_NAME_BYTES`, `MAX_PATH_BYTES` (`old:sftp.py:177-178`) | PORT | `sftp.py` | Bounded name and path size | A20.10 |
| `MAX_LISTED_BYTES` (`old:sftp.py:188`) | PORT | `sftp.py` | Listing memory budget | A21, A24.2 |
| `_REGULAR`, `_DIRECTORY`, `_SYMLINK`, `_UNKNOWN` (`old:sftp.py:192-195`) | PORT | `sftp.py` | asyncssh 2.24.1 still uses 1, 2, 3, 5 (probed `asyncssh.constants.FILEXFER_TYPE_*`) | old design §Constants |
| `_HOST_KEY_TYPES`, `_SCHEMES`, `_MIB` (`old:sftp.py:197-206`) | PORT | `sftp.py` | Unchanged need | old design §SftpConfig |
| `_KEY_TYPE`, `_PUBLIC_KEY_LINE`, `_PORT_IN_HOST` (`old:sftp.py:210-214`) | PORT | `sftp.py` | Host key paste rules | A3 |
| `_NOT_A_HOST`, `_NOT_A_HOST_KEY` (`old:sftp.py:216-223`) | ADAPT | `_NOT_A_HOST_KEY` in `sftp.py`, the host sentence in `ssh_host` | One host spelling rule for the config and the SSH login | section 4.2 |
| `_CONTROL` (`old:sftp.py:225`) | PORT | `sftp.py` | C0, DEL, C1, U+2028, U+2029 | A24.4 |
| `_shown` (`old:sftp.py:228`) | PORT | `sftp.py` | Upstream has no shared control-character escaper (`web.py:224` `_shown` only shortens a URL) | `sftp-core.md §1`, A20.14, A26.2 |
| `_listed_hosts` (`old:sftp.py:244`) | DROP | none | `SYNC_ALLOWED_HOSTS` is gone. `resolve_pinned_url` takes `private_allowlist` | D6, `sanitize.py:291-296` |
| `class SftpConfig` (`old:sftp.py:261`) | ADAPT | `SftpConfig` | Add `model_config = ConfigDict(extra="forbid")` | D10, `odoo.py:26`, `slack.py:24` |
| `SftpConfig` fields (`old:sftp.py:273-299`) | PORT | `SftpConfig` | `host`, `port` (`ge=1`), `root_path`, `host_key` (`x-textarea`), `include_subfolders`, `extensions` | `add-sync-connector.md:400-407`, `sanitize.py:400` |
| `SftpConfig._host` (`old:sftp.py:303`) | ADAPT | `SftpConfig._host` | Calls `ssh_host` in `secret_kinds.py` in place of the fork's `spelled_host`. A name whose IDNA 2003 and IDNA 2008 spellings differ is refused | `secret_kinds.py:459-471`, `sanitize.py:207-217`, `sftp-core.md §1` row `_host` |
| `SftpConfig._root_path` (`old:sftp.py:318`) | PORT | same | Absolute, no `..`, no control character, leading `//` folded, at most 1024 | A17, A19, A24.4 |
| `SftpConfig._host_key` (`old:sftp.py:340`) | PORT | same | Stricter than Mirage's check. Catches `KEY_PARSE_ERRORS` | A2, A3, A12, A20.2, `sftp-core.md §1` |
| `SftpConfig._extensions` (`old:sftp.py:380`) | ADAPT | same | A local validator with the bounds, applied always. No `STORED_CONFIG`: no stored SFTP config exists | D10, A26.1, A29.3, `sharepoint.py:215-230` |
| `SftpConfig.server` (`old:sftp.py:383`) | PORT | same | IPv6 in brackets | old design §SftpConfig |
| `SftpConfig.url` (`old:sftp.py:388`) | PORT | same | Port always written | `sanitize.py:400` |
| `SftpConfig.authority` (`old:sftp.py:397`) | PORT | same | Percent-encoded user | K14 |
| `class _Stat`, `_Stat.of`, `_Stat.revision` (`old:sftp.py:407-427`) | PORT | same | Type, size, mtime. `size:mtime` | D3 |
| `_Stat.moved_from` (`old:sftp.py:429`) | ADAPT | same | Now also used for L1 against the listing (section 4.1.4) | D4 |
| `class _Identity`, `of`, `differs` (`old:sftp.py:437-469`) | PORT | same | Owner, group, mode identity | A25, A28.1 |
| `class _Listed` (`old:sftp.py:472`) | PORT | same | What the listing said of one file | A25 |
| `_UNLISTED` (`old:sftp.py:480`) | PORT | same | A file `_fetch` is given without a listing (tests only) | old code |
| `class _Target` (`old:sftp.py:484`) | ADAPT | same | Path, shown name, account, deadline, and a new field `seconds`: the length of this file's deadline, which the E31 sentence names. Docstring: "`deadline` is when `FILE_SECONDS` runs out" (`old:sftp.py:487-490`) becomes "`deadline` is when the file's own `seconds` run out" | old code, section 4.1.4 step 2 |
| `class _Walk` and fields (`old:sftp.py:499-527`) | PORT | same | Shared walk state | A10, A21, A28.2 |
| `_Walk.stop` (`old:sftp.py:529`) | PORT | same | One problem, `complete=False` | old design §Listing |
| `_Walk.past_deadline` (`old:sftp.py:542`) | PORT | same | Time check before each folder and entry | A10 |
| `_Walk.note` (`old:sftp.py:549`) | PORT | same | Bad names keep the listing complete. Untyped entries do not | A14, old design finding 6 |
| `_Walk.unreadable` (`old:sftp.py:584`) | PORT | same | Unreadable folder is a problem, `complete=False` | `sharepoint.py:636-643` |
| `_Walk.listing` (`old:sftp.py:590`) | PORT | same | `complete` is the walk's, not `not problems`. Diverges from SharePoint and Dropbox on purpose: a bad name cannot be a document | `sharepoint.py:643`, `dropbox.py:895`, `sftp-core.md §1` row `_Walk` |
| `_date` (`old:sftp.py:601`) | PORT | same | An mtime a datetime cannot hold | A18 |
| `_remote_file` (`old:sftp.py:615`) | PORT | same | No revision over the cap, so the file reaches `_fetch` and fails visibly | `revision.md` H5 |
| `_megabytes` (`old:sftp.py:632`) | PORT | same | Sentence helper | old code |
| `_readable` (`old:sftp.py:636`) | ADAPT | same | Not regular is a failure. Over the cap is `BadRequestError`. Docstring: "would have the file skipped on every run" (`old:sftp.py:639-641`) becomes "taken as a deletion, would have the file's document removed" | old design finding 2, D4 |
| `_scandir` (`old:sftp.py:663`) | PORT | same | `scandir` is an async generator whose `finally` awaits CLOSE | asyncssh `sftp.py:5578-5621` |
| `class SftpConnector`, class attributes (`old:sftp.py:673-688`) | ADAPT | same | Same four attributes. Docstring: the sentence "A connect that failed is not tried again: its refusal is kept for the rest of the sync" (`old:sftp.py:679-683`) becomes "A reconnect that fails stops the sync, so one sync sends one refused login at most" | `__init__.py:152-160`, D8 |
| `SftpConnector.__init__` (`old:sftp.py:690`) | ADAPT | same | Drop `_refusal`. Add `_deadline` (the check deadline, and the mode: `None` in a sync) and `_connected` | D8, D9 |
| `validate_config` (`old:sftp.py:712`) | ADAPT | same | `private_allowlist=deployment_allowlist()` in place of `trusted_hosts` | D6, `git.py:276-288` |
| `list_files` (`old:sftp.py:740`) | ADAPT | same | Parse, login, client, walk. Docstring `Raises:` (`old:sftp.py:749-756`): a refused login and a key that does not open are `SourceCredentialRefused`, and `ConfigurationError` names `LOGNAME` (E36) | `__init__.py:162-177`, D8 |
| `_fetch` (`old:sftp.py:762`) | ADAPT | same | Returns `None`. L1 is checked against the listing. The identity is checked again at F2. The file deadline comes from the cap. A change is `ExternalServiceError`. A deletion is `WithdrawnFile`. The rest of the chain stays | D4, `__init__.py:201-209`, `revision.md` Q3 |
| `aclose` (`old:sftp.py:859`) | ADAPT | same | The wait is bounded by `self._request_seconds()`, the request bound of the mode, so the `aclose` after Test connection adds 3 s at most | D9, `sync_source.py:384-385` |
| `_parse` (`old:sftp.py:874`) | ADAPT | same | Keep the per-sync cache. Drop `context=STORED_CONFIG` | `sftp-core.md §1` row `_parse` |
| `_login` (`old:sftp.py:891`) | PORT | same | Kind and host binding before anything is resolved | `git.py:554-562` |
| `_options` (`old:sftp.py:921`) | ADAPT | same | Takes the connect bound as an argument. Hardening unchanged. Asks `getpass.getuser()` first (E36). Raises our refusals itself: `KEY_PARSE_ERRORS` are caught only around `import_private_key` (E11), and a login that fails its re-parse is a refusal of its own (E11). The old catch around the whole call read a `SASLPrepError` (a `ValueError`) of the user name as a key that does not open | K1-K6, D9, A12, asyncssh `connection.py:8236-8241,8322-8323` |
| `_refused` (`old:sftp.py:985`) | ADAPT | same | `PermissionDenied` becomes `SourceCredentialRefused`. Trivial auth stays a `BadRequestError`. The `KEY_PARSE_ERRORS` branch goes: `_options` raises E11 | D8, asyncssh `connection.py:2642-2643` |
| `_drop` (`old:sftp.py:1036`) | PORT | same | Abort and forget | old code |
| `_forget` (`old:sftp.py:1042`) | PORT | same | Forget the connection and its session watcher | old code |
| `_call` (`old:sftp.py:1050`) | ADAPT | same | Bound `self._left(self._request_seconds())`: the request bound of the mode, read at call time, cut to what is left of the check deadline in Test connection | K8, D9 |
| `_client` (`old:sftp.py:1114`) | ADAPT | same | No sticky refusal. A failed reconnect raises `SourceCredentialRefused` or `SourceChangedDuringSync` | D8, `sftp-core.md §1` row `_client` |
| `_connect` (`old:sftp.py:1149`) | ADAPT | same | Allowlist argument. Key opened once a sync. Each pinned IP dialled numerically. The timeout sentence names the dial bound of the mode (`self._connect_seconds()`), not always `CONNECT_SECONDS`. In Test connection the name lookup and each dial wait at most what is left of the check deadline. Any other `Exception` from `asyncssh.connect` is E13, so a reconnect that fails in any way stops the sync | D6, K7, A26.6, D9, asyncssh `connection.py:1435-1446,1574-1578` |
| `_start` (`old:sftp.py:1216`) | PORT | same | SFTP v3, names as bytes | asyncssh `connection.py:5773-5777` |
| `_walk` (`old:sftp.py:1238`) | PORT | same | Four readers, queue bounded, sorted result | A28.2, A20.10 |
| `_visit` (`old:sftp.py:1295`) | PORT | same | Root refusal raises, a subfolder refusal is a problem | old design §Listing |
| `_read_folder` (`old:sftp.py:1312`) | PORT | same | Names before types, links skipped, extension filter | A14, A11 |
| `_root_refused` (`old:sftp.py:1395`) | ADAPT | same | `SFTPNotADirectory` (MINA, code 19) joins "no such folder" | `real-servers.md` "Suggestions", A20.15 |
| `_ask` (`old:sftp.py:1424`) | ADAPT | same | "No such file" now becomes `WithdrawnFile` or `ExternalServiceError` through `_unread` | D4, A4, A11, A19 |
| `_read` (`old:sftp.py:1459`) | ADAPT | same | Chunked reads, stop at size, cap, deadline. The deadline sentence names the file's own deadline: `f"{target.name} did not download within {target.seconds:g} seconds."` in place of `FILE_SECONDS` (`old:sftp.py:1484-1487`), and the docstring's `Raises:` says "the file's deadline passed" in place of "`FILE_SECONDS` passed" (`old:sftp.py:1479`). At a 500 MB cap the deadline is 6024 s, and the old sentence would say 1200 | A26.4, K11, section 4.1.1 |
| `_close` (`old:sftp.py:1502`) | PORT | same | Close never fails the file | A7 |
| `_unread` (`old:sftp.py:1518`) | ADAPT | same | Returns `WithdrawnFile` when `_gone`, else `ExternalServiceError` | D4, `sftp-core.md §1` row `_ask, _unread` |
| `_gone` (`old:sftp.py:1528`) | ADAPT | same | One parent listing per folder per sync. Docstring: "taken for a deletion, that file would be skipped on every run" (`old:sftp.py:1531-1533`) becomes "taken for a deletion, its document would be removed" | A20.11, A24.3, D4 |
| `_names_in` (`old:sftp.py:1559`) | ADAPT | same | Bytes compare, hashes kept, bounded. A folder that answers "no such file" holds nothing only while the root still answers: one STAT of the root through `_call`. STAT, not LSTAT: the walk opens the root with OPENDIR, which follows a link (`old:sftp.py:1312-1330`), and STAT follows it too (`sftp.stat`, `follow_symlinks=True` by default, asyncssh `sftp.py:5067-5094`), so a root that is a link to a folder answers a folder. LSTAT of such a root answers the link (type 3) on OpenSSH, SFTPGo and MINA (`real-servers.md` table, row "LSTAT of `link-to-file.txt`"). Else the file's state cannot be said (E29). The old rule "a folder that is gone holds nothing" (`old:sftp.py:1567-1568,1595-1596`) turned a root removed after the listing into a `WithdrawnFile` for every later file, and the sync loop now removes withdrawn files' documents (`rag_tasks.py:2269-2272,1578-1582`) | A15, A19, D4 |

### 3.2 `old:backend/app/services/ssh_key_check.py` (142 lines)

| Old part | Verdict | New home | Reason | Evidence |
|---|---|---|---|---|
| The module as a whole (child, stdin JSON, stdout JSON) | ADAPT | `backend/app/core/ssh_key_check.py`, run as `python -I <its path>` | Keys and passwords (D2). In `app/core`, so `secret_kinds.py` imports it without a core-to-services import (`grep 'from app.services' app/core/*.py` gives only `config.py:1559`). Run by its path, not `-m`: any `app.core` import runs `app/core/__init__.py`, which builds `settings` (section 0). That is upstream's own pattern for a child in a package with a heavy initializer (`html_parse/_child.py:11-13`, `_handler.py:128,314`). The child still imports nothing of the application (A22.1, probed in section 0) | A22, `sftp-core.md §1` row `ssh_key_check.py`, C-11 |
| Module docstring (`:1-21`) | ADAPT | same | States the threat (GIL-held RSA validation, KDF cost). "The parent runs `python -I -m app.services.ssh_key_check`" becomes "`python -I <this file>`", with the reason: `app.core`'s initializer builds `settings` | A22 |
| `MAX_RSA_BITS` (`:29`) | PORT | same | RSA at most 4096 bits | A22.2 |
| `MAX_RSA_PRIME_GAP_BITS` (`:37`) | PORT | same | Balanced primes | A26.7 |
| `KEY_PARSE_ERRORS` (`:46`) | PORT | same, imported by `secret_kinds.py` and `sftp.py` | The fuzzed catch set | A12, A20.2, A26.7 |
| `class KeyReport` (`:70`) | PORT | same | The child's answer | A22 |
| `KeyReport.rsa_too_large` (`:85`) | PORT | same | | A22.2 |
| `KeyReport.rsa_unbalanced` (`:90`) | PORT | same | | A26.7 |
| `KeyReport.on_a_security_key` (`:95`) | PORT | same | An `sk-` key cannot sign from the worker | A26.7 |
| `inspect` (`:100`) | PORT | same | Unsafe-skip first import, then validated re-import from PKCS#8 for RSA. asyncssh 2.24.1 still has `unsafe_skip_rsa_key_validation` and `export_private_key(format_name)` (probed signatures) | A32.1 |
| `main` (`:134`) | PORT | same | Reads stdin, writes stdout. The `if __name__ == "__main__":` guard stays, and a test runs the file as `__main__` (section 7.2) | A22.1 |

### 3.3 Old non-test files the old branch changed

| Old part | Verdict | New home | Reason | Evidence |
|---|---|---|---|---|
| `old:CHANGELOG.md` (5 entries) | ADAPT | `CHANGELOG.md` `[Unreleased]` | Rewrite for this change. No `fetch_file`, no `SYNC_ALLOWED_HOSTS`, no colour fix | `CHANGELOG.md:20` |
| `old:README.md`, `.de`, `.es`, `.pl` | ADAPT | the two connector lines in each, and in `README.tr.md` | Name SFTP. Drop the old count and figure edits. The Turkish README is gated too (`scripts/docs_i18n.py:50`), and the old branch had no edit for it | `README.md:378,410`, `README.de.md:380,412`, `README.tr.md:382,414`, D12, `sftp-surround.md §2.7` |
| `old:THIRD_PARTY_NOTICES.md` | ADAPT | regenerated | `make licenses` writes it | D11, `Makefile:789-793` |
| `old:backend/app/commands/data_protection.py` (`SYNC_ALLOWED_HOSTS` row) | DROP | none | The setting is gone. The report already prints the allowlist | `sftp-surround.md §1` row 4 |
| `old:backend/app/core/catalog/services.json` (`sftp` entry) | ADAPT | same file | Keep id, label, category, kind, `help_url`, description. Omit `icon`: the vault draws a service mark for `sftp` (section 4.10) | A9, `secret_purposes.py:64-69`, `provider-icon.tsx:32-58,120-121` |
| `old:backend/app/core/config.py` `_unlistable`, `_unlistable_refusal`, `_refuse_unlistable` (`:30-84`) | DROP | none | Upstream replaced that area with `parse_private_allowlist` | `sanitize.py:574-627`, `config.py:1489-1501` |
| `old:backend/app/core/config.py` `SYNC_ALLOWED_HOSTS`, `validate_sync_allowed_hosts` (`:958-962`) | DROP | none | D6 | `config.py:1478-1489` |
| `old:backend/app/core/sanitize.py` `spelled_host` (`:214`) | ADAPT | `ssh_host` in `secret_kinds.py` | One spelling for the config host and the login's bound host, next to the vault's own host rule | `secret_kinds.py:459-471`, `sftp-surround.md §1` row 3d |
| `old:backend/app/core/sanitize.py` `resolve_pinned_url` docstring (SFTP as a `trusted_hosts` caller) | DROP | none | The parameter does not exist | `sanitize.py:291-296` |
| `old:secret_kinds.py` module docstring entry | ADAPT | `secret_kinds.py:10-67` | Add `ssh_credentials` with the binding and the save-time key check | `sftp-surround.md §2.2` |
| `old:secret_kinds.py` `SecretKind.SSH_CREDENTIALS` (`:107`) | PORT | `secret_kinds.py:100-120`, after `GIT_TOKEN` | Column is `String(32)`, no migration | old design §secret_kinds |
| `old:secret_kinds.py` imports of `spelled_host` and `ssh_key_check` | ADAPT | `secret_kinds.py` imports | `spelled_host` gone. `KEY_PARSE_ERRORS`, `MAX_RSA_BITS`, `KeyReport` come from `app.core.ssh_key_check`, a core module, so core imports nothing from `app.services` | A22, section 3.2 |
| `old:secret_kinds.py` `_BOUND_HOST_PATTERN`, `_bound_host_allows`, `GitTokenSecret` refactor (`:294-349`) | DROP | none | Do not touch `GitTokenSecret`. The SSH login has its own `allows` | `secret_kinds.py:323-363`, D7 |
| `old:secret_kinds.py` `MAX_KEY_ROUNDS`, `MAX_KEY_ITERATIONS`, `MAX_PRIVATE_KEY_CHARACTERS`, `MAX_PASSWORD_CHARACTERS`, `_LENGTH_LIMITS`, `MAX_PBKDF2_KEY_BYTES` (`:351-404`) | PORT | `secret_kinds.py` | Cheap header ceilings and field length limits | A20.1, A22.3, A29.1 |
| `old:secret_kinds.py` refusal sentences (`:406-430`) | PORT | `secret_kinds.py` | Our words for each key refusal | A20.1, A26.7 |
| `old:secret_kinds.py` `_OPENSSH_MAGIC`, `_READABLE_BLOCKS` (`:432-439`) | PORT | `secret_kinds.py` | Block label checked before asyncssh builds its pattern | A22.3, A20.2 |
| `old:secret_kinds.py` `_KeyHeader` (`:441`) | PORT | same | | A20.1 |
| `old:secret_kinds.py` `_pbe_work` (`:446`) | PORT | same | PBKDF2 ceiling and key length | A22.3 |
| `old:secret_kinds.py` `_first_private_key_line` (`:472`) | PORT | same | Mirrors asyncssh's block finder | A22.3 |
| `old:secret_kinds.py` `_key_header` (`:485`) | PORT | same | Uses `asyncssh.public_key._match_next`, `asyncssh.asn1.der_decode`, `asyncssh.packet.SSHPacket`, all present in 2.24.1 (probed) | A20.1, A22.3 |
| `old:secret_kinds.py` `_key_header_refusal` (`:558`) | PORT | same | | A32.3 |
| `old:secret_kinds.py` `_refused_on` (`:581`) | ADAPT | same | Field-located refusal with `input=None` still works on pydantic 2.14.4 (probed). It also takes an empty location, for use in a field validator, where the error keeps the field's own location (probed) | A32.3, section 4.2 |
| `old:secret_kinds.py` `_HOST_AND_PORT`, `_NOT_A_BOUND_HOST` (`:603-608`) | PORT | same | `host[:port]` with IPv6 in brackets | `GitTokenSecret.host` shape |
| `old:secret_kinds.py` `class SshCredentialsSecret` (`:610`) | ADAPT | same | Model on `GitTokenSecret`, keep every field rule. Host spelling through `ssh_host` | D7, section 4.2 |
| `SshCredentialsSecret.hint` (`:700`) | PORT | same | Last four characters of the user name | `secret_kinds.py:167-181` |
| `SshCredentialsSecret.allows` (`:703`) | ADAPT | same | Own body, no shared helper with `GitTokenSecret` | D7 |
| `SshCredentialsSecret.opening_refusal` (`:713`) | PORT | same | Reads the child's report | A22, A26.7 |
| `SshCredentialsSecret._short_enough_to_read` (`:736`) | ADAPT | same | Length before decode. Raised through `_refused_on`, not as a `PydanticCustomError`, whose `input` is the over-long secret | A29.1, section 4.2 |
| `SshCredentialsSecret._spelled_as_a_source_host` (`:751`) | ADAPT | same | Calls `ssh_host` | section 4.2 |
| `SshCredentialsSecret._one_method_and_a_key_that_can_be_read` (`:778`) | ADAPT | same | Exactly one of key and password (user decision Q1). The one-method refusal goes through `_refused_on` in place of a bare `ValueError` (`old:secret_kinds.py:786-787`), so it carries no input (section 4.2) | old design test 22, `user-decisions.md` |
| `old:secret_kinds.py` `StorableSecret`, `TypedSecret`, `SecretValue` entries | PORT | `secret_kinds.py:905-978` | Every union lists every kind | `sftp-surround.md §2.2` |
| `old:secret_kinds.py` `_STORABLE_ADAPTER` with `hide_input_in_errors` (`:1018`) | PORT | `secret_kinds.py:982` | Outermost setting decides (probed) | A1, A20.3 |
| `old:secret_kinds.py` `_KIND_MODELS`, `_KIND_LABELS` entries (`:1095`, `:1133`) | PORT | `secret_kinds.py:1068-1166` | Label and description | `test_secrets.py:80-87` |
| `old:backend/app/schemas/rag.py` `RAGSyncLogItem.error_message` description | DROP | none | Belongs to the colour fix | D12, `revision.md` row 2 |
| `old:backend/app/schemas/secret.py` `hide_input_in_errors` on `SecretCreate`, `SecretUpdate` | PORT | `schemas/secret.py:33,81` | Required by D7 | A1, probe in section 0 |
| `old:organization_secret.py` `KEY_CHECK_SECONDS`, `MAX_CONCURRENT_KEY_CHECKS`, `_KEY_CHECKS_BUSY`, `_KEY_CHECK_COMMAND`, `_key_check_gates`, `_key_check_gate` (`:68-104`) | ADAPT | `organization_secret.py` | Child budget and per-loop gate. `_KEY_CHECK_COMMAND` becomes `(sys.executable, "-I", str(Path(ssh_key_check.__file__)))` (section 4.3) | A22.1, A26.8 |
| `old:organization_secret.py` `_open_in_a_child` (`:107`) | PORT | same | stdin only, killed on timeout or cancel, reaped shielded | A22.1, `html_parse/_handler.py:288-292` |
| `old:organization_secret.py` `_refuse_a_key_that_does_not_open` (`:734`) | PORT | same | After authorization, before sealing | A20.1, A22.1 |
| `old:organization_secret.py` call sites in `create` (`:314`) and `update` (`:384`) | ADAPT | `create` after `_refuse_duplicate_name` (`organization_secret.py:318`), `update_reporting` right after `_refuse_kind_change` (`organization_secret.py:449`), before the budgets block (`:450-460`) | Upstream moved rotation into `update_reporting`. Before the budgets block, so no child runs while `hold_subject` keeps the pricing advisory lock (`db/locks.py:186-201`) | `organization_secret.py:391-470` |
| `old:connectors/__init__.py` `RemoteFile` docstring and `revision` field | DROP | none | Upstream has the field (`__init__.py:43-46`). Its comment is softened instead (D3, section 4.7) | `revision.md` row 4a |
| `old:connectors/__init__.py` `ChangedSinceListing` (`:102`) | DROP | none | D4: a change is `ExternalServiceError`, a deletion `WithdrawnFile` | `revision.md` Q3 |
| `old:connectors/__init__.py` `FetchedFile` (`:124`), `fetch_file` (`:258`), `_fetch -> str \| None` | DROP | none | Upstream kept `download_file` and `_fetch -> None` | `__init__.py:179-209`, `revision.md` row 3 |
| `old:connectors/__init__.py` `DEFAULT_EXTENSIONS`, `MAX_EXTENSIONS`, `MAX_EXTENSION_CHARACTERS`, `_EXTENSION`, `normalized_extensions` (`:163-218`) | ADAPT | `sftp.py`, local | D10 | `sftp-surround.md §1` row 1 |
| `old:connectors/__init__.py` `STORED_CONFIG`, `saving` (`:168-180`) | DROP | none | No stored SFTP config exists | A29.3, `sftp-core.md §3.4` |
| `old:connectors/__init__.py` registry line (`:364`) | PORT | `__init__.py:297-299`, append | | `sftp-surround.md §1` row 6 |
| `old:backend/app/services/rag/connectors/object_store.py` docstring rename | DROP | none | No rename | `revision.md` row 3 |
| `old:backend/app/services/rag/connectors/sharepoint.py` shared extensions | DROP | none | D10 | `sftp-surround.md §1` row 1 |
| `old:backend/app/services/rag/filters.py` `Source.SFTP` (`:74`) | DROP | none | D12 | `filters.py:60-74` |
| `old:backend/app/services/rag/ingestion.py` `StoredDocument.source_path` (`:54`) | ADAPT | `ingestion.py:59-83` | The core rule (D5) | `revision.md` row 4b |
| `old:ingestion.py` `StoredDocument.revision`, `restamp_revision` (`:139`), `ingest_file(revision=)` | DROP | none | Upstream has `source_revision`, `record_source_revision`, `ingest_file(source_revision=)` | `ingestion.py:72,154-164,220,306` |
| `old:backend/app/services/rag/models.py` `DocumentMetadata.revision` (`:77`) | DROP | none | Upstream `source_revision` | `models.py:169` |
| `old:backend/app/services/rag/vectorstore.py` `restamp_document_revision` (`:154`, `:1072`) | DROP | none | Upstream `set_source_revision`, scoped by `VectorScope` | `vectorstore.py:191-197,1438-1459` |
| `old:vectorstore.py` key order in `_group_documents` | DROP | none | No parser key can collide today | `revision.md` row 4c |
| `old:rag_tasks.py` revision skip at the document's own address (`:1410-1416`) | ADAPT | `rag_tasks.py:2129-2134` | D5, one added condition | `revision.md` Q1, H4 |
| `old:rag_tasks.py` restamp gate (`:1447-1457`) | ADAPT | `rag_tasks.py:2157-2161` | D5, one added condition | `revision.md` H4 |
| `old:rag_tasks.py` stored revision from the download (`:1515`) | DROP | none | D4: the connector verifies, the loop stores the listing's | `rag_tasks.py:2242` |
| `old:rag_tasks.py` `ChangedSinceListing` branch and note (`:1317`, `:1535`) | DROP | none | D4 | `revision.md` Q3 |
| `old:backend/app/services/sync_source.py` `_CREDENTIAL_FIELDS` (`:46`) | ADAPT | `sync_source.py:60-67` | Add `password`, `private_key`, `passphrase` (the study marks it KEEP). Rename and put the comment back over the set. The set is read for every connector, so the effect reaches every connector (section 4.8) | `README.md` (study) row, `sync_source.py:60-95` |
| `old:backend/pyproject.toml` main dependency | PORT | `pyproject.toml:11-250` | D1. Drop the fork's `(#29)` | `sftp-surround.md §2.1` |
| `old:pyproject.toml` coverage and ty entries (`sftp.py`, `ssh_key_check.py`) | ADAPT | new positions | Same order in both lists. `app/core/ssh_key_check.py` after `app/core/secret_kinds.py`, `sftp.py` after `dropbox.py` | `pyproject.toml:687,723,1844,1880` |
| `old:backend/uv.lock` | ADAPT | re-lock | asyncssh 2.24.1 already locked. The lock records the new requirement | `uv.lock` (`asyncssh` 2.24.1) |
| `old:scripts/license_inventory.py` | PORT | `scripts/license_inventory.py:61-67,200-210,665-683` | Still misreads asyncssh (probed) | D11, A20.7, A23 |
| `old:licenses/policy.toml` `tqdm` | PORT | `licenses/policy.toml:112-116` | Probe: `MPL-2.0 AND MIT` | D11 |
| `old:licenses/policy.toml` `asyncssh` | ADAPT | after `tqdm` | Name the new modules that import asyncssh | D11 |
| `old:frontend/src/components/rag/connector-icon.tsx` | PORT | `connector-icon.tsx:3,39` | Line unchanged upstream | `sftp-surround.md §1` row 13 |
| `old:frontend/src/components/rag/sync-source-logs.tsx` | DROP | none | Colour fix | D12 |
| `old:frontend/src/types/secrets.ts` | PORT | `types/secrets.ts:13-31` | Hand-kept union | `sftp-surround.md §1` row 14 |
| `old:docs/about/*` (20 files) | DROP | none | D12 | `sftp-surround.md §2.7` |
| `old:docs/architecture.*` (`fetch_file`) | DROP | none | No rename | `revision.md` row 3 |
| `old:docs/assets/readme/figures.html`, three `.webp` | DROP | none | D12 | `sftp-surround.md §2.7` |
| `old:docs/configuration.*` (`SYNC_ALLOWED_HOSTS` row) | ADAPT | `docs/configuration.md:74` and translations | Name SFTP in both reader lists of the cell: "Read by ..." and "wherever the name is resolved (...)" | D6 |
| `old:docs/file-processing.*` | ADAPT | section 4.13 | Rewrite against current text | `file-processing.md:2044-2049,2145-2148,2163-2165,2322-2337` |
| `old:docs/howto/add-sync-connector.*` | DROP | none | The old edits renamed `fetch_file`, which does not happen. The new edit is one clause, by user decision Q3: the `RemoteFile.revision` bullet (`add-sync-connector.md:117-120`) and its three translations say "stored at the file's own address" (section 4.13) | section 9 Q3, `user-decisions.md`, `revision.md` row 3 |
| `old:docs/howto/configure-sync-sources.*` | ADAPT | rewrite the SFTP parts | The page is 1305 lines now | `sftp-surround.md §1` row 15 |
| `old:docs/licenses.*` | ADAPT | section 4.13 | New row and evidence sentence | `docs/licenses.md:50,109` |
| `old:docs/secrets.*` | ADAPT | section 4.13 | Kind row and paragraph | `docs/secrets.md:104-106,134-170` |

### 3.4 Old test files the old branch changed

| Old part | Verdict | New home | Reason | Evidence |
|---|---|---|---|---|
| `old:tests/test_sftp_connector.py` helpers: `_line`, `_echoes`, `_config`, `_without`, `_login`, `_key_login`, `_corrupted_line`, `_config_model`, `_remote_file`, `_file`, `_folder`, `_Sftp`, `_Connection`, `_Dialler`, `worker_home` (`:66-340`) | PORT | `backend/tests/test_sftp_connector.py` | Same asyncssh, same shapes | asyncssh 2.24.1 in both locks |
| `old:tests/test_sftp_connector.py` `_pin` (`:171`) | ADAPT | same | Fake `resolve_pinned_url` takes `private_allowlist`, and records it | `sanitize.py:291-296` |
| `old:tests/test_sftp_connector.py` `_resolve_to` (`:198`) | PORT | same | Patches `app.core.sanitize.socket.getaddrinfo` | `sanitize.py:446` |
| `TestWhatTheFormAccepts` (`:342-805`), 12 tests | PORT 10, ADAPT 2 | same | ADAPT: the IDNA test (`ssh_host` rule) and `test_validate_config_refuses_a_host_inside_the_network_on_the_host_field` (allowlist argument) | section 4.2, D6 |
| `TestTheAddress` (`:806-870`), 3 tests | PORT | same | Address rule unchanged | K14 |
| `TestTheCredential` (`:872-973`), 2 tests | ADAPT | same | `fetch_file` becomes `download_file` (`:915`, `:966`) | `__init__.py:179-199` |
| `TestTheConnection` PORT part: options read nothing, compression, numeric dial, v3 bytes session, lost connection reopens, ended session reopens, refused session closes, key opened once, key off the loop, no secret in logs, last address decides, one-line log (12 tests, `:980-1864`) | PORT | same | Hardening and reconnect-after-close unchanged | K1-K8, A17, A19, A20.9 |
| `TestTheConnection.test_no_refusal_carries_the_servers_own_text` | ADAPT | same | Its mapping table now expects `SourceCredentialRefused` for `PermissionDenied`, and the E5 sentence names the bound in use | D8 |
| `TestTheConnection` ADAPT part: `test_the_connection_options_bound_the_connect_and_keep_it_alive`, `test_a_connect_that_fails_is_not_tried_again_in_the_same_sync`, `test_a_private_key_that_does_not_open_is_not_tried_again_in_the_same_sync`, `test_a_damaged_private_key_is_refused_in_our_words`, `test_a_refused_address_moves_on_to_the_next_and_a_login_refusal_does_not` | ADAPT | same | The options test gains a Test connection case (`connect_timeout` is `CHECK_CONNECT_SECONDS`). Failed connects map to `SourceCredentialRefused` or, on a reconnect, `SourceChangedDuringSync` | D8, D9 |
| `TestTheConnection.test_a_kept_refusal_is_raised_with_a_fresh_traceback_for_each_file` (`:1173`) | DROP | none | No kept refusal | D8, A20.12 |
| `TestTheRootInSentences` (`:1865-1912`), 2 tests | PORT | same | | A24.4 |
| `TestStoredConfigs` (`:1914-1935`), 1 test | DROP | none | No `STORED_CONFIG` | A29.3 |
| `TestTheChangeSignal` (`:1937-1951`), 1 test | PORT | same | No `remote_version` | `__init__.py:211-234` |
| `TestTheBounds` (`:1953-2057`), 4 tests | PORT 3, ADAPT 1 | same | PORT 3: they patch `REQUEST_SECONDS` after import (`:1965`, `:1993`, `:2047`), and `_call` and `aclose` read it at call time (section 4.1.1). ADAPT `test_a_connection_that_does_not_close_in_time_is_aborted`: a second case after Test connection (section 7.1) | D9 |
| `TestTheStat` (`:2059-2113`), 2 tests | PORT | same | | old design §_Stat |
| `TestTheAllowlist.test_a_listed_host_is_spelled_as_a_source_host_is` (`:2121`) | DROP | none | `parse_private_allowlist` spells entries | `sanitize.py:574-627` |
| `TestTheAllowlist`, other 4 tests (`:2155-2245`) | ADAPT | same | `OUTBOUND_PRIVATE_ALLOWLIST` in place of `SYNC_ALLOWED_HOSTS`. The MCP test becomes "`MCP_ALLOWED_HOSTS` is not read" | D6, `sanitize.py:638-644` |
| `old:tests/integration/test_sftp_connector.py` harness: constants, `_regular`, `_typed`, `_Undecodable`, `_untyped`, `_line`, `_ssh_login`, `_config`, `_pin`, `_Record`, `_Sshd`, `_serving`, `_DiskSFTP`, `_plant_tree`, `_Folder`, `_STALLS`, `_Fake`, `_sending`, `_Hostile`, `_HostileSFTP`, `_hold_folder_closes`, `_count_readdirs`, `_count_open_folders`, `_deleted`, `_Writer`, `_LocalWriter`, `_RemoteWriter`, `_Served`, `_disk_server`, `_REAL_SERVER`, `_hook_client_reads`, `_check_real_folders`, `_missing_tree_links`, `_real_server`, fixtures (`:103-1200`) | PORT | `backend/tests/integration/test_sftp_connector.py` | Reusable as is. Only `_pin`'s fake takes `private_allowlist`, and the module docstring drops the `#29` link and `ChangedSinceListing` | `sftp-core.md §1` row integration file, `sftp-core.md §3.5` |
| Group "read and revision": `test_an_unchanged_file_lists_and_reads_with_the_same_revision`, `test_a_read_stops_at_the_size_the_handle_reported` | ADAPT | same | `download_file`, no `fetched.revision`. Assert the bytes and the request counts | `__init__.py:179-199` |
| Group "change and delete": `test_a_file_changed_after_the_listing_is_read_as_its_new_version`, `..._changed_during_the_read_is_skipped_as_changed`, `..._renamed_over_during_the_read_is_skipped_as_changed`, `..._deleted_after_the_listing_is_skipped_as_changed` | ADAPT | same, renamed (section 7.3) | The first fails at L1 now. The next two fail with `ExternalServiceError`. The last raises `WithdrawnFile` | D4 |
| Group "`_gone`": `test_a_file_the_server_still_lists_but_cannot_stat_is_a_failure`, `..._answers_no_such_file_and_is_no_longer_listed_is_skipped_as_changed`, `test_many_deletions_in_one_folder_cost_one_listing_of_it`, `test_a_file_deleted_after_its_folder_was_listed_for_another_is_seen_as_deleted`, `test_the_listings_kept_for_deletions_stay_under_max_names`, `test_a_folder_listing_that_cannot_answer_is_no_evidence_that_a_file_is_gone` | PORT 1, ADAPT 5 | same | ADAPT the four that expect `ChangedSinceListing`: now `WithdrawnFile`. ADAPT `test_a_folder_listing_that_cannot_answer_is_no_evidence_that_a_file_is_gone`: its `past-the-file-deadline` case patches `FILE_SECONDS = 0.5` (`old:tests/integration/test_sftp_connector.py:1839`), which no longer sets the deadline alone (section 4.1.1), so it also patches `MIN_BYTES_PER_SECOND = math.inf` (section 7.3). Its `stalled` case stays as it is: `REQUEST_SECONDS` is read at call time | A4, A11, A15, A20.11 |
| Group "identity and stat pairs": `test_an_open_file_that_is_not_the_listed_one_is_refused_before_a_byte_is_read`, `test_an_open_file_is_compared_with_the_listing_only_where_both_answer`, `test_a_server_whose_fstat_and_lstat_disagree_still_reads_an_unchanged_file`, `test_a_file_whose_atime_alone_moves_during_the_read_reads_as_unchanged`, `test_a_file_whose_mtime_or_type_alone_moves_during_the_read_is_skipped_as_changed` | PORT 1, ADAPT 4 | same | ADAPT the first (the A30 branch goes, the L1 check catches a moved target) and the last (`ExternalServiceError`). ADAPT the FSTAT/LSTAT test and the atime test: each asserts `fetched.revision == listed.revision == f"4:{MTIME}"` (`old:tests/integration/test_sftp_connector.py:1739,1759`), and `download_file` returns a path, not a revision (section 7.3) | A25, A28.1, A30, section 4.1.4 |
| Group "names and logs": `test_a_read_the_server_refuses_fails_with_a_sentence_of_ours`, `test_names_with_a_slash_nul_dot_dot_or_an_absolute_path_are_left_out_and_noted`, `test_a_name_that_is_not_utf8_is_left_out_and_the_rest_are_listed`, `test_a_name_or_a_path_longer_than_a_file_system_allows_is_left_out_and_noted`, `test_control_characters_in_a_name_are_shown_as_question_marks`, `test_a_server_s_message_reaches_the_worker_log_on_one_line` | PORT | same | | A14, A19, A20.10, A20.14, A26.2 |
| Group "links, types, folders, root": `test_links_to_a_file_a_folder_out_of_the_root_and_a_loop_are_never_listed_or_opened`, `test_an_entry_of_unknown_type_makes_the_listing_incomplete`, `test_a_folder_without_read_permission_is_a_problem_and_the_listing_is_incomplete`, `test_a_missing_or_unreadable_root_is_refused`, `test_a_source_without_subfolders_never_opens_one`, `test_a_file_replaced_by_a_link_out_of_the_root_is_never_read_through_it`, `test_a_root_of_slash_lists_each_file_under_one_slash`, `test_a_folder_the_server_fails_to_list_fails_the_root_and_is_a_problem_below_it` | PORT 7, ADAPT 1 | same | ADAPT the root test: on MINA (code 19) a root that names a file is now `BadRequestError` | `real-servers.md` notes 4 and Suggestions |
| Group "listing mechanics": `test_an_answer_the_worker_cannot_decode_is_the_server_s_fault`, `test_a_listing_reads_four_folders_at_once_and_no_more`, `test_a_listing_names_its_files_in_path_order`, `test_a_sync_parses_its_config_once` | PORT 3, ADAPT 1 | same | ADAPT the last: `model_validate` gets no `context` | A24.1, A28.2 |
| Group "stalls and reconnects": `test_a_stall_beside_other_folders_fails_the_listing_with_the_stall`, `test_a_cancelled_listing_stops_its_folder_readers`, `test_a_stalled_listing_aborts_and_the_next_listing_reconnects`, `test_a_connection_lost_during_a_listing_fails_it_whole_and_the_next_listing_reconnects`, `test_a_connection_reset_during_a_listing_...`, `test_a_connection_reset_during_a_fetch_...`, `test_an_sftp_session_that_never_starts_fails_in_time`, `test_a_server_that_answers_an_unsupported_sftp_version_is_refused`, `test_a_folder_close_that_is_never_answered_aborts_the_connection`, `test_a_stalled_read_aborts_and_the_next_file_reconnects`, `test_a_fetch_request_that_is_never_answered_aborts_and_the_next_file_reconnects`, `test_a_connection_the_server_closed_between_files_is_opened_again`, `test_an_sftp_session_the_server_ended_between_files_is_opened_again`, `test_a_download_past_its_deadline_fails_and_the_next_file_reads`, `test_a_close_the_server_refuses_keeps_the_file_and_is_logged`, `test_a_close_that_stalls_drops_the_connection_and_the_next_file_reconnects` | PORT 13, ADAPT 3 | same, `fetch_file` -> `download_file` | A reconnect that works is unchanged. The 13 PORT tests patch `REQUEST_SECONDS` or nothing, and every bound is read at call time (section 4.1.1). ADAPT the deadline test (it patches `FILE_SECONDS` alone, `:3206`) and the two close tests (they assert the returned revision, `:3250`, `:3281`), section 7.3 | K8, A18, A19, A20.9 |
| Group "revision edge cases": `test_a_file_without_a_size_or_an_mtime_lists_and_reads_without_a_revision`, `test_an_mtime_no_date_can_hold_lists_without_a_date_and_keeps_its_revision` | ADAPT | same | No `fetched.revision`. Assert the listed revision | A18 |
| Group "caps and replies": `test_a_file_over_the_cap_...`, `test_a_file_exactly_at_the_cap_...`, `test_a_file_that_grows_past_the_cap_during_the_read_is_refused`, `test_a_handle_over_the_cap_...`, `test_a_server_that_sends_more_than_it_was_asked_for_fails_the_file`, `test_a_server_that_sends_fewer_bytes_than_it_says_fails_the_file`, `test_a_listed_file_that_is_no_longer_regular_when_fetched_fails` | PORT 6, ADAPT 1 | same | ADAPT `test_a_file_exactly_at_the_cap_...`: it asserts `fetched.revision == listed.revision` (`:2727`). The grows-past-the-cap test stays PORT: its `FILE_SECONDS = 5.0` with a 1 MB cap gives a 13 s deadline (`math.ceil(1 MiB / 85 KiB)` = 13), still under its `fail_after(30)`, and the cap stops a correct read long before | K11 |
| Group "bounds": `test_a_listing_stops_at_each_bound_and_says_so` and its 9 `_BoundCase` builders, `test_a_listing_queues_no_more_folders_than_it_may_open`, `test_an_ascii_tree_of_long_paths_is_charged_what_python_holds` | PORT | same | | A10, A20.10, A21, A24.2 |
| Group "login and host key": `test_a_refused_login_is_not_tried_again_in_the_same_sync`, `test_a_host_key_mismatch_is_refused`, `test_a_server_without_the_pinned_key_type_is_refused`, `test_a_wrong_password_and_a_wrong_key_are_refused`, `test_a_server_that_lets_anyone_in_is_refused`, `test_a_server_that_offers_only_compression_is_refused`, `test_a_password_is_never_sent_through_keyboard_interactive` | PORT 4, ADAPT 3 | same | ADAPT the refused-login test (one login attempt, `SourceCredentialRefused`), the wrong-password test (`SourceCredentialRefused`) and the trivial-auth test (`BadRequestError`, not the credential) | D8 |
| Group "worker isolation": `_opened_under`, `_agent_socket`, `test_the_worker_s_ssh_folder_and_agent_are_never_used` | PORT | same | Its cases already include key logins with `SSH_AUTH_SOCK` set to a live fake agent, and it asserts that nothing connects to it (`old:tests/integration/test_sftp_connector.py:3560-3608`). `SourceCredentialRefused` is a `BadRequestError` (`__init__.py:85`), so its `pytest.raises(BadRequestError)` still holds | K1-K4 |
| Group "tree sync": `test_a_source_syncs_a_tree_into_the_listing_with_its_addresses` | ADAPT | same | `download_file` | K14 |
| `old:tests/test_ssh_key_check.py` (8 tests) | ADAPT | `backend/tests/test_ssh_key_check.py` | Imports from `app.core.ssh_key_check`. The `__main__` test runs the file with `runpy.run_path(..., run_name="__main__")` in place of `runpy.run_module` (`old:tests/test_ssh_key_check.py:163-174`) | A22, A26.7, A32.1, section 3.2 |
| `old:tests/test_secrets.py` `_LoopLag` | PORT | `backend/tests/test_secrets.py` | | A22 |
| `old:tests/test_secrets.py` `TestSshCredentials` (32 tests) | PORT 30, ADAPT 1, DROP 1 | same | ADAPT `test_a_refused_login_is_not_repeated_in_the_error_on_any_path_that_parses_it` (it also reads `errors()`, section 4.5). The host tests stay PORT: every shape refusal of the login's host keeps `_NOT_A_BOUND_HOST`, whose "An IPv6 address goes in brackets" they assert (`old:tests/test_secrets.py:1285,1339`), and their positive cases spell as before (section 4.2). DROP `test_a_git_token_s_host_still_takes_no_underscore`: `GitTokenSecret` does not change | section 4.2, `old:tests/test_secrets.py:707` |
| `old:tests/test_secrets.py` `TestOpeningAnSshKeyWhenItIsStored` (15 tests) | PORT 13, ADAPT 2 | same | ADAPT the rotation test (it goes through `update_reporting`) and `test_the_key_is_opened_in_a_child_that_holds_no_thread_and_no_loop_time` (the command is `sys.executable -I <path>`, `old:tests/test_secrets.py:1707`) | `organization_secret.py:391`, `old:tests/test_secrets.py:1497-1945` |
| `old:tests/test_license_inventory.py` (5 tests) | PORT | `backend/tests/test_license_inventory.py` | | D11 |
| `old:tests/test_connector_sync_modes.py` `TestARevisionTheListingReports` (11 tests) | DROP 9, ADAPT 2 | `backend/tests/test_connector_sync_state.py` | Upstream covers the skip and the hash path (`test_connector_sync_state.py:513-570`). ADAPT `test_a_revision_on_a_document_matched_by_name_skips_nothing` and `test_a_document_matched_by_name_is_never_stamped_with_a_revision` | D5 |
| `old:tests/test_connector_sync_modes.py` `TestTheRevisionStoredIsTheOneDownloaded` (5 tests) | DROP | none | D4 | `revision.md` Q1 |
| `old:tests/test_rag_document_lookup.py` `TestTheRevisionTravelsWithTheDocument` (9 tests) | DROP 8, ADAPT 1 | `backend/tests/test_rag_document_lookup.py` | Keep one: the stored document's address comes with its id | D5 |
| `old:tests/test_sync_source_credentials.py` `_resolve_publicly`, `_valid_config`, `test_a_password_private_key_or_passphrase_in_the_config_is_refused`, `test_each_connector_s_credential_can_be_stored_under_its_own_purpose` | PORT 3, ADAPT 1 | `backend/tests/test_sync_source_credentials.py` | Still holds upstream. ADAPT the credential-name test: `web` joins `sftp` and `s3` as a connector, and `_valid_config("web")` answers a public `root_url`, so the effect on other connectors is pinned (section 4.8) | A9, C-06 |
| `old:tests/test_sync_source_credentials.py` kind map line | ADAPT | `test_sync_source_credentials.py:400-409` | Map has 8 connectors upstream | `test_sync_source_credentials.py:391-409` |
| `old:tests/api/test_secret_routes.py` `TestAKeyThatAsksForTooMuchWork`, `TestAPasteTooLongToDecode`, `TestAKeyRefusedByThePasteCheck` | PORT | `backend/tests/api/test_secret_routes.py` | | A20.1, A29.1, A32.3 |
| `old:tests/api/test_secret_routes.py` kind set | ADAPT | `test_secret_routes.py:118-136` | Add `ssh_credentials` to the current set | |
| `old:tests/api/test_no_secret_escapes.py` | PORT | `backend/tests/api/test_no_secret_escapes.py:28-43,72` | `SshCredentialsSecret` and `passphrase` | `.claude/skills/vault-secrets/SKILL.md` "Four things" |
| `old:tests/test_secret_purposes.py` `test_an_ssh_login_is_stored_under_the_sftp_purpose` | PORT | `backend/tests/test_secret_purposes.py` | Kept whole: it checks that a `SecretCreate` with purpose `sftp` validates, that `create` stores kind, purpose and hint, and that the password is not in `sealed_secret`. The helpers it needs exist (`test_secret_purposes.py:30-48`). A second test in Dropbox's shape checks the registry (section 7.2). This one goes in commit 2 (it needs only the catalog entry), the registry test in commit 4 | `old:tests/test_secret_purposes.py:169-208`, `test_secret_purposes.py:108-115` |
| `old:tests/test_ssrf.py` `TestSpelledHost` (2 tests) | ADAPT | `backend/tests/test_secrets.py` `TestSshHost` | The helper moves to `secret_kinds.py` | section 4.2 |
| `old:tests/test_config.py` `TestSyncAllowedHosts` (8 tests) | DROP | none | D6 | `config.py:1489-1501` |
| `old:tests/test_data_protection_report.py` `test_the_sync_allowlist_is_reported` | DROP | none | D6 | |
| `old:tests/test_rag_filters.py` five origins | DROP | none | D12 | |
| `old:tests/test_import_cost.py` `DEFERRED["asyncssh"]` | PORT | `test_import_cost.py:21-26` | | `sftp-surround.md §2.1` |
| `old:tests/test_untrusted_remote_names.py` (`fetch_file`) | DROP | none | Upstream test covers SFTP through the registry | `test_untrusted_remote_names.py:166-170` |
| `old:tests/test_sharepoint_connector.py` (bounds, rename) | DROP | none | D10 | |
| `old:tests/test_git_connector.py`, `test_web_connector.py`, `test_object_store_connector.py`, `test_organizational_unit.py`, `test_sync_removal.py` (`fetch_file` rename) | DROP | none | No rename | `revision.md` row 3 |
| `old:tests/test_rag_ingest_tenant_scope.py` `TestARevisionRefreshIsScopedLikeADelete`, `old:tests/integration/test_rag_ingest_tenant_scope.py` restamp tests | DROP | none | Upstream `set_source_revision` and its scope test | `test_sync_source_revisions.py:288-305` |
| `old:frontend/src/components/rag/connector-icon.test.tsx` | PORT | same path | | |
| `old:frontend/src/components/rag/sync-source-logs.test.tsx` | DROP | none | D12 | |

Row count by verdict, for the four tables of section 3 (212 rows):

| Table | PORT | ADAPT | DROP | Rows |
|---|---|---|---|---|
| 3.1 `old:sftp.py` | 39 | 28 | 1 | 68 |
| 3.2 `ssh_key_check.py` | 9 | 2 | 0 | 11 |
| 3.3 non-test files | 24 | 28 | 24 | 76 |
| 3.4 test files | 30 | 13 | 14 | 57 |
| All | 102 | 71 | 39 | 212 |

A row with mixed verdicts ("PORT 10, ADAPT 2") counts under its first verdict.

## 4. Modules and classes to create or change

### 4.1 `backend/app/services/rag/connectors/sftp.py` (new)

asyncssh is imported inside the functions that use it, never at module level. Types come from a `TYPE_CHECKING` block (`old:sftp.py:134-143`). `test_import_cost.py` pins this (section 4.11).

#### 4.1.1 Constants

| Name | Value | Bounds | Evidence |
|---|---|---|---|
| `CONNECT_SECONDS` | 30.0 | `connect_timeout` and `login_timeout` in a sync. `connect_timeout` covers TCP, banner, key exchange and login | asyncssh `connection.py:9301-9304` (`wait_for` over `_connect`, which waits for auth, `9290-9293`), `1039-1041` (login timer) |
| `KEEPALIVE_SECONDS` | 30.0, count 3 | A server gone without a word | old design §Constants |
| `REQUEST_SECONDS` | 30.0 | One SFTP request in a sync | asyncssh has no per-request deadline (A18) |
| `CHECK_SECONDS` | 12.0 | The check deadline: the name lookup, every dial and every request of Test connection share it | D9 |
| `CHECK_CONNECT_SECONDS` | 8.0 | One dial in Test connection, cut to what is left of the check deadline | D9 |
| `CHECK_REQUEST_SECONDS` | 3.0 | One request in Test connection, cut to what is left of the check deadline | D9 |
| `LISTING_SECONDS` | 1800.0 | The whole listing, checked between requests | A10 |
| `FILE_SECONDS` | 1200.0 | The floor of one file's deadline, `_gone` included | `config.py:177` |
| `MIN_BYTES_PER_SECOND` | `85 * 1024` | One file's deadline is `_file_seconds(cap)` (below), with `cap` read at call time: 1200 s at a cap of 10 MB, 1205 s at the default cap of 100 MB, 6024 s at 500 MB. The job's 4 h limit still bounds the whole run (`jobs.py:848-856`) | old design §Constants, `config.py:177` |
| `LISTING_CONCURRENCY` | 4 | Folders read at once | A28.2 |
| `CHUNK_BYTES` | `255 * 1024` | One READ | old design §Constants |
| `MAX_DEPTH`, `MAX_FOLDERS`, `MAX_NAMES`, `MAX_FILES` | 32, 10_000, 1_000_000, 100_000 | The walk | old design §Bounds |
| `MAX_NAME_BYTES`, `MAX_PATH_BYTES` | 255, 4096 | One name, one path | A20.10 |
| `MAX_LISTED_BYTES` | `64 * 1024 * 1024` | Memory of listed paths | A21, A24.2 |
| `DEFAULT_EXTENSIONS` | `(".pdf", ".docx", ".md", ".txt")` | Default file types, a local copy | D10, `sharepoint.py:98` |
| `MAX_EXTENSIONS`, `MAX_EXTENSION_CHARACTERS` | 100, 16 | The type list | D10 |
| `_REGULAR`, `_DIRECTORY`, `_SYMLINK`, `_UNKNOWN` | 1, 2, 3, 5 | SFTP types, local so the module does not import asyncssh | probed constants |

Budget of Test connection. A sum of the per-step bounds is not a bound: `_connect` dials each pinned address in turn, each with its own connect timeout (`asyncssh connection.py:9301-9304`), and every DNS answer is pinned (`sanitize.py:453-464`). Three silent addresses would take 24 s, and the name lookup has no bound of its own. For this reason `check()` sets one deadline, `CHECK_SECONDS` from its start, and every wait in it is the smaller of its own bound and what is left:

- the name lookup: `resolve_pinned_url` in a thread, under `asyncio.timeout`. A timeout leaves the thread to end on its own. It holds no connection.
- each dial of a pinned address: `asyncio.timeout` around `asyncssh.connect`. A cancelled connect aborts its connection (`connection.py:540-542,550-553`). When nothing is left, no further address is dialled.
- each request, through `_call`.

The key open in `_options` runs in a thread and cannot be cut short. The save-time check bounds it (`KEY_CHECK_SECONDS` = 5 s, section 4.4). So the worst case is `CHECK_SECONDS + KEY_CHECK_SECONDS` = 17 s, under `sync_source._CHECK_SECONDS` = 20 (`sync_source.py:63`), and the user gets our sentence, not the generic E38. The requests of a normal check are the session start, OPENDIR with the first READDIR (one `anext`), and the folder CLOSE. Unit tests pin the sum and time a check against three silent addresses and against a slow name lookup (section 7.1). A sync has no such deadline: `_deadline` is `None`.

The mode is `_deadline` (section 4.1.4): `None` in a sync, set by `check()` only. Two methods give the bound of one step in the mode:

```python
def _connect_seconds(self) -> float:
    return CONNECT_SECONDS if self._deadline is None else CHECK_CONNECT_SECONDS

def _request_seconds(self) -> float:
    return REQUEST_SECONDS if self._deadline is None else CHECK_REQUEST_SECONDS
```

Each reads the module constants when it is called, not at import, as the old `_call` and `aclose` read `REQUEST_SECONDS` (`old:sftp.py:870,1086,1094`). No object holds a copy of a constant, and no second field holds the check deadline. So a test that patches a constant after import reaches every wait: the ported stall tests patch `REQUEST_SECONDS` (`old:tests/test_sftp_connector.py:1965,1993,2047`, `old:tests/integration/test_sftp_connector.py:1836,2366,2419,2519,2577,3085,3119,3266`) and assert a sentence that names the patched number (unit `:2022` "0.2 seconds", integration `:2377` "1 seconds"). The new Test connection tests patch `CHECK_SECONDS`, `CHECK_CONNECT_SECONDS` and `CHECK_REQUEST_SECONDS`.

`_left(bound) -> float` gives the wait for one step: `bound` in a sync, else `min(bound, self._deadline - time.monotonic())`. When nothing is left, it raises E5 with `<s>` = `CHECK_SECONDS`. A timeout sentence names the number that ran out: the step's own bound, or `CHECK_SECONDS` when the deadline was the smaller.

One file's deadline, a module function, read at call time like the bounds:

```python
def _file_seconds(cap: int) -> float:
    return max(FILE_SECONDS, math.ceil(cap / MIN_BYTES_PER_SECOND))
```

The cap term is rounded up to whole seconds, so the E31 sentence names a whole number at every cap (1205, not 1204.71). A test that patches `MIN_BYTES_PER_SECOND = math.inf` makes the cap term 0, so `FILE_SECONDS` alone sets the deadline, as it did in the old tests.

#### 4.1.2 `SftpConfig(BaseModel)`

```python
class SftpConfig(BaseModel):
    model_config = ConfigDict(extra="forbid")
    host: str
    port: int = Field(default=22, ge=1, le=65535)
    root_path: str
    host_key: str = Field(..., json_schema_extra={"x-textarea": True})
    include_subfolders: bool = True
    extensions: list[str] = Field(default_factory=lambda: list(DEFAULT_EXTENSIONS))

    def server(self) -> str: ...        # "<host>:<port>", IPv6 host in brackets
    def url(self) -> str: ...           # "sftp://<server>", the port always written
    def authority(self, username: str) -> str: ...  # "sftp://<quote(user, safe='')>@<server>"
```

Titles and descriptions port from `old:sftp.py:273-299`.

| Validator | Contract |
|---|---|
| `_host` | `ValueError("Put the port in the Port field, and the host alone here.")` when `_PORT_IN_HOST` matches. Otherwise `return ssh_host(value)`, which raises `ValueError` with its own sentence (section 4.2) |
| `_root_path` | As `old:sftp.py:316-336`: trimmed, absolute, no control character, no `..`, `//` folded, at most 1024 characters |
| `_host_key` | As `old:sftp.py:338-376`: one public key line of a type in `_HOST_KEY_TYPES`, kept as `<type> <base64>`. A `known_hosts` or `authorized_keys` line gets the "Paste only the key type and the key" sentence. `asyncssh.import_public_key` must succeed. Catches `KEY_PARSE_ERRORS` and raises `_NOT_A_HOST_KEY` `from None` |
| `_extensions` | Trim, lower case, drop blanks, add the leading dot, refuse an entry over `MAX_EXTENSION_CHARACTERS` before the pattern, refuse a non-extension (`^\.[a-z0-9]{1,10}$`), drop duplicates in one pass keeping the first order, refuse more than `MAX_EXTENSIONS`, refuse an empty result. Our sentences name the bound. Always applied (D10, A26.1) |

`extra="forbid"`: an unknown key fails `model_validate`. `validate_config` reports it on that key. A credential-shaped key (`password`, `private_key`, `passphrase`) is refused earlier, with the vault sentence (section 4.8).

#### 4.1.3 Internal classes and functions

Ported as they are, with the line references of section 3.1: `_Stat` (with `of`, `revision`, `moved_from`), `_Identity`, `_Listed`, `_UNLISTED`, `_Target` (one new field, `seconds: float`, and its docstring, section 3.1), `_Walk`, `_date`, `_remote_file`, `_megabytes`, `_readable` (its docstring changes, section 3.1), `_scandir`, `_shown`.

#### 4.1.4 `SftpConnector(BaseSyncConnector)`

```python
class SftpConnector(BaseSyncConnector):
    CONNECTOR_TYPE: ClassVar[str] = "sftp"
    DISPLAY_NAME: ClassVar[str] = "SFTP server"
    SECRET_KIND: ClassVar[SecretKind] = SecretKind.SSH_CREDENTIALS
    CONFIG_MODEL: ClassVar[type[BaseModel]] = SftpConfig
```

State in `__init__`: `_conn`, `_sftp`, `_ended`, `_host`, `_parents`, `_listed`, `_config`, `_opened`, `_stalled` (as `old:sftp.py:690-710`), plus:

- `_deadline: float | None = None`. The monotonic time at which the check deadline ends. Set by `check()` only. It is also the mode: `None` means a sync, and `_connect_seconds()` and `_request_seconds()` read it (section 4.1.1).
- `_connected: bool = False`. True once this instance opened an SFTP session. It tells a first connect from a reconnect.

No `_refusal`.

Public contracts:

| Method | Signature | Contract | Raises |
|---|---|---|---|
| `validate_config` | `async (config: ConnectorConfig) -> ConfigRefusal \| None` | Base required fields, then `SftpConfig.model_validate`, first error as `ConfigRefusal(message, field)` with `include_url=False, include_input=False` and "Value error, " removed. Then `await asyncio.to_thread(resolve_pinned_url, parsed.url(), _SCHEMES, private_allowlist=deployment_allowlist())`. `UrlRefusedError` becomes `ConfigRefusal(message=str(exc), field="host")` | Nothing. A refusal is a return value |
| `list_files` | `async (config, credential: StorableSecret \| None) -> RemoteListing` | `_parse`, `_login`, `_client`, `_walk`. A partial walk is `complete=False` with problems | `BadRequestError`, `SourceCredentialRefused`, `ExternalServiceError`, `ConfigurationError` (section 6) |
| `_fetch` | `async (file: RemoteFile, dest_path: Path, config, credential) -> None` | Writes the bytes of `file.id` to `dest_path` only when they are the listed revision's bytes | `WithdrawnFile`, `ExternalServiceError`, `BadRequestError`, `SourceCredentialRefused`, `SourceChangedDuringSync` |
| `check` | `async (config, credential) -> ConnectionCheck` | `_parse` outside the `try`, as SharePoint and Dropbox do (`sharepoint.py:687-702`, `dropbox.py:1094-1110`). Sets `_deadline = time.monotonic() + CHECK_SECONDS`, which also puts the instance in the check mode. Then `_login`, `_client`, `_probe`. The first `AppException` is the one finding. Every failure of these steps is an `AppException` (`_options`, `_connect`, `_start`, `_call`, `_probe`), so none escapes as an HTTP 500. Stores nothing | Only what `_parse` raises for a config that `check_connection` already validated (`sync_source.py:370-371`): a pydantic `ValidationError`, which the `except AppException` would not catch inside the `try` either |
| `aclose` | `async () -> None` | `close()`, then `wait_for(wait_closed(), self._request_seconds())`, `abort()` on timeout. Not `_left`: after Test connection the check deadline can be spent, and the close still gets its `CHECK_REQUEST_SECONDS`. Safe twice, and before a connection | Nothing |

`_fetch`, step by step (the evidence chain of old design §_fetch, with the new seam marked NEW):

1. `parsed = self._parse(config)`, `login = self._login(credential, parsed)`, `sftp = await self._client(parsed, login)`.
2. `cap = settings.MAX_UPLOAD_SIZE_MB * _MIB`. `seconds = _file_seconds(cap)` (section 4.1.1). `target = _Target(path=file.id.encode(), name=_shown(file.name), account=login.username, seconds=seconds, deadline=time.monotonic() + seconds)`. `listed = self._listed.get(file.id, _UNLISTED)`.
3. L1: `path_stat = await self._ask(sftp, target, sftp.lstat(target.path), "before")`. `before = _readable(path_stat, target, cap)`.
4. NEW: `if before.moved_from(listed.stat): raise ExternalServiceError(message=f"{target.name} changed after this sync listed it, so it was not read. The next sync reads it.")`. No byte is read. `moved_from` compares size and mtime where both answers carry them.
5. OPEN: `handle = await self._ask(sftp, target, sftp.open(target.path, "rb", block_size=0), "before")`.
6. F1, identity: `first = await self._ask(..., handle.stat(), "before")`. `opened = _readable(first, target, cap)`. `seen = _Identity.of(first)`. `expected = listed.identity._replace(permissions=path_stat.permissions)`. `if expected.differs(seen): raise ExternalServiceError(<identity sentence, old:sftp.py:828-833>)`. So owner and group are compared with the listing, and the mode with L1 (D4): ProFTPD's `DirFakeMode` fakes the listing's mode, while LSTAT and FSTAT report the real one (A28.1, `old:sftp.py:820-824`). L1 is the path's own answer, and step 4 has compared its size and mtime with the listing. The A30 fallback branch goes: step 4 already raises whenever L1's size or mtime is not the listing's, which is the only case A30 covered.
7. Reads: `received = await self._read(sftp, target, handle, dest_path, cap, opened.size)`.
8. F2, L2: `last = await self._ask(..., handle.stat(), "while")`, `after = _Stat.of(last)`, `moved = _Stat.of(await self._ask(..., sftp.lstat(target.path), "while"))`. CLOSE in `finally` through `_close`.
9. Decisions, in this order:
   - `after != opened` or `_Identity.of(last).differs(seen)`: `ExternalServiceError(f"{name} changed while it was downloaded. The next sync reads it again.")` (NEW class). The identity part is NEW: requirement 4 compares size, mtime and identity after the read. After step 6, F1's owner and group equal the listing's and F1's mode equals L1's. So F2 against F1 compares owner and group with the listing, and the mode with L1, for the reason of step 6.
   - `moved != before`: `ExternalServiceError(f"{name} was replaced while it was downloaded. The next sync reads it again.")` (NEW class). Where FSTAT reads the path, not the handle (SFTPGo, MINA), a file renamed over the path moves F2 first, so the bullet above fires and the sentence is "changed while it was downloaded" (`real-servers.md` table row "A file renamed over the path during the read", note 2). The outcome is the same failed file.
   - `received > cap`: `BadRequestError` (`old:sftp.py:844-851`).
   - size known and not `received`: `ExternalServiceError` (`old:sftp.py:852-856`).
10. NEW: return `None`. The sync loop stores `remote_file.revision` (`rag_tasks.py:2242`). Steps 4 and 9 prove that L2 equals L1 and L1 equals the listing on size and mtime, so the stored revision describes the stored bytes. This closes `revision.md` H1 and H2 for SFTP.

Why L1 against the listing is safe on real servers: on all five servers, the READDIR revision of an unchanged file equals the LSTAT revision (`real-servers.md`, table "What the real servers showed", row 1, and note 1). The real-server runs re-check it (section 7.5).

Private helpers:

| Helper | Signature | Contract |
|---|---|---|
| `_parse` | `(config) -> SftpConfig` | Parses once per config value (deep copy kept), no `context` |
| `_login` | `@staticmethod (credential, parsed) -> SshCredentialsSecret` | Sentences of `old:sftp.py:899-918`. `BadRequestError` for `None`, another kind, or `not credential.allows(parsed.host, parsed.port)`. Before anything is resolved or dialled |
| `_options` | `@staticmethod (login, host_key: str, connect_seconds: float) -> SSHClientConnectionOptions`. `_connect` passes `self._connect_seconds()` | In this order. (1) `getpass.getuser()`, the call asyncssh's `prepare` makes (`connection.py:8236-8241`): `OSError` (Python 3.13 and later) or `KeyError` (earlier, which asyncssh turns into a `ValueError`) raises E36, a `ConfigurationError`, never `SourceCredentialRefused`. (2) Re-parse the login (`old:sftp.py:948`): a pydantic `ValidationError` raises E11's second sentence, `from None`. (3) `asyncssh.import_private_key` for a key login: `KEY_PARSE_ERRORS` raise E11, `from None`, and this is the only call they are caught around (A12). (4) The option literal of `old:sftp.py:941-982`, with `connect_timeout=login_timeout=connect_seconds`. A `SASLPrepError` of the user name cannot reach (4): the re-parse runs the same `saslprep` (section 4.2) |
| `_refused` | `@staticmethod (exc, parsed, login) -> AppException` | Section 6, rows E6-E10, E12 and E13 |
| `_left` | `(bound: float) -> float` | Section 4.1.1. The wait for one step: `bound` in a sync, else what is left of the check deadline when that is smaller. Nothing left: E5 with `CHECK_SECONDS` |
| `_call` | `async [T](request: Awaitable[T]) -> T` | As `old:sftp.py:1050-1112`, bound `self._left(self._request_seconds())`, read at each call. On expiry: abort first, then cancel and await, then `ExternalServiceError("<host> did not answer within <s> seconds.")`, where `<s>` is the number that ran out (section 4.1.1). Lost connection: drop, `ExternalServiceError("The connection to <host> was lost.")`. `PacketDecodeError` becomes `SFTPBadMessage` |
| `_client` | `async (parsed, login) -> SFTPClient` | Section 4.1.5 |
| `_connect` | `async (parsed, login) -> SSHClientConnection` | `resolve_pinned_url(parsed.url(), _SCHEMES, private_allowlist=deployment_allowlist())` in a thread, under `asyncio.timeout(self._left(CHECK_SECONDS))` in Test connection only. `UrlRefusedError` becomes `BadRequestError(str(exc))`. Options built once per sync in a thread (`_opened` cache), and the AppExceptions of `_options` pass through. `asyncssh.connect(ip, pinned.port, flags=socket.AI_NUMERICHOST, config=None, options=options)` for each pinned IP in order, under `asyncio.timeout(self._left(self._connect_seconds()))` in Test connection. `OSError` and `TimeoutError` try the next IP, the last one decides the sentence, and E5 names `self._connect_seconds()` (or `CHECK_SECONDS`, section 4.1.1), never a fixed constant. Any `asyncssh.Error` stops at once through `_refused`. Any other `Exception` from `asyncssh.connect` stops at once as E13, with its type and `_shown(str(exc))` in the log: asyncssh hands a non-`DisconnectError` raised while it reads the server's packets to the connect waiter unchanged (`connection.py:1435-1446,1574-1578`, `1109-1111`). So every failure of `_connect` is an `AppException`, and a reconnect that fails in any way stops the sync (section 4.1.5) |
| `_start` | `async (conn, parsed, login) -> SFTPClient` | `_call(conn.start_sftp_client(path_encoding=None, sftp_version=3))`. `asyncssh.Error` through `_refused` |
| `_probe` | `async (sftp, parsed, login) -> None` | NEW. `anext(entries, None)` of `entries = _scandir(sftp, root)` through `_call`, then `entries.aclose()` through `_call` in `finally`. A root that holds nothing is a pass: on a server that sends no `.` and `..`, asyncssh ends the iterator at the first READDIR (`sftp.py:5597-5617`), and a bare `anext` would raise `StopAsyncIteration`, an HTTP 500 in `check_connection`. The old walk uses the same default (`old:sftp.py:1324`). `SFTPError` becomes `_root_refused(...)` |
| `_walk`, `_visit`, `_read_folder` | as old | Sections 3.1 and 5 |
| `_root_refused` | `@staticmethod (exc, parsed, login) -> AppException` | `SFTPNoSuchFile` or `SFTPNotADirectory`: `BadRequestError("There is no folder <root> on <host>, or it is not a folder.")`. `SFTPPermissionDenied`: `BadRequestError("The account <user> may not read the folder <root> on <host>.")`. Other: `ExternalServiceError("<host> could not list the folder <root>. Check that it is a folder the account may read.")` |
| `_ask` | `async [T](sftp, target, request, when) -> T` | `SFTPNoSuchFile`: `raise await self._unread(...)`. `SFTPPermissionDenied`: `BadRequestError("The account <user> may not read <name>.")`. Other `SFTPError`: `ExternalServiceError("The server refused to read <name>.")` |
| `_unread` | `async (sftp, target, when) -> WithdrawnFile \| ExternalServiceError` | `WithdrawnFile(f"{name} was deleted {when} it was downloaded.")` when `_gone`, else `ExternalServiceError("The server lists <name>, but answers that it does not exist.")` |
| `_names_in` | `async (sftp, folder, name, target) -> frozenset[int] \| None` | As old, but for a folder that answers `SFTPNoSuchFile`: one STAT of the root through `_call`. It is `sftp.stat`, which follows a link as the walk's OPENDIR of the root does (section 3.1). The root is the `root_path` of the config that `_parse` keeps for this sync (`old:sftp.py:702-703`). A root that answers a folder: `frozenset()`, the folder is gone. A root that answers anything else, or no root: raise `cannot_say` (E29). Not cached, so a root removed later in the sync is seen. A folder deleted inside a root that still answers is still a deletion |
| `_read` | as old | The deadline sentence names `target.seconds` (E31, section 3.1) |
| `_close`, `_gone`, `_drop`, `_forget` | as old | Section 3.1 |

#### 4.1.5 `_client`: connect, reconnect, no sticky refusal

```python
async def _client(self, parsed: SftpConfig, login: SshCredentialsSecret) -> SFTPClient:
    # 1. An open connection with a live session: return its session.
    # 2. Otherwise: _drop(), then _connect and _start.
    #    On SourceCredentialRefused: _drop() and raise it as it is.
    #    On any other AppException:
    #      - first connect of this instance (_connected is False): _drop() and raise it.
    #      - a reconnect (_connected is True): _drop() and raise
    #        SourceChangedDuringSync(message=f"The sync lost its connection to {host}, "
    #                                        f"and a new connection failed: {exc.message}")
    #        from exc.
    # 3. On success: keep _sftp, start the _ended watcher, set _connected = True.
```

| Case | Raised | Sync loop |
|---|---|---|
| First connect (in `list_files`) fails on the login or the key | `SourceCredentialRefused` | Outer handler, source flagged (`rag_tasks.py:2351-2361`, `2444`) |
| First connect fails for any other reason | its own `BadRequestError` or `ExternalServiceError` | Outer handler, not flagged |
| Reconnect (in `_fetch`) fails on the login or the key | `SourceCredentialRefused` | Re-raised by the file loop (`rag_tasks.py:2265-2268`), then the outer handler flags the source |
| Reconnect fails for any other reason | `SourceChangedDuringSync` | Re-raised, the run stops, nothing removed, no state stored |
| Connection closed or lost between files, reconnect works | nothing | The sync goes on |

`_connect`, `_options` and `_start` raise only `AppException`s (section 4.1.4), so these rows cover every failure: a handshake that breaks with a raw `ValueError` or `IndexError` is E13, and on a reconnect it stops the run as `SourceChangedDuringSync`. Without that mapping, each later file would dial again. `_options` runs once per sync (`_opened` cache), so E36 can only come at the first connect.

Why `SourceChangedDuringSync` fits: after a failed reconnect, every later file would fail the same way, which is the exception's own definition (`__init__.py:96-102`). Dropbox uses a private subclass for the same reason (`dropbox.py:298-299`). No subclass is needed here: the base class takes a message.

A server that locks an account after failed logins is safe: one sync sends one refused login at most, because a refused first connect ends the listing and a refused reconnect ends the run (OpenSSH `PerSourcePenalties`, `real-servers.md` note 5).

#### 4.1.6 Hardening, re-checked against asyncssh 2.24.1

| # | Rule | Where | asyncssh 2.24.1 evidence | Holds |
|---|---|---|---|---|
| K1 | `config=None` | `_options`, `_connect` | `connection.py:8243-8249`: only `config == ()` loads `~/.ssh/config`. `config.py:494-505`: `load` reads nothing for a falsy path list. `connection.py:9194` and `9297-9299`: `connect()` defaults `config=()` and rebuilds the options with it, so `connect()` must get `None` too | yes |
| K2 | `agent_path=None`, `agent_forwarding=False` | `_options` | `connection.py:8382-8388`: `None` is not `()`, so `SSH_AUTH_SOCK` is not read, and the path becomes `''`. `8434-8439`: without client keys the agent path is `None`. With a private key the `''` is kept (`8434-8435`), so the connection builds `SSHAgentClient('')` (`3498-3499`), which is truthy (`3503`), and public key auth asks it for keys (`3793-3800`). That is safe: `SSHAgentClient.connect` calls `open_agent('')` (`agent.py:225-230`), which raises `OSError(ENOENT)` without reading `SSH_AUTH_SOCK` (`agent_unix.py:36-37`). `_make_request` turns it into a `ValueError` (`agent.py:258-260`), and `connection.py:3799-3800` drops it. Only `connect_agent('')` reads `SSH_AUTH_SOCK` (`agent.py:661-662`), and the connection does not call it. The ported isolation test runs key logins with a live fake agent at `SSH_AUTH_SOCK` (section 3.4) | yes |
| K3 | explicit `client_keys`, `ignore_encrypted=False` | `_options` | `connection.py:8424-8434`: `None` loads no keys, `()` would read `IdentityFile` and `~/.ssh/id_*`. `8396-8397`: `ignore_encrypted` defaults from `client_keys == ()` | yes |
| K4 | `known_hosts=([pinned], [], [], [], [], [], [])` | `_options` | `connection.py:8297-8298`: any value but `()` is kept. `3554-3571`: a falsy value reads `~/.ssh/known_hosts`, so an empty list must not be passed. `known_hosts.py:366-387`: a tuple of key lists is used without matching a host | yes |
| K5 | `gss_host=None`, `gss_kex=False`, `gss_auth=False` | `_options` | `connection.py:3509-3520`: no GSS client without a GSS host. `8359-8363`: explicit flags win over the config. `1880-1883`: GSS key exchange mechanisms only with `_gss_kex` | yes |
| K6 | `x509_trusted_certs=None`, `x509_trusted_cert_paths=[]` | `_options` | `connection.py:8252-8262`: only `()` reads `~/.ssh/ca-bundle.crt` and `~/.ssh/crt`. `3588-3590`: X.509 host key algorithms only when certs are not `None` | yes |
| K7 | numeric dial of each pinned IP | `_connect` | `connection.py:9301-9304` passes `flags` to `_connect`, and `535-537` passes it to `loop.create_connection`. `sanitize.py:310-317`: only a caller that dials the returned IPs is safe from rebinding | yes |
| K8 | abort before awaiting a cancelled request | `_call` | `sftp.py:5617-5621`: `scandir`'s `finally` awaits CLOSE, so a plain `asyncio.timeout` could hang on a stalled server. `connection.py:550-553`: a cancelled connect aborts before `wait_closed` | yes |
| K9 | LSTAT, OPEN, FSTAT, reads, FSTAT, LSTAT | `_fetch` | `sftp.py:5096` (`lstat`), `4840-4845` (`open(..., block_size)`), `3339-3340` (`block_size=0` gives `read_len == 0`), `3462-3467` (one READ per call when `read_len` is 0), `3647` (`SFTPClientFile.stat`) | yes |
| K10 | identity after OPEN and after the reads | `_fetch` | `SFTPAttrs` still has `uid`, `gid`, `owner`, `group`, `permissions` (used by the ported harness) | yes |
| K11 | byte and count limits | `_read`, `_walk`, `_names_in` | `sftp.py:3410-3470`: `read()` does not trim a reply, so the connector checks `len(data)` | yes |
| K12 | no `get`, `mget`, `copy` | whole module | GHSA-q8m6-9rfx-39rf (recursive copy) is fixed in 2.24.1, the dependency floor. The connector never calls these | yes |
| K13 | names escaped | `_shown` | n/a (our code). The sync loop's own note is outside K13 (section 1) | yes, for the connector |
| K14 | port in `source_path` | `authority` | `sanitize.py:400`: a URL without a port is checked as 80 | yes |

Further options kept from `old:sftp.py:952-982`, each still a `prepare` parameter (`connection.py:8162-8231`): `username`, `password`, `pkcs11_provider=None`, `host_based_auth=False`, `public_key_auth`/`password_auth` (only the method in use), `kbdint_auth=False`, `preferred_auth`, `disable_trivial_auth=True` (refusal raised at `connection.py:2642-2643`), `compression_algs=["none"]` (A20.13), `proxy_command=None`, `keepalive_interval`, `keepalive_count_max=3`.

`tunnel`, `family` and `local_addr` do not come from our options. `asyncssh.connect()` passes its own defaults `tunnel=()`, `family=()`, `local_addr=()` into the rebuild of the options (`connection.py:9189-9192`, `9297-9299`), `Options.__init__` lets them replace the stored keywords (`misc.py:608-613`), and then `self.tunnel = tunnel if tunnel != () else config.get('ProxyJump')` (`connection.py:7460`, and `7471-7476` for the other two). So no ProxyJump is used only because K1 loads no config, and the K1 mutation (`config=None` in `connect()`) also guards ProxyJump. The options keep no `tunnel=None`: it would have no effect. `proxy_command` is not a `connect()` keyword, so `proxy_command=None` is kept.

`getpass`: `connection.py:8236-8241` catches only `KeyError`, and Python 3.13 and later raise `OSError` (`getpass.py:412-432` in the 3.15 runtime). The image has a passwd entry for `appuser` (UID 1000, `backend/Dockerfile:133`), but the chart's OpenShift values let the platform pick the UID (`charts/agenticos/values-openshift.yaml:9,11`) and set no `LOGNAME`. So `_options` asks `getpass.getuser()` first and raises E36, a `ConfigurationError` that names `LOGNAME` (section 4.1.4). It is a deployment fault, so it never flags the source's credential. The chart and `docs/kubernetes.md` do not change in this run (`notes-for-user.md`).

### 4.2 `backend/app/core/secret_kinds.py` (changed)

New public helper, beside `_ascii_host` (`secret_kinds.py:459-471`):

```python
_NOT_ONE_HOST = "The host is a host name or an IP address alone, e.g. sftp.example.com."

def ssh_host(value: str, not_one_host: str = _NOT_ONE_HOST) -> str:
    """One host, spelled as an SFTP source and an SSH login compare it."""
```

`not_one_host` is the sentence of a shape refusal. `SftpConfig._host` passes nothing: the config has its own Port field, so "alone" is the right advice there. The SSH login passes `_NOT_A_BOUND_HOST` ("... with an optional port, e.g. sftp.example.com or [2001:db8::7]:2222. An IPv6 address goes in brackets."), because its host field takes a port, and "alone" would be wrong advice there. The old login mapped every host refusal to that sentence (`old:secret_kinds.py:763,767,774`).

| Input | Output or refusal |
|---|---|
| Whitespace around, upper case | trimmed, lower case |
| `[2001:DB8:0::7]` or `2001:db8::7` | `2001:db8::7` (compressed, no brackets) |
| `10.0.0.5` | `10.0.0.5` |
| `sftp_server` | `sftp_server` (an underscore is a label character, as in `sanitize.py:187`) |
| `Bücher.example` | `xn--bcher-kva.example` (IDNA 2003 and IDNA 2008 agree) |
| `straße.example` | `ValueError("Write this host name in its ASCII (xn--) form.")`: both IDNA codecs encode the name, and the two spellings differ (`_ascii_host` rule). This sentence is the same for every caller: it is right in both fields |
| `%` zone, empty label, trailing dot, a label outside `[a-z0-9_](?:[a-z0-9_-]{0,61}[a-z0-9_])?`, over 253 characters, a name that an IDNA codec cannot encode (IDNA 2008 refuses a name of 254 encoded characters, probed with `httpx.URL`), a scheme, a path, `@`, `*` | `ValueError(not_one_host)`: by default "The host is a host name or an IP address alone, e.g. sftp.example.com." |

Why here: the config host and the login's bound host must have one spelling, or `allows` compares two spellings of one host. The vault already owns a host spelling rule (`_ascii_host`, `stored_endpoint`). An ASCII spelling is also what `PrivateAllowlist.admits_name` matches (`sanitize.py:246-252`, it checks the name and its `wire_spelling`).

`KEY_PARSE_ERRORS`, `MAX_RSA_BITS`, `KeyReport` are imported from `app.core.ssh_key_check`, a core module with module-level imports of the standard library only (section 4.3). So core imports nothing from `app.services`. The only such import today is `config.py:1559`.

`SshCredentialsSecret(_SecretBase)`:

```python
class SshCredentialsSecret(_SecretBase):
    model_config = ConfigDict(hide_input_in_errors=True)
    kind: Literal[SecretKind.SSH_CREDENTIALS] = SecretKind.SSH_CREDENTIALS
    username: str            # 1-255, pattern ^[^\s\x00-\x1f\x7f-\x9f]+$, and asyncssh's saslprep
    host: str                # host[:port], IPv6 in brackets, max 253 + len(":65535")
    private_key: CredentialStr | None   # max MAX_PRIVATE_KEY_CHARACTERS, x-textarea
    passphrase: SealedStr | None        # 1..MAX_PASSWORD_CHARACTERS
    password: CredentialStr | None      # max MAX_PASSWORD_CHARACTERS

    @property
    def hint(self) -> str: ...                     # username[-4:]
    def allows(self, hostname: str, port: int) -> bool: ...
    def opening_refusal(self, report: KeyReport | None) -> tuple[str, str] | None: ...
```

| Member | Contract |
|---|---|
| `_short_enough_to_read` (before) | Our length sentences, before any decode (A29.1). The old code raised a `PydanticCustomError`, whose `input` is the over-long secret. Now `_refused_on` with an empty location: in a field validator the error keeps the field's own location and `input=None` (probed on pydantic 2.14.4) |
| `_a_user_name_ssh_can_send` (username) | NEW. asyncssh's `saslprep` (imported in the validator, `asyncssh/saslprep.py`) must accept the name, because `prepare` sends it through `saslprep` (`connection.py:8322-8323`). `SASLPrepError`: "The user name has a character that an SSH login cannot send." The stored value stays as typed. Without this rule, `us😀r` or `user‎` pass the pattern, and at connect the `SASLPrepError` (a `ValueError`) read as a key that does not open (probed, section 0) |
| `_spelled_as_a_source_host` (host) | `_HOST_AND_PORT` split. The host part through `ssh_host(host, _NOT_A_BOUND_HOST)` after one trailing dot is removed. IPv6 back in brackets. Port 1-65535, leading zeros dropped. A bad shape, a bad port, or a host that `ssh_host` refuses as a shape: `_NOT_A_BOUND_HOST`. Only the IDNA refusal keeps its own sentence (the xn-- advice). So the ported test that asserts "An IPv6 address goes in brackets" for every bad host (`old:tests/test_secrets.py:1257-1285`) holds, and none of its cases is an IDNA mismatch |
| `_one_method_and_a_key_that_can_be_read` (after) | Exactly one of `private_key` and `password` (user decision Q1). Both: `_refused_on("password", "An SSH login holds a private key or a password, not both. Remove one of them.")`. Neither: `_refused_on("private_key", "An SSH login needs a private key or a password.")`. `passphrase` only with a key. The cheap header checks (`_key_header_refusal`), raised as field-located refusals (`_refused_on`) |
| `allows(hostname, port)` | `hostname` as `SftpConfig` spells it. Port 22 matches the bound host with or without `:22`. Any other port must be written in the bound host |
| `opening_refusal(report)` | `old:secret_kinds.py:713-734` |

No input in our refusals. `hide_input_in_errors` changes only `str()` and `repr()` of a `ValidationError`. `errors()` still carries each error's `input`, and FastAPI builds `RequestValidationError` from `errors()` (`fastapi/_compat/v2.py:187`), whose `str()` prints it (`fastapi/exceptions.py:204-209`). A bare `ValueError` from a model validator carries the whole model input as `input`: the key, the passphrase and the password. So every refusal of our own in `SshCredentialsSecret` that can see a secret field goes through `_refused_on(field, sentence)` (`old:secret_kinds.py:581-598`), which sets `input=None`: the length checks, the one-method rule, the passphrase rule and the key header checks. Probed on pydantic 2.14.4: a `_refused_on` error raised in a model validator nested in an outer model keeps `input=None` and its field location (`('value', 'password')`). Upstream's `CredentialStr` length check (`secret_kinds.py:146-161`) still puts a too-short password in `input`, for every kind. That is an upstream defect, in `notes-for-user.md`.

Registry places, all required (`sftp-surround.md §2.2`):

| Place | Line |
|---|---|
| `SecretKind.SSH_CREDENTIALS = "ssh_credentials"`, after `GIT_TOKEN` | `secret_kinds.py:114` |
| Module docstring entry | `secret_kinds.py:10-67` |
| `StorableSecret` union | `secret_kinds.py:905-925` |
| `TypedSecret` union | `secret_kinds.py:928-947` |
| `SecretValue` union | `secret_kinds.py:956-978` |
| `_STORABLE_ADAPTER = TypeAdapter(StorableSecret, config=ConfigDict(hide_input_in_errors=True))` | `secret_kinds.py:982` |
| `_KIND_MODELS` | `secret_kinds.py:1068-1087` |
| `_KIND_LABELS`: ("SSH login", "A user name with a private key or a password, for an SFTP server, and the one host it may be used with.") | `secret_kinds.py:1089-1166` |

`GitTokenSecret` does not change.

### 4.3 `backend/app/core/ssh_key_check.py` (new)

Port of `old:backend/app/services/ssh_key_check.py` (section 3.2), moved to `app/core` and run by its file path. Contract:

| Name | Signature | Contract |
|---|---|---|
| `MAX_RSA_BITS` | `int = 4096` | |
| `MAX_RSA_PRIME_GAP_BITS` | `int = 16` | |
| `KEY_PARSE_ERRORS` | `tuple[type[Exception], ...]` | `ValueError`, `OverflowError`, `ZeroDivisionError`, `RecursionError`, `re.error` |
| `KeyReport` | frozen dataclass `opens: bool`, `algorithm: str \| None`, `rsa_bits: int \| None`, `rsa_prime_gap: int \| None` | Properties `rsa_too_large`, `rsa_unbalanced`, `on_a_security_key` |
| `inspect` | `(key: str, passphrase: str \| None) -> KeyReport` | Never raises for a bad key: answers `opens=False` |
| `main` | `() -> None` | stdin JSON `{"key", "passphrase"}`, stdout JSON report |

The module imports the standard library at module level and asyncssh inside `inspect`. It ends with `if __name__ == "__main__": main()`.

Why `app/core`, and why by path. `secret_kinds.py` needs `KEY_PARSE_ERRORS`, `MAX_RSA_BITS` and `KeyReport`, and core must not import from `app.services` (`.claude/rules/architecture.md`). The child must import nothing of the application (A22.1): it opens hostile keys, under a 5 s budget, with an empty environment. A child started with `-m app.core.ssh_key_check`, or a services module that imports an `app.core` module, would run `app/core/__init__.py`, which builds `settings` (914 modules, 0.27 s) and reads a `.env` beside the working folder (section 0). So the parent starts the child with the file's path: `(sys.executable, "-I", str(Path(ssh_key_check.__file__)))`. Run that way, no package initializer runs, `-I` keeps `app/core/` out of `sys.path` (so `app/core/logging.py` cannot shadow the standard `logging`), and the probe in section 0 loaded 66 modules, none of `app`. Upstream does the same for `html_parse/_child.py`, with the same reason (`_child.py:11-13`, `_handler.py:128,314`). One module, so no services module is needed: the parent side (budget, gate, spawn) stays in `organization_secret.py` (section 4.4). A test pins that the file imports nothing of the application (section 7.2).

Rejected option: the html_parse launcher with `start_new_session` and an address-space limit (`html_parse/_handler.py:295-330`). The key child has no children of its own, and the 16 KiB paste limit with the RSA size gate already bound its memory.

### 4.4 `backend/app/services/organization_secret.py` (changed)

Port `old:organization_secret.py:68-160` (constants, gate, `_open_in_a_child`) and `_refuse_a_key_that_does_not_open` (`old:organization_secret.py:734-757`).

| Name | Contract |
|---|---|
| `KEY_CHECK_SECONDS = 5.0` | Child budget, start included |
| `MAX_CONCURRENT_KEY_CHECKS = 2` | Per event loop |
| `_open_in_a_child(key, passphrase) -> KeyReport \| None` | `sys.executable -I <path of app/core/ssh_key_check.py>` (`_KEY_CHECK_COMMAND`, section 4.3), `env={}`, stdin only. `None` on timeout. Kills and reaps the child on timeout and on cancel. Raises `ExternalServiceError(code="SERVICE_BUSY")` when both slots are busy (503, the code of `api/exception_handlers.py:284`) and `InternalError` when the child exits without a report |
| `_refuse_a_key_that_does_not_open(value) -> None` | Only for an `SshCredentialsSecret` with a key. Raises `refused_field(f"value.{field}", sentence)` (`core/field_errors.py:160-171`) |

Call sites: in `create`, after `_check_purpose` and `_refuse_duplicate_name` (`organization_secret.py:317-318`), before `seal_secret`. In `update_reporting`, right after `_refuse_kind_change` (`organization_secret.py:449`) and before the budgets block (`:450-460`). That block takes `hold_subject(..., LockScope.MODEL_PRICING_PER_SECRET, ...)` for a caller without `budgets:manage`, a transaction-scoped advisory lock (`db/locks.py:186-201`), and a child of up to 5 s after it would hold that lock longer. So a refused key takes no lock, and a caller without `secrets:edit` starts no child (`_get` with `Perm.SECRETS_EDIT` at `organization_secret.py:429`).

### 4.5 `backend/app/schemas/secret.py` (changed)

`SecretCreate` (`schemas/secret.py:33`) and `SecretUpdate` (`schemas/secret.py:81`) each get `model_config = ConfigDict(hide_input_in_errors=True)`, with the comment of `old:backend/app/schemas/secret.py`. Pydantic merges it with `BaseSchema.model_config` (`schemas/base.py:23-28`). Probe (section 0): only the outermost model's setting hides the input.

What the setting covers: `str()` and `repr()` of a `ValidationError` from `SecretCreate`, `SecretUpdate` or `_STORABLE_ADAPTER`, which is what reaches a log line. It does not change `errors()`, whose entries keep `input`. Our own refusals in `SshCredentialsSecret` carry `input=None` (section 4.2), so for them `errors()` holds no secret either. The test checks both surfaces (section 7.2). Today nothing in the app logs `errors()` (`api/exception_handlers.py:202` reads only `loc` and `msg`).

### 4.6 The same-address core rule (own commit, D5)

`backend/app/services/rag/ingestion.py`:

```python
@dataclass(frozen=True)
class StoredDocument:
    document_id: str | None = None
    content_hash: str | None = None
    source_revision: str | None = None
    filename: str | None = None
    source_path: str | None = None   # NEW: the stored document's own address

def _stored(doc: DocumentInfo) -> StoredDocument:
    meta = doc.additional_info or {}
    return StoredDocument(..., source_path=meta.get("source_path") or None)
```

`_group_documents` already puts `source_path` in `additional_info` (`vectorstore.py:483-488`). The name fallback finds only a document whose `source_path` is empty or equals its filename (`vectorstore.py:84-85,1602-1612`): an upload, or a document stored without an address. So a name match never answers the listed address. The class docstring's first rule, "Both fields or neither", is already wrong at four fields. It becomes "These facts are one document's, or none", with the reason it keeps (#548). It adds: the revision of a listed file speaks for one address, so a caller compares it only when the two addresses agree.

`backend/app/worker/tasks/rag_tasks.py`, two conditions:

```python
# rag_tasks.py:2129-2134, revision skip
if (
    sync_mode != "full"
    and remote_file.revision
    and existing.document_id
    and existing.source_path == remote_file.source_path      # NEW
    and existing.source_revision == remote_file.revision
):

# rag_tasks.py:2157-2161, record after an equal hash
if (
    remote_file.revision
    and existing.document_id
    and existing.source_path == remote_file.source_path      # NEW
    and existing.source_revision != remote_file.revision
):
```

Comment edits (code comments only, D3):

| Place | Now | New |
|---|---|---|
| `rag_tasks.py:2125-2128` | "its revision follows content, so an equal one is the same bytes without the transfer a hash would need. Never in `full`, and never without a stored document to match." | "its revision follows content, so an equal one is taken as unchanged without the transfer a hash would need. Never in `full`, never without a stored document, and only at that document's own address: a document found by its name (an upload, or one stored without an address) is not at this address, and a revision read at another address says nothing about it." |
| `rag_tasks.py:2162-2163` | "Same bytes under a new revision: remember it, so the next run skips without the download." | "Same bytes under a new revision: remember it, so the next run skips without the download. Only at the document's own address, as above." |
| `connectors/__init__.py:43-45` (`RemoteFile.revision`) | "An opaque value the source changes whenever it reports the file's content or its suffix changed ... It must follow content, not location: a rename or a move must not change it." | Keep, and add: "An equal value is taken as unchanged. A connector whose value can repeat for other bytes (SFTP's size and mtime) says what it misses in its docstring, and a `full` run reads every file." |

Effects:

| Connector | Effect | Evidence |
|---|---|---|
| Dropbox | None in practice. Its address is `dropbox://<id>` and the lookup finds it by that address. A name match would need an upload named like the id. Checked, not only argued: the core commit runs the Dropbox unit and whole-sync tests (section 8), and `test_a_document_at_the_files_own_address_still_skips_and_is_stamped` has a `dropbox://id:...` case (section 7.2) | `dropbox.py:1036`, `vectorstore.py:1593-1612`, `tests/integration/test_dropbox_source_sync.py` (`skipped` counts at `:238`, `:256`, `:286`) |
| SFTP, S3, Git, local paths | A listed file matched to an upload by name is neither skipped nor stamped. It is downloaded and hashed, as before revisions existed | `revision.md` H4 |
| Local folder sync | None. It does not use revisions | `rag_tasks.py:1013-1030` |

Pre-existing and not changed (recorded in `notes-for-user.md`): a listed file matched by name to an upload replaces that upload when its bytes differ (`ingestion.py:186-204`, `rag_tasks.py:2218-2220`).

### 4.7 `backend/app/services/rag/connectors/__init__.py` (changed)

- The `RemoteFile.revision` comment (section 4.6), in the core commit.
- Registry, in the connector commit, after `dropbox` (`__init__.py:297-299`):

```python
from app.services.rag.connectors.sftp import SftpConnector

CONNECTOR_REGISTRY["sftp"] = SftpConnector
```

### 4.8 `backend/app/services/sync_source.py` (changed)

```python
# Names a credential goes under, and never in `config`. The first three are the
# fields the two first connectors held there ... (#937). The last three are an SSH
# login's: a password posted in a config would sit in plaintext in a JSONB column.
_CREDENTIAL_FIELDS = frozenset({
    "service_account_json", "access_key_id", "secret_access_key",
    "password", "private_key", "passphrase",
})
```

The comment at `sync_source.py:60-62` moves back above the set (it sits above `_CHECK_SECONDS` today). `_refuse_a_credential_in_the_config` (`sync_source.py:70-95`) uses the new name. It refuses a name only when the connector's `CONFIG_MODEL` lacks it, and no connector has these three fields (grep of `connectors/*.py`).

The effect reaches every connector, not only SFTP. The refusal runs for every connector type on create, Test connection and update (`sync_source.py:329`, `:370`, `:702`). So a `web`, `git`, `s3`, `gdrive`, `sharepoint`, `dropbox`, `slack` or `odoo` config that holds `password`, `private_key` or `passphrase` is now refused with the vault sentence. Before, a connector without `extra="forbid"` stored such a key and ignored it, and only `odoo` and `slack` refused it (`odoo.py:26`, `slack.py:24`). A stored source that already holds one keeps syncing, because the sync loop does not run this check. But an update of its config is refused until the key is removed: the check reads the merged config (`sync_source.py:692-702`). For SFTP, `extra="forbid"` refuses these keys anyway, and the gain is the vault sentence in place of pydantic's. The study marks the shared set KEEP. A test pins the effect on two other connectors, `s3` and `web` (section 7.2), and a CHANGELOG line says it (section 4.13).

Not a breaking change, so commit 5 has no `!` and no `BREAKING CHANGE:` footer, and the CHANGELOG line goes under `### Changed`, not `### Upgrading`. `AGENTS.md` "Releases" asks for `!` on a change that a deployment has to act on: a removed or renamed route, field or setting, a spec that no longer loads, a migration that drops data, a changed default that alters stored behaviour. This change is none of them. No shipped connector has ever had a config field of these names (`git log -S` for each of `password:`, `private_key` and `passphrase` over `backend/app/services/rag/connectors/` finds no commit). So a config that holds one never configured anything: the value was ignored, and it sat in plaintext in `sync_sources.config`. Nothing that works stops working. The sync loop does not run the check, so a stored source keeps syncing. A caller that posts such a key gets a 400 that names the field (`details.fields`, `sync_source.py:90-95`) and says where a credential goes. Upstream's own refusal of the old names (#937) went under `### Upgrading` because those fields were real and a migration removed them (`CHANGELOG.md`, release 0.0.211, "API callers" item). Commit 5's body gives this reason (section 8).

### 4.9 `backend/app/core/config.py` (comment only)

`config.py:1480-1488`: "Read by workflow HTTP steps, the git, web, S3 and A2A clients and MCP connections" becomes "Read by workflow HTTP steps, the git, web, S3, SFTP and A2A clients and MCP connections". No new setting. `config.py` is not in the coverage gate. Per user decision Q2, `deployment_profile.py:270-272` and `docs/security.md` do not change.

### 4.10 Catalog and frontend

The `services.json` entry goes in commit 2, with the secret kind: the ported tests of `tests/test_secrets.py` store a login with purpose `sftp`. The frontend files go in commit 5.

| File | Change | Evidence |
|---|---|---|
| `backend/app/core/catalog/services.json` | Entry after `dropbox`: `{"id": "sftp", "label": "SFTP server", "category": "connector", "kind": "ssh_credentials", "help_url": "https://man.openbsd.org/ssh-keygen.1", "description": "An SSH login an SFTP sync source reads a folder with, bound to its host. Prefer a key to a password."}`. No `icon` key: SFTP has no brand | A9, `services.json` (`sandboxd` has no icon), `secret_purposes.py:64-69` |
| `frontend/src/components/vault/provider-icon.tsx` | `sftp: Server` in `SERVICE_MARKS`, `Server` imported. Without it the vault draws an "s" monogram | `provider-icon.tsx:3-15,32-58,120-121` |
| `frontend/src/components/vault/provider-row.test.tsx` | Row `["sftp", "lucide-server"]` in "draws what a service does" | `provider-row.test.tsx:27-38` |
| `frontend/src/types/secrets.ts` | `"ssh_credentials"` in `SecretKind` | `types/secrets.ts:13-31` |
| `frontend/src/components/rag/connector-icon.tsx` | `import { Database, Globe, Server }`. `type === "web" ? Globe : type === "sftp" ? Server : Database`. Docstring names the server glyph | `connector-icon.tsx:3,24-26,39` |
| `frontend/src/components/rag/connector-icon.test.tsx` | "draws an SFTP server as a server" (old test) | `old:frontend/src/components/rag/connector-icon.test.tsx` |

No message file changes: kind labels come from the backend, and the wizard is generated from schemas (`sftp-surround.md §2.8`).

### 4.11 Dependency, import cost, gates

`backend/pyproject.toml`, at the end of `dependencies` (`pyproject.toml:250`):

```toml
    # The SFTP sync connector's client, and the check of an SSH key as the vault
    # stores it. The floor is two advisories: GHSA-rw4j-r22c-9gc3 (fixed in 2.24.0)
    # and GHSA-q8m6-9rfx-39rf (fixed in 2.24.1). `bcrypt` is already a direct
    # dependency. The extra says why an encrypted OpenSSH key opens.
    # EPL-2.0 OR GPL-2.0-or-later, reviewed in licenses/policy.toml.
    "asyncssh[bcrypt]>=2.24.1",
```

Then `uv lock`. asyncssh 2.24.1 stays the locked version. Mirage's extra keeps its own `mirage-ai[ssh]` requirement, and both resolve to the one locked asyncssh.

| Gate | Change |
|---|---|
| `backend/tests/test_import_cost.py:21-26` | `"asyncssh": "an SFTP source, and checking an SSH key as it is stored"` in `DEFERRED` |
| ty override list | `"app/core/ssh_key_check.py"` after `"app/core/secret_kinds.py"` (`pyproject.toml:687`). `"app/services/rag/connectors/sftp.py"` after `dropbox.py` (`pyproject.toml:723`), comment "Which host is sent the SSH login, and what a server it chose may send back." |
| coverage include list | The same two lines at the same positions (`pyproject.toml:1844`, `pyproject.toml:1880`). `test_coverage_gate.py:263-268` checks that the two lists are equal |
| deptry | No change: `DEP001`/`DEP003` are ignored and asyncssh is now used and declared (`pyproject.toml:412-418`) |

### 4.12 Licence script, policy, notices (own commit, D11)

| File | Change |
|---|---|
| `scripts/license_inventory.py` | Imports `InvalidLicenseExpression`, `canonicalize_license_expression` and `packaging.licenses._spdx.LICENSES`. `DEPRECATED_SPDX_IDS`. `python_license` reads `spdx_expression(license_field)` right after `License-Expression`. New `spdx_expression(text) -> str \| None` and `superseded(identifier) -> bool`, as `old:scripts/license_inventory.py` (`591e9a6ea1`) |
| `licenses/policy.toml` `[review.python."tqdm"]` | `license = "MPL-2.0 AND MIT"`, obligations name both texts |
| `licenses/policy.toml` `[review.python."asyncssh"]` | New, after `tqdm`. `license = "EPL-2.0 OR GPL-2.0-or-later"`, `status = "accepted"`, taken under EPL-2.0 without electing the Secondary License. Names `app/services/rag/connectors/sftp.py`, `app/core/secret_kinds.py` (header check, user-name check) and `app/core/ssh_key_check.py` (child) as the importers. The AGPL question goes to the PR description, not the entry (A20.8) |
| `THIRD_PARTY_NOTICES.md` | `make licenses` (`Makefile:789-790`). Expected rows: `asyncssh` new, `sniffio` and `tqdm` changed (probe in section 0) |
| `backend/tests/test_license_inventory.py` | The five old tests |

### 4.13 Docs

Each English page changes with `.pl.md`, `.de.md`, `.es.md`, each restamped with `python3 scripts/check_docs_i18n.py --update <page>.<locale>.md`. `README.md` has a fourth translation, `README.tr.md` (`scripts/docs_i18n.py:50`, `locales_for` answers `pl`, `de`, `es`, `tr`). README translations record their fingerprint in an HTML comment (`AGENTS.md` "Documentation"). Prose in ASD-STE100.

The `--update` list: 25 translations, each recorded after it is rewritten, in one `python3 scripts/check_docs_i18n.py --update <paths>` run from the root:

- `docs/howto/configure-sync-sources.{pl,de,es}.md`
- `docs/secrets.{pl,de,es}.md`
- `docs/file-processing.{pl,de,es}.md`
- `docs/configuration.{pl,de,es}.md`
- `docs/data-protection.{pl,de,es}.md`
- `docs/licenses.{pl,de,es}.md`
- `docs/howto/add-sync-connector.{pl,de,es}.md` (user decision Q3)
- `README.{pl,de,es,tr}.md`

`CHANGELOG.md` has no translation: its entries stay English (`scripts/docs_i18n.py:44-46`).

| Page | Change |
|---|---|
| `docs/howto/configure-sync-sources.md` | Intro list (`:3-5`), CLI comment (`:34`), a CLI example "Add an SFTP source", UI step 3 and step 5 (Test connection, `:142-149`: for SFTP it waits less than a sync does, so a slow server can fail the test and still sync), "What a second sync does" (`:203-229`): an SFTP file with an unchanged size and mtime is skipped without a download, and what that misses. New section "SFTP setup" after "Dropbox setup": 1. get the host key (`ssh-keyscan`, compare `ssh-keygen -lf` with the administrator's), 2. add an SSH login to the Vault (user name, bound host, key with passphrase or password, a key preferred), 3. config fields table, 4. what a sync reads and transfers (address, revision, the gap, the bounds, the cap, links and special files skipped, names left out, four folders at a time, a file changed after the listing fails once), 5. network (the allowlist and its reach: every organization, every port, the pinned key, no `~/.ssh`, no agent, no Kerberos, confine the account, OpenSSH `PerSourcePenalties`). One sentence on `LOGNAME`: a worker or API process that runs under a user ID with no user name (for example a pod whose UID the platform picks) needs `LOGNAME` set in its environment, and without it every SFTP sync and Test connection stops with a sentence that says so (E36). One sentence on the address: it holds the user name, the host and the port, so a change of any of them in the source or its SSH login gives every file a new address, and the next complete run ingests every file again and removes the old documents (`rag_tasks.py:1578-1582,2112-2116`). How to run `full` once: set the source's mode to `full`, trigger a sync, wait until that run has finished, set the mode back. A run reads the mode when it starts (`rag_tasks.py:1889`), and the trigger route takes no mode (`api/routes/v1/rag.py:820-838`). Troubleshooting: an entry for each sentence of section 6, and "SFTP (`sftp`) is available." in the list under "Unknown connector type" (`:1033-1042`) |
| `docs/secrets.md` | Row `ssh_credentials` in the kinds table (`:98-112`). A paragraph beside `git_token`'s (`:134-137`): the bound host, the key opened at save in a child process with a 5 s budget, RSA at most 4096 bits, no security keys, the hint is the user name's end |
| `docs/file-processing.md` | `:2044-2049`: SFTP's size and mtime as a revision that can miss a change, `full` as the remedy, and the skip before the download only for a document stored at the file's own address (D5). `:2145-2148`: `ssh_credentials` in the kind sentence ("..., an `aws_credentials` pair for S3, a `git_token` for a Git repository or an `ssh_credentials` login for an SFTP server, declared ..."). `:2163-2165`: the refusal bullet. It names no field today ("Posting the old field names is answered with ..."), and becomes "Posting the old field names, or an SSH login's `password`, `private_key` or `passphrase`, is answered with ...", for every connector (section 4.8). `:2335-2337`: SFTP shipped as the `sftp` connector, with a link |
| `docs/howto/add-sync-connector.md` | User decision Q3. `:117-120`, the `RemoteFile.revision` bullet: "A file whose revision equals the stored one is skipped before the download" becomes "A file whose revision equals the one stored at the file's own address is skipped before the download" (D5). The same clause in `add-sync-connector.pl.md:128-131`, `.de.md:130-133` and `.es.md:125-128`. Nothing else on the page changes |
| `docs/configuration.md` | `:74`: SFTP in both reader lists of the `OUTBOUND_PRIVATE_ALLOWLIST` cell: "Read by ... the `git`, `web`, `s3` and `sftp` connectors ..." and "wherever the name is resolved (workflow HTTP steps, git, web, S3, SFTP, A2A, ...)" |
| `docs/data-protection.md` | `:270`: an SFTP source pulls documents in too. Its login sends the server the user name and the password, or a signature made with the key, and the key itself never leaves |
| `docs/licenses.md` | `:50`: the evidence list adds "a `License` field that is a valid SPDX expression". `:109`: `tqdm` is `MPL-2.0 AND MIT`. A new row "EPL-2.0 OR GPL-2.0-or-later (`asyncssh`)" with the obligation and how it is met |
| `README.md` (+ de, es, pl, tr) | `README.md:378` and `:410`, `README.tr.md:382` and `:414` (and the same two lines in de, es, pl): name SFTP servers among the sync sources. Restamp `README.tr.md` too: the i18n check in `make lint-backend` fails on a stale one |
| `CHANGELOG.md` `[Unreleased]` | `### Added`: the connector, the SSH login kind, Test connection for SFTP, and in the same entry: an SFTP file is compared with a stored revision only at its own address. `### Changed`: a sync source's config that holds `password`, `private_key` or `passphrase` is refused for every connector, as `service_account_json` and the S3 keys already are. A source that already holds one keeps syncing, and an edit of its config must remove the key. Not under `### Upgrading` and not breaking: no shipped connector ever read these keys (section 4.8). `### Fixed`: the licence inventory reads a valid SPDX `License` field (`sniffio`, `tqdm` rows). `### Upgrading`: hosts already in `OUTBOUND_PRIVATE_ALLOWLIST` are now also reachable over SSH by SFTP sources of every organization, on every port. Review the list. MINOR by the release table. No "Fixed" entry for the same-address rule: before SFTP, only Dropbox reports a revision, and its id address matches no upload, so no release could show that defect (`dropbox.py:1012-1037`, `vectorstore.py:1602-1612`) |

Not changed: `docs/about/*` and the README figures (D12). `docs/howto/add-sync-connector.md` changes by one clause only (user decision Q3). `docs/security.md`, `docs/deploy.md` and `deployment_profile.py` stay as they are (user decision Q2: only the `config.py` comment and the pages in the requirements' list name SFTP as an allowlist reader).

## 5. Data flow

Every run: `remote_version` answers `None` (base default), so every run lists (`rag_tasks.py:2048-2065`). The listing goes through `_parse`, `_login`, `_client` (resolve, pin, dial, session) and `_walk`. A successful listing sets `credential_refused = False` (`rag_tasks.py:2069`). Each problem counts as a failed file and a note (`rag_tasks.py:2084-2086`). Then, for each listed file in path order, the sync loop looks the file up at its address (`rag_tasks.py:2112-2116`).

| Case | Listing | Revision decision (`rag_tasks.py`) | `_fetch` | Outcome |
|---|---|---|---|---|
| First run | `size:mtime` per file | No stored document: no skip | L1, OPEN, F1, reads, F2, L2 agree with the listing. Returns `None` | Ingested with `source_revision=remote_file.revision` (`:2242`). Run `done` |
| Unchanged file | same `size:mtime` | Stored document at the same address, equal revision: skipped before the download (`:2129-2137`) | not called | `skipped`. The name is refreshed if it moved (`:2136`) |
| `touch` (new mtime, same bytes) | new revision | Not equal: download | as first run | Hash equal (`:2149-2156`). Same address, so `record_source_revision` (`:2157-2166`). `skipped`. The next run skips without a download |
| Edit | new revision | download | as first run | Hash differs: ingested, replaces its own document, `updated` |
| Edit that keeps the size and the whole-second mtime | equal revision | skipped | not called | The known gap (D3). Only a `full` run reads it |
| `full` mode | any | Never skips (`:2130`, `:2150`) | every file | Every file re-ingested, `updated` |
| File changed after the listing, before its fetch | old revision | download | Step 4: L1 size or mtime differs from the listing. `ExternalServiceError` before any byte | Failed file, note `"<name>: <name> changed after this sync listed it ..."` (`:2273-2282`). Its stored document stays: it was claimed at `:2115-2116`. Run `error`. The next run reads it |
| File changed while read | revision | download | F2 differs from F1 in size, mtime or type, or in owner, group or mode: `ExternalServiceError` | As above |
| File replaced (renamed over) while read | revision | download | L2 differs from L1 where FSTAT reads the handle (OpenSSH, ProFTPD, the in-process server): `ExternalServiceError` "was replaced while it was downloaded". Where FSTAT reads the path (SFTPGo, MINA), F2 differs from F1 first: the "changed while it was downloaded" sentence (`real-servers.md` note 2) | As above |
| File deleted before or while read | revision | download | "No such file", `_gone` lists the parent once and does not find the name. Or the parent answers "no such file" while a STAT of the root still answers a folder (a deleted subfolder, also under a root that is a link to a folder): `WithdrawnFile` | Not a failure. `total -= 1` (`:2269-2272`). Left out of the listed set (`:1581`). Its old document is removed when the listing is complete. Run `done` |
| Root removed, renamed or unmounted after the listing | revision | download | "No such file", the parent answers "no such file", and the STAT of the root does not answer a folder: E29 `ExternalServiceError` | Each later file fails, documents kept. Run `error`. The next run meets E14 and removes nothing. Without the root check, every later file would be withdrawn and its document removed in a run that shows `done` |
| "No such file" but the parent still lists it | revision | download | `ExternalServiceError` | Failed file. Document kept |
| File over the cap | no revision (`_remote_file`) | always downloads | L1 or F1 over the cap: `BadRequestError`, no byte read | Failed file on every run, visible |
| Upload with the same filename (H4) | `/a/report.pdf` and `/b/report.pdf`, same `size:mtime`, `/a` holds the upload's bytes | `/a`: name match, address differs, so no skip. Hash equal, address differs, so no stamp. `/b`: name match, no skip | `/a` and `/b` downloaded | `/a` skipped as same bytes. `/b` ingested (it replaces the upload, a pre-existing upstream rule). Never skipped on the upload's revision |
| Refused login | first connect | n/a | n/a | `list_files` raises `SourceCredentialRefused`. Outer handler: `failed = max(failed, 1)`, note first, nothing removed, source flagged (`:2351-2361`, `:2444`). Run `error`, `sync_failed` notification. The next good listing clears the flag |
| Stored key that does not open | first connect | n/a | n/a | As refused login |
| Wrong host key | first connect | n/a | n/a | `BadRequestError` with the host key sentence. Outer handler, not flagged |
| No local user name (E36), for example a pod whose UID has no passwd entry | first connect, in `_options` | n/a | n/a | `ConfigurationError` that names `LOGNAME`. Outer handler, not flagged. Nothing dialled |
| User name, host spelling or port changed in the source or its SSH login | new `source_path` for every file (K14) | No document at the new addresses: no skip | every file | Every file ingested again under its new address. On a complete listing the old documents are removed (`:1578-1582`). The docs say so (section 4.13) |
| Lost connection or stall during downloads, reconnect works | | | The request that failed raises `ExternalServiceError` and the connection is dropped | That file fails. The next file reconnects, and the run goes on |
| Lost connection, reconnect fails | | | `_client` raises `SourceChangedDuringSync`, or `SourceCredentialRefused` for a login or key | Re-raised by the file loop (`:2265-2268`). The run stops, nothing removed, no state stored. Flagged only for the credential case |
| Partial listing (unreadable subfolder, untyped entries, a bound) | `complete=False`, problems | normal for listed files | normal | Problems count as failed. Removal skipped with the note "could not be listed completely" (`:1567-1574`). Run `error` |
| Bad names in a folder | `complete=True`, one problem per folder and kind | normal | normal | Counted as failed. Removal still runs |
| Root missing, unreadable, or the listing stalls or loses the connection | raises | n/a | n/a | Outer handler. Nothing removed |
| User cancel | | | | Checked between files (`:2094-2097`). `aclose` in `finally` (`:2362-2363`) |
| Test connection | n/a | n/a | n/a | `check_connection` validates the config (5 s), then `check()` under 20 s: login, host key, one READDIR of the root, all under the check deadline of 12 s (section 4.1.1). `ConnectionCheck(ok=True)`, also for a root that holds nothing, or `ok=False` with the first refusal's sentence. `aclose` after it, bounded by 3 s |

## 6. Errors and outcomes

`<h>` is the host as the config spells it. `<u>` is the login's user name. `<n>` is a shown file name. `<r>` is the shown root. `<s>` is a number of seconds.

| # | Failure | Raised in | Exception and sentence | Sync loop | User sees |
|---|---|---|---|---|---|
| E1 | No credential, another kind | `_login` | `BadRequestError`: "This SFTP source has no credential. Add an SSH login to the Vault and choose it as the source's credential." / "An SFTP source needs an SSH login, and the credential it names is not one." | `list_files` raises: outer handler `:2351-2361` | Run `error`, the sentence first in the log |
| E2 | Login bound to another host or port | `_login` | `BadRequestError`: "This SSH login was added for <bound>, and the source names <h>:<port>. A login is sent only to the host it was added for." | outer | As E1 |
| E3 | Host refused by the address check | `validate_config`, `_connect` | `ConfigRefusal(field="host")` on save. `BadRequestError(str(UrlRefusedError))` at sync | outer | The form marks Host. The sync log names the host, never a URL |
| E4 | No address reachable | `_connect` | `ExternalServiceError`: "<h> could not be reached on port <p>." | outer | As E1 |
| E5 | Connect timeout, or the check deadline spent | `_connect`, `_left` | `ExternalServiceError`: "<h> did not answer within <s> seconds." `<s>` is the number that ran out: the dial bound of the mode, `self._connect_seconds()` (`CONNECT_SECONDS`, 30, in a sync, `CHECK_CONNECT_SECONDS`, 8, in Test connection), or `CHECK_SECONDS` (12) when the check deadline was the smaller (section 4.1.1). Never `CONNECT_SECONDS` in Test connection | outer | As E1. In Test connection, a finding |
| E6 | Host key not the pinned one | `_refused` | `BadRequestError`: "<h> did not prove that it holds the host key in this source's settings. Check the key with the server's administrator." | outer | Not flagged |
| E7 | Key exchange failed | `_refused` | `BadRequestError`: "<h> and this worker could not agree on a host key or a cipher. Check that the server has a key of the type in this source's settings." | outer | Not flagged. On OpenSSH and SFTPGo the same cause shows as E10 (A13) |
| E8 | Login refused | `_refused` | `SourceCredentialRefused`: "The login to <h> as <u> did not complete. Check the user name and the key or password in the Vault." | outer, `credential_refused = True` (`:2354-2355`) | Source flagged until a good run |
| E9 | Server lets the client in without a login | `_refused` (`PermissionDenied` with asyncssh's reason "Trivial auth disabled", `connection.py:2642-2643`) | `BadRequestError`: "<h> let this worker in without checking its login, so the sync stopped. Check the server's settings." | outer | Not flagged: the credential is not at fault |
| E10 | Connection lost during the handshake | `_refused` | `ExternalServiceError`: "The connection to <h> was lost." | outer | As E1 |
| E11 | Stored key does not open, or a stored login fails its re-parse | `_options` (around `import_private_key` only, and around the re-parse) | `SourceCredentialRefused`: "The private key in the Vault could not be read with its passphrase." / "The SSH login in the Vault does not pass this version's checks. Store it again." (key text and validation text never chained: `from None`) | outer | Flagged |
| E12 | No SFTP subsystem | `_refused` (`ChannelOpenError`) | `BadRequestError`: "<h> has no SFTP service for <u>." | outer | Not flagged |
| E13 | Unusable session start, other `asyncssh.Error`, or any other `Exception` from `asyncssh.connect` | `_refused`, `_connect` | `ExternalServiceError`: "<h> answered the start of the SFTP session in a way this worker cannot use." / "<h> closed the connection." The exception's type and `_shown` text go to the log | outer. On a reconnect, E34 | As E1 |
| E14 | Root missing or not a folder | `_root_refused` | `BadRequestError`: "There is no folder <r> on <h>, or it is not a folder." | outer | Nothing removed |
| E15 | Root not readable | `_root_refused` | `BadRequestError`: "The account <u> may not read the folder <r> on <h>." | outer | Nothing removed |
| E16 | Root fails otherwise | `_root_refused` | `ExternalServiceError`: "<h> could not list the folder <r>. Check that it is a folder the account may read." | outer | Nothing removed |
| E17 | Subfolder not readable | `_visit` | problem "The folder <f> could not be read.", `complete=False` | `:2084-2086`, `:1567-1574` | Failed count, note, no removal |
| E18 | Bad names | `_Walk.note` | problem, `complete` kept | `:2084-2086` | Failed count, note |
| E19 | Untyped entries | `_Walk.note` | problem, `complete=False` | as E17 | as E17 |
| E20 | A bound reached | `_Walk.stop` | problem "The listing of <h> stopped at ... Choose a narrower folder.", `complete=False` | as E17 | as E17 |
| E21 | Stall or lost connection in the listing | `_call` | `ExternalServiceError` | outer | Nothing removed |
| E22 | File over the cap | `_readable`, `_read` | `BadRequestError` with `size_bytes`, `limit_bytes` | per file `:2273-2282` | Failed file, note |
| E23 | Changed after the listing | `_fetch` step 4 | `ExternalServiceError` (section 4.1.4) | per file | Failed file, document kept, next run reads it |
| E24 | Changed or replaced while read: F2 against F1 (size, mtime, type, owner, group, mode), L2 against L1 | `_fetch` step 9 | `ExternalServiceError`: "<n> changed while it was downloaded. ..." / "<n> was replaced while it was downloaded. ..." A rename over the path gives the second sentence where FSTAT reads the handle, and the first where it reads the path (SFTPGo, MINA, section 4.1.4 step 9) | per file | as E23 |
| E25 | Opened file is not the listed one | `_fetch` step 6 | `ExternalServiceError`: "The server opened a file for <n> that is not the file it listed. Check that nobody can replace files in this folder with links." | per file | as E23 |
| E26 | Not a regular file at L1 or F1 | `_readable` | `ExternalServiceError`: "The server listed <n> as a file, and now says it is not one." | per file | Failed file |
| E27 | Deleted, confirmed by the parent listing, or by a parent that is gone while the root still answers | `_unread` | `WithdrawnFile`: "<n> was deleted before/while it was downloaded." | `:2269-2272` | Not a failure. Document removed on a complete listing |
| E28 | "No such file", parent still lists it | `_unread` | `ExternalServiceError`: "The server lists <n>, but answers that it does not exist." | per file | Failed file |
| E29 | Parent listing cannot confirm: it fails, it passes `MAX_NAMES` or the file deadline, or the parent is gone and a STAT of the root does not answer a folder | `_names_in` | `ExternalServiceError`: "The server answers that <n> does not exist, and its folder could not be listed to confirm it." | per file | Failed file, document kept |
| E30 | Read refused | `_ask` | `BadRequestError`: "The account <u> may not read <n>." / `ExternalServiceError`: "The server refused to read <n>." | per file | Failed file |
| E31 | Longer reply, short file, deadline | `_read`, `_fetch` | `ExternalServiceError` (sentences of `old:sftp.py:854-856,1484-1497`). The deadline sentence names the file's own deadline: "<n> did not download within <s> seconds.", `<s>` = `target.seconds` = `_file_seconds(cap)` (1205 at the default cap), not `FILE_SECONDS` | per file | Failed file |
| E32 | Stall or lost connection in a fetch | `_call` | `ExternalServiceError`, connection dropped | per file | That file fails, the next reconnects |
| E33 | Reconnect refused (login, key) | `_client` | `SourceCredentialRefused` | re-raise `:2265-2268`, outer | Run stops, flagged |
| E34 | Reconnect fails otherwise | `_client` | `SourceChangedDuringSync`: "The sync lost its connection to <h>, and a new connection failed: <reason>" | re-raise, outer | Run stops, nothing removed |
| E35 | CLOSE refused or stalled | `_close` | logged, or the connection dropped | none | Nothing for the file |
| E36 | No local user name (a UID with no passwd entry and no `LOGNAME`, `USER`, `LNAME` or `USERNAME`) | `_options`, step (1) | `ConfigurationError`: "This worker has no user name, and the SSH client needs one. Set LOGNAME in the environment of the API and the worker." | outer (first connect only: `_options` runs once a sync) | Not flagged: a deployment fault. In Test connection, a finding |
| E37 | Test connection, any of E1-E16, E21, E36, E39 or E42 | `check` | `ConnectionCheck(ok=False, findings=[sentence])` | n/a | The wizard lists the sentence |
| E38 | Test connection past 20 s | `sync_source.py:377-383` | `ConnectionCheck(ok=False, findings=["The check did not finish within 20 seconds."])` | n/a | As E37. The check deadline (section 4.1.1) makes this a fallback only |
| E39 | The host name does not resolve | `_connect` (`resolve_pinned_url`, `sanitize.py:445-448`) | `BadRequestError(str(SSRFBlockedError))`: "Blocked: unable to resolve hostname '<h>'", upstream's sentence, as `git.py` passes it | outer. On a reconnect, E34: a lookup that fails between files stops the run | As E1 |
| E40 | The worker cannot write the file (for example no space in its temp folder) | `_read` (`dest_path.open("wb")`, `write`) | raw `OSError`, as upstream's `_http.py:87` | per file, reduced to its type (`failures.py:99-104`) | "(OSError)" and the worker log. Every later file fails the same way |
| E41 | A stored config that `_parse` no longer accepts (after a later rule change) | `_parse` in `list_files` | raw pydantic `ValidationError`, as SharePoint's own `model_validate` raises it (`sharepoint.py:693`) | outer, reduced to its type | "(ValidationError)". Nothing removed |
| E42 | Test connection: the name lookup outlives the check deadline | `_connect` | E5's sentence with `CHECK_SECONDS` | n/a | A finding |

Server text never reaches a sentence. It goes to `logger.warning` through `_shown` (A20.14, A26.2).

## 7. Test strategy

Markers: "S" = `@pytest.mark.security`. `tests/test_security_marker.py` requires it for a test whose function or module name contains `tenant`, `permission`, `budget`, `approval`, `secret` or `plaintext`, and refusal tests carry it too (`.claude/skills/backend-tests/SKILL.md:108-110`). `tests/test_secrets.py`, `tests/test_secret_purposes.py`, `tests/api/test_secret_routes.py` and `tests/api/test_no_secret_escapes.py` carry a module-level marker already.

Marks: PORT = ported unchanged but for imports, and in section 7.3 the call change that its preamble names for every test. SEAM = ported and changed with the seam: the row says what changes. NEW = new. "R" = also runs against a real server.

### 7.1 Unit: `backend/tests/test_sftp_connector.py`

Module `pytestmark = pytest.mark.anyio`. No network: `asyncssh.connect` is replaced by `_Dialler`, and `resolve_pinned_url` by `_pin` or `getaddrinfo` by `_resolve_to`.

| Group | Tests | Mark |
|---|---|---|
| Form | S `test_a_host_with_a_scheme_path_user_or_port_is_refused_on_the_host_field`, S `test_port_zero_is_refused_rather_than_read_as_eighty`, S `test_a_relative_root_or_one_with_dot_dot_is_refused`, `test_a_root_folder_is_kept_absolute_with_single_slashes`, S `test_a_known_hosts_line_a_pem_block_or_an_unknown_key_type_is_refused_as_a_host_key`, `test_a_host_key_line_is_kept_without_its_comment`, `test_the_host_key_field_is_drawn_as_a_text_area`, S `test_validate_config_names_the_field_it_refuses`, `test_the_address_check_runs_off_the_event_loop`, S `test_the_url_checked_for_ssrf_always_names_the_port` | PORT |
| Form | `test_an_internationalized_host_is_stored_idna_encoded_and_an_ipv6_host_without_brackets` (adds `straße` with the xn-- sentence: the only test of the `SftpConfig` spelling, as `tests/test_secrets.py` does not import `SftpConfig`), S `test_validate_config_refuses_a_host_inside_the_network_on_the_host_field` | SEAM |
| Form | S `test_a_config_with_a_field_it_does_not_know_is_refused`, S `test_a_list_of_file_types_is_bounded_and_the_field_named`, `test_a_list_of_file_types_within_the_bounds_once_trimmed_and_deduplicated_is_taken` | NEW |
| Address | `test_the_address_names_the_user_host_and_port_and_keeps_the_path_raw`, `test_an_ipv6_source_lists_with_a_login_bound_to_its_address`, `test_a_user_name_with_at_or_slash_is_encoded_in_the_address` | PORT |
| Credential | S `test_a_source_without_a_credential_or_with_another_kind_is_refused`, S `test_a_secret_bound_to_another_host_or_port_is_refused_before_anything_is_dialled` | SEAM (`download_file`) |
| Connection | S `test_the_connection_options_read_nothing_from_the_worker`, `test_compression_is_never_negotiated`, S `test_each_pinned_address_is_dialled_numerically_and_never_the_name`, `test_the_sftp_session_takes_names_as_bytes_and_speaks_version_3`, `test_a_connection_lost_during_a_request_is_dropped_and_the_next_file_opens_a_new_one`, `test_an_sftp_session_that_ended_while_its_connection_stays_open_is_opened_again`, `test_a_refused_sftp_session_does_not_leave_its_connection_open`, `test_the_private_key_is_opened_once_a_sync_and_reused_to_reconnect`, `test_the_private_key_opens_off_the_event_loop`, S `test_no_log_record_holds_a_secret_of_the_login`, `test_when_every_address_fails_the_last_one_decides_the_sentence`, S `test_a_server_s_message_reaches_the_log_on_one_line` | PORT |
| Connection | S `test_no_refusal_carries_the_servers_own_text` (its mapping table now expects `SourceCredentialRefused` for `PermissionDenied`, and E5 names the bound in use), `test_the_connection_options_bound_the_connect_and_keep_it_alive` (the old sync case, and a case with `_deadline` set as `check()` sets it: `connect_timeout` and `login_timeout` are `CHECK_CONNECT_SECONDS`), S `test_a_refused_address_moves_on_to_the_next_and_a_login_refusal_does_not` (`SourceCredentialRefused`), S `test_a_private_key_that_does_not_open_is_the_credential_refused` (was `..._is_not_tried_again_in_the_same_sync`), S `test_a_damaged_private_key_is_refused_in_our_words` (`SourceCredentialRefused`) | SEAM |
| Connection | S `test_a_refused_login_is_the_credential_refused`, `test_a_server_that_lets_anyone_in_is_not_the_credential_refused`, `test_a_failed_reconnect_stops_the_sync` (was `test_a_connect_that_fails_is_not_tried_again_in_the_same_sync`: dialled once, `SourceChangedDuringSync`, sentence names the cause), S `test_a_login_refused_on_a_reconnect_is_the_credential_refused`, `test_a_failed_first_connect_is_raised_as_it_is` | NEW |
| Connection | S `test_a_worker_with_no_user_name_is_told_to_set_logname_and_the_credential_is_not_flagged` (`getpass.getuser` patched to raise `OSError`, and `KeyError`: `list_files` raises `ConfigurationError` naming `LOGNAME`, not `SourceCredentialRefused`, nothing dialled; `check()` gives it as a finding). `test_a_handshake_that_breaks_with_another_error_is_the_servers_fault` (`_Dialler` raises `IndexError`: E13 on the first connect, `SourceChangedDuringSync` on a reconnect, a finding in `check()`, never a raw `IndexError`). S `test_a_stored_login_that_no_longer_passes_its_checks_is_the_credential_refused_in_its_own_words` (a login built with `model_construct`: E11's second sentence, not the key sentence) | NEW |
| Test connection | `test_the_check_deadline_and_the_key_open_fit_inside_the_api_limit` (`CHECK_SECONDS + organization_secret.KEY_CHECK_SECONDS < sync_source._CHECK_SECONDS`, and each check bound at most `CHECK_SECONDS`), `test_a_connection_test_uses_its_own_shorter_bounds` (E5 says 8 seconds), `test_a_connection_test_with_three_silent_addresses_ends_by_its_deadline_with_our_sentence` (`_Dialler` stalls each pinned address. `CHECK_SECONDS`, `CHECK_CONNECT_SECONDS` and `CHECK_REQUEST_SECONDS` are patched small on the module, which `check()`, `_connect_seconds()` and `_request_seconds()` read at call time: elapsed time under the patched `CHECK_SECONDS` plus a margin, finding is E5 with the patched `CHECK_SECONDS`), `test_a_connection_test_whose_name_resolves_slowly_ends_by_its_deadline` (`resolve_pinned_url` blocks on an event the test sets at its end: E42), S `test_a_connection_test_reports_a_missing_credential_and_a_wrong_host_binding_as_findings`, `test_the_connector_listing_offers_a_connection_test_for_sftp` (`list_connectors()` gives `can_check=True`) | NEW |
| Root sentences | `test_a_root_that_cannot_be_listed_is_shown_without_its_line_breaks`, `test_the_depth_bound_shows_the_root_without_its_line_breaks` | PORT |
| Change signal | `test_an_sftp_source_has_no_version_so_every_run_lists` | PORT |
| Bounds | `test_a_request_past_its_deadline_aborts_the_connection_before_it_waits`, `test_a_request_the_stall_aborted_reports_the_stall` ("within 0.2 seconds"), `test_aclose_is_safe_twice_and_before_a_connection`. The first two patch `REQUEST_SECONDS`, which `_call` reads at call time (section 4.1.1) | PORT |
| Bounds | `test_a_connection_that_does_not_close_in_time_is_aborted`, parametrized `sync` and `check`. `sync`: as the old test, `REQUEST_SECONDS = 0.05`, and also `CHECK_REQUEST_SECONDS = 30`. `check`: `_deadline` set as `check()` sets it, `CHECK_REQUEST_SECONDS = 0.05` and `REQUEST_SECONDS = 30`. Each case: `close` then `abort`, under `fail_after(5)`. A mode mixed up waits 30 s and fails | SEAM |
| Bounds | `test_a_file_deadline_grows_with_the_upload_cap_and_never_falls_below_its_floor` (`_file_seconds(mb * _MIB)` for 10, 100 and 500: 1200, 1205 and 6024 seconds). That `_fetch` uses it, with the cap read at call time, is pinned in section 7.3 by `test_a_download_past_its_deadline_fails_and_the_next_file_reads` | NEW |
| Stat | `test_the_stat_revision_needs_both_size_and_mtime`, `test_the_file_type_constants_are_asyncssh_s` | PORT |
| Allowlist | S `test_a_private_host_is_refused_unlisted_and_accepted_listed_by_validate_config`, S `test_a_private_host_is_dialled_only_when_listed`, S `test_a_listed_host_that_resolves_to_loopback_link_local_or_metadata_is_still_refused`, S `test_a_host_on_the_mcp_allowlist_is_not_an_sftp_host` | SEAM (`OUTBOUND_PRIVATE_ALLOWLIST`, real guard below `getaddrinfo`) |

### 7.2 Unit: other files

| File | Tests | Mark |
|---|---|---|
| `backend/tests/test_ssh_key_check.py` | The 8 old tests (SEAM: imports from `app.core.ssh_key_check`, and the `__main__` test uses `runpy.run_path`). NEW `test_the_child_file_imports_nothing_of_the_application`: `sys.executable -I -c` runs the file with `runpy.run_path(<path>, run_name="probe")` and prints whether any `app` module is in `sys.modules`. The answer must be no | SEAM + NEW |
| `backend/tests/test_secrets.py` (module S) | `TestSshCredentials` (30 PORT, and 1 SEAM: `test_a_refused_login_is_not_repeated_in_the_error_on_any_path_that_parses_it`, which now also asserts that no entry of `errors()` holds a sentinel as `input`, for every case but `password-too-short`, whose `input` comes from upstream's `CredentialStr` and is in `notes-for-user.md`). NEW in `TestSshCredentials`: S `test_a_user_name_ssh_cannot_send_is_refused_when_the_login_is_stored` (`us😀r`, `user‎`: our sentence on `username`). `TestOpeningAnSshKeyWhenItIsStored` (13 PORT, and 2 SEAM: `test_a_rotation_to_a_key_that_does_not_open_is_refused` through `update_reporting`, `test_the_key_is_opened_in_a_child_that_holds_no_thread_and_no_loop_time` with the command `(sys.executable, "-I", <path>)`). NEW in it: S `test_a_rotation_to_a_key_that_does_not_open_takes_no_pricing_lock` (a caller without `budgets:manage`: `hold_subject` is not awaited). The PORT count holds the three host tests: `test_an_ssh_login_s_host_is_one_host_and_an_optional_port` asserts "An IPv6 address goes in brackets" for every bad host, and the login passes `_NOT_A_BOUND_HOST` to `ssh_host` (section 4.2). `test_an_ssh_login_s_host_is_stored_as_a_source_spells_it` has positive cases only, which `ssh_host` spells as before. `test_a_long_internationalized_bound_host_still_opens_after_it_is_stored` refuses a name of 254 encoded characters, which IDNA 2008 cannot encode: a shape refusal, so `_NOT_A_BOUND_HOST`. NEW `TestSshHost`: `test_a_host_is_spelled_once_by_ssh_host_and_the_login`, `test_a_name_whose_idna_spellings_differ_is_refused_with_the_ascii_advice` (`straße.example` through `ssh_host` and the SSH login as `straße.example:2222`: each refusal holds the xn-- sentence). `TestSshHost` checks `ssh_host` and the SSH login only. It does not import `SftpConfig`, which comes in commit 5. The `SftpConfig` case of `straße` lives in `tests/test_sftp_connector.py` (section 7.1), `test_anything_but_one_host_is_refused` (`ssh_host` refuses each shape of the table in section 4.2 with its default sentence, and with the sentence a caller passes) | mixed |
| `backend/tests/api/test_secret_routes.py` (module S) | kind set adds `"ssh_credentials"` (SEAM). `TestAKeyThatAsksForTooMuchWork`, `TestAPasteTooLongToDecode`, `TestAKeyRefusedByThePasteCheck` (PORT) | mixed |
| `backend/tests/test_secret_purposes.py` (module S) | PORT `test_an_ssh_login_is_stored_under_the_sftp_purpose` (`old:tests/test_secret_purposes.py:169-208`: purpose `sftp` validates, `create` stores kind `ssh_credentials`, purpose `sftp`, hint `sync`, and the password is not in `sealed_secret`). NEW `test_sftp_can_be_keyed_and_the_connector_reads_that_kind` (Dropbox's shape, `:108-115`). The PORT test needs only the `sftp` catalog entry (`_check_purpose` reads the catalog and compares the kind), which commit 2 writes, so it goes in commit 2. The NEW test reads `CONNECTOR_REGISTRY`, which commit 5 fills, so it goes in commit 4 | PORT + NEW |
| `backend/tests/api/test_no_secret_escapes.py` (module S) | `SshCredentialsSecret` in `_SECRET_MODELS`, `passphrase` in `_SECRET_WORDS` | PORT |
| `backend/tests/test_sync_source_credentials.py` | kind map adds `"sftp": "ssh_credentials"` (SEAM). S `test_a_password_private_key_or_passphrase_in_the_config_is_refused` over `sftp`, `s3` and `web` (SEAM: `web` is new, and `s3` and `web` pin the effect on connectors other than SFTP, section 4.8), S `test_each_connector_s_credential_can_be_stored_under_its_own_purpose` (PORT) | mixed |
| `backend/tests/test_import_cost.py` | `DEFERRED["asyncssh"]` | PORT |
| `backend/tests/test_license_inventory.py` | `test_a_license_field_that_is_an_spdx_expression_is_read_as_one`, `test_license_expression_still_wins_over_an_spdx_license_field`, `test_a_free_text_license_field_still_falls_through`, `test_a_license_field_with_a_deprecated_spdx_id_still_falls_through`, `test_the_deprecated_spdx_ids_come_from_packaging` | PORT |
| `backend/tests/test_connector_sync_state.py` (core commit) | Harness: `find_existing_document` answers the stored document at the asked `source_path` unless the test gives the stored document its own `source_path` (so every existing test keeps its meaning). `_stored(...)` gains `source_path: str \| None = None`. NEW class `TestARevisionSpeaksOnlyForItsOwnAddress`: `test_a_revision_on_a_document_matched_by_name_skips_nothing`, `test_a_document_matched_by_name_is_never_stamped_with_a_revision`, `test_a_document_at_the_files_own_address_still_skips_and_is_stamped` (cases: a path address, and a Dropbox id address `dropbox://id:...`, so Dropbox's skip and stamp are pinned) | NEW + harness SEAM |
| `backend/tests/test_rag_document_lookup.py` (core commit) | Expected values at `:94`, `:164`, `:223` add `source_path` (`/srv/sync/handbook.pdf`, `/srv/sync/handbook.pdf`, `handbook.md`). NEW `test_the_stored_documents_own_address_comes_with_its_id` | SEAM + NEW |
| `backend/tests/integration/test_sync_source_revisions.py` (core commit, real Postgres, the fake connector `_Revisioned`) | NEW `test_an_upload_matched_by_name_never_takes_a_listed_revision` (upload inserted with `insert_document`, a listed file with its bytes and a revision: the upload's chunks keep `source_revision` empty). NEW `test_a_revision_an_upload_holds_never_skips_a_listed_file` (upload stamped with `set_source_revision`, a listed file with that revision and other bytes: downloaded and indexed at its own address). Existing tests unchanged: the fake addresses each file by its own `source_path` | NEW |
| `frontend/src/components/rag/connector-icon.test.tsx` | "draws an SFTP server as a server" | PORT |
| `frontend/src/components/vault/provider-row.test.tsx` | `["sftp", "lucide-server"]` row | NEW |

### 7.3 Integration, in-process server: `backend/tests/integration/test_sftp_connector.py`

No database: `tests/integration/conftest.py` has no autouse fixture, so only tests that ask for `engine` or `db` need Postgres (`conftest.py:127-345`). The harness ports as listed in section 3.4. `_pin`'s fake takes `private_allowlist`. All `fetch_file` calls become `download_file`, which returns the path (`__init__.py:179-199`): `fetched.path` becomes the returned path. That call change is mechanical, and a PORT test of this section gets it too. A test that asserts more of the old `FetchedFile` than its path, its `revision`, is SEAM: under D4 the sync loop stores the listed revision (`rag_tasks.py:2242`), and the connector returns none. Such an assertion becomes one on the bytes, and on the listed revision where the test is about the listing (each row says which).

| Group | Tests | Mark |
|---|---|---|
| Read | R `test_an_unchanged_file_lists_and_reads_with_the_same_bytes` (was `..._with_the_same_revision`), `test_a_read_stops_at_the_size_the_handle_reported` | SEAM |
| Change | R `test_a_file_changed_after_the_listing_fails_before_a_byte_is_read_and_the_next_listing_reads_it`, R `test_a_file_changed_during_the_read_fails` (grown, rewritten in place), R `test_a_file_renamed_over_during_the_read_fails` (longer, same length), `test_a_file_whose_mtime_or_type_alone_moves_during_the_read_fails` | SEAM |
| Change | On the in-process server, each test of the row above asserts its own sentence: "changed while it was downloaded" for an F2 case, "was replaced while it was downloaded" for an L2 case. A file grown in place moves both F2 and L2, so only the sentence tells which check fired (section 7.6). On a real server, `test_a_file_renamed_over_during_the_read_fails` accepts either sentence, as the old test did (`old:tests/integration/test_sftp_connector.py:1340-1343`): SFTPGo and MINA answer FSTAT from the path, so a rename over it moves F2 first and gives "changed while it was downloaded" (`real-servers.md` table row "A file renamed over the path during the read", note 2). The "changed while" tests assert their sentence on every server: a file grown or rewritten in place moves F2 on all five (`real-servers.md` row "A file grown during the read"). NEW `test_a_file_whose_owner_or_mode_changes_during_the_read_fails` (hook `chmod` after the first READ, size and mtime kept: "changed while it was downloaded") | SEAM, NEW |
| Delete | R `test_a_file_deleted_after_the_listing_is_withdrawn` (the file, its folder, during the read), `test_a_file_that_answers_no_such_file_and_is_no_longer_listed_is_withdrawn`, `test_many_deletions_in_one_folder_cost_one_listing_of_it`, `test_a_file_deleted_after_its_folder_was_listed_for_another_is_withdrawn`, `test_the_listings_kept_for_deletions_stay_under_max_names` | SEAM |
| Delete | NEW `test_a_root_renamed_after_the_listing_withdraws_nothing` (list, rename the root, download a file in a subfolder and one at the root: `ExternalServiceError` E29, never `WithdrawnFile`). The "its folder" case above keeps a deleted subfolder a deletion while the root answers. NEW `test_a_folder_deleted_under_a_root_that_is_a_link_is_withdrawn` (disk server, the config's root is a link to a folder in the chroot: list, remove a subfolder, download a file in it: `WithdrawnFile`. A STAT of the root answers a folder. An LSTAT would answer the link, type 3, and the file would be E29) | NEW |
| Delete | `test_a_file_the_server_still_lists_but_cannot_stat_is_a_failure` | PORT |
| Delete | `test_a_folder_listing_that_cannot_answer_is_no_evidence_that_a_file_is_gone`: its `past-the-file-deadline` case keeps `FILE_SECONDS = 0.5` and `folder.delay = 1.0`, and also patches `MIN_BYTES_PER_SECOND = math.inf`, so the cap term of `_file_seconds` is 0 and the deadline is 0.5 s again. Without it the deadline is 1205 s, the slow folder lists whole, and the file is withdrawn, not failed. The other four cases do not change: `stalled` patches `REQUEST_SECONDS`, which `_call` reads at call time | SEAM |
| Identity | `test_an_open_file_that_is_not_the_listed_one_is_refused_before_a_byte_is_read` | SEAM |
| Identity | `test_an_open_file_is_compared_with_the_listing_only_where_both_answer` (every case keeps the listed size and mtime at L1, so step 4 passes) | PORT |
| Identity | `test_a_server_whose_fstat_and_lstat_disagree_still_reads_an_unchanged_file` and `test_a_file_whose_atime_alone_moves_during_the_read_reads_as_unchanged`: `assert fetched.revision == listed.revision == f"4:{MTIME}"` (`old:tests/integration/test_sftp_connector.py:1739,1759`) becomes `assert listed.revision == f"4:{MTIME}"`, with the bytes asserted as before. The first docstring's "the revision returned is the LSTAT's ... with the FSTAT's revision stored, it would be downloaded on every run" becomes "L1 is compared with the listing, F2 with F1 and L2 with L1, each a stat of its own kind. Compared across, the file would fail on every run". The second's "under the revision of its size and mtime" becomes "under its listed revision" | SEAM |
| Names, logs | the 6 tests of section 3.4 | PORT |
| Links, types, folders | R S `test_links_to_a_file_a_folder_out_of_the_root_and_a_loop_are_never_listed_or_opened`, `test_an_entry_of_unknown_type_makes_the_listing_incomplete`, R S `test_a_folder_without_read_permission_is_a_problem_and_the_listing_is_incomplete`, `test_a_source_without_subfolders_never_opens_one`, S `test_a_file_replaced_by_a_link_out_of_the_root_is_never_read_through_it`, `test_a_root_of_slash_lists_each_file_under_one_slash`, `test_a_folder_the_server_fails_to_list_fails_the_root_and_is_a_problem_below_it` | PORT |
| Root | R `test_a_missing_or_unreadable_root_is_refused` (MINA code 19 now `BadRequestError`), NEW `test_a_root_the_server_answers_not_a_directory_for_is_no_folder` (hostile server answers code 19) | SEAM, NEW |
| Listing mechanics | `test_an_answer_the_worker_cannot_decode_is_the_server_s_fault`, `test_a_listing_reads_four_folders_at_once_and_no_more`, `test_a_listing_names_its_files_in_path_order` (PORT), `test_a_sync_parses_its_config_once` (SEAM) | mixed |
| Stalls, reconnects | 13 of the 16 tests of section 3.4. Those that patch `REQUEST_SECONDS` (`old:tests/integration/test_sftp_connector.py:2366,2419,2519,2577,3085,3119`) reach `_call`, which reads it at call time, and `:2377` still reads "within 1 seconds." | PORT |
| Stalls, reconnects | `test_a_close_the_server_refuses_keeps_the_file_and_is_logged` and `test_a_close_that_stalls_drops_the_connection_and_the_next_file_reconnects`: drop `assert fetched.revision == listed.revision` and `assert first.revision == listed[...].revision` (`:3250`, `:3281`). The other assertions stay: the bytes, one CLOSE and the warning for the first, the bytes of both files and two connections for the second | SEAM |
| Stalls, reconnects | `test_a_download_past_its_deadline_fails_and_the_next_file_reads`, parametrized `floor` and `cap`. `floor`: `FILE_SECONDS = 1.0` and `MIN_BYTES_PER_SECOND = math.inf`, so the floor sets a 1 s deadline. `cap`: `FILE_SECONDS = 0.5`, `settings.MAX_UPLOAD_SIZE_MB = 1` and `MIN_BYTES_PER_SECOND = MIB`, so the cap term sets it (`math.ceil(1.0)` = 1 s). Both cases: `ExternalServiceError` with the message "trickle.pdf did not download within 1 seconds.", fewer than 20 reads, one CLOSE each, and the next file reads. The old test patched `FILE_SECONDS = 0.5` alone (`:3206`), which now gives a 1205 s deadline, and the 4 s trickle would read whole | SEAM |
| Reconnect stops | NEW `test_a_server_gone_after_the_listing_stops_the_sync` (stop the server after `list_files`, `_fetch` raises `SourceChangedDuringSync`), S NEW `test_a_login_refused_after_the_listing_stops_the_sync_as_the_credential_refused` (change the server's password and drop the connection) | NEW |
| Revision edge cases | `test_a_file_without_a_size_or_an_mtime_lists_and_reads_without_a_revision`, `test_an_mtime_no_date_can_hold_lists_without_a_date_and_keeps_its_revision` | SEAM |
| Caps, replies | 5 of the 6 cap and reply tests of section 3.4. The grows-past-the-cap test keeps its `FILE_SECONDS = 5.0`: at its 1 MB cap the deadline is 13 s, under its `fail_after(30)`, and the cap stops a correct read first | PORT |
| Caps, replies | `test_a_file_exactly_at_the_cap_lists_with_a_revision_and_reads_whole`: drop `assert fetched.revision == listed.revision` (`:2727`). `listed.revision == f"{MIB}:{MTIME}"` and the bytes stay asserted | SEAM |
| Bounds | `test_a_listing_stops_at_each_bound_and_says_so` (9 cases), `test_a_listing_queues_no_more_folders_than_it_may_open`, `test_an_ascii_tree_of_long_paths_is_charged_what_python_holds` | PORT |
| Login, host key | R S `test_a_host_key_mismatch_is_refused`, R S `test_a_server_without_the_pinned_key_type_is_refused`, S `test_a_server_that_offers_only_compression_is_refused`, S `test_a_password_is_never_sent_through_keyboard_interactive` | PORT |
| Login, host key | S `test_a_refused_login_is_sent_once_and_refuses_the_credential` (was `..._is_not_tried_again_in_the_same_sync`), R S `test_a_wrong_password_and_a_wrong_key_refuse_the_credential`, S `test_a_server_that_lets_anyone_in_is_refused_without_blaming_the_credential` | SEAM |
| Test connection | `test_check_signs_in_and_reads_the_root_once` (one OPENDIR, one READDIR and one CLOSE counted), `test_check_passes_on_an_empty_root_that_lists_no_dot_entries` (a `_DiskSFTP` subclass that leaves out `.` and `..`: `ok=True`), S `test_check_reports_a_wrong_password_a_wrong_host_key_and_a_missing_root_as_findings`, `test_check_gives_up_on_a_stalled_server_inside_its_bounds` (hostile stall, `CHECK_SECONDS`, `CHECK_CONNECT_SECONDS` and `CHECK_REQUEST_SECONDS` patched small on the module, elapsed time asserted) | NEW |
| Isolation | S `test_the_worker_s_ssh_folder_and_agent_are_never_used` (its key cases run with a live fake agent at `SSH_AUTH_SOCK`: K2) | PORT |
| Tree | R `test_a_source_syncs_a_tree_into_the_listing_with_its_addresses` | SEAM |
| Not regular | S `test_a_listed_file_that_is_no_longer_regular_when_fetched_fails` | PORT |

### 7.4 Whole-sync integration: `backend/tests/integration/test_sftp_source_sync.py` (NEW)

Model: `test_dropbox_source_sync.py` and `test_sharepoint_source_sync.py`. Real `rag_tasks._run_source_sync`, real Postgres and pgvector, `_store` from `tests/integration/test_web_source_sync.py:124-133` (bag-of-words embedder), the in-process disk server from section 7.3 (`_serving`, `_DiskSFTP`, `_Record`, `_ssh_login`, `_pin`, and the autouse `worker_home`, imported by name so they apply). Patches: `rag_tasks.VectorStore`, `rag_tasks._connector_credential` (returns the SSH login), `sftp.resolve_pinned_url` (pins `sftp.test` to `127.0.0.1`). A deterministic unreadable folder: a `_DiskSFTP` subclass that answers `SFTPPermissionDenied` for one path (`chmod 000` does not stop root).

Postgres. This file, `tests/integration/test_sync_source_revisions.py` and the Dropbox, SharePoint and web whole-sync files need a database. Without one, the integration conftest skips them and the run stays green (`conftest.py:140-157`, the skip is refused only when `CI` is set). `make docker-test-db` starts a container, and the session rules say to ask the user before any container starts. So the run asks the user before the gates of the core commit. Until the user agrees, these files skip, and every report lists them as "skipped, not run". With the user's yes: `make docker-test-db`, then the files with `POSTGRES_HOST=localhost POSTGRES_PORT=5433 POSTGRES_USER=postgres POSTGRES_PASSWORD=postgres` (`.claude/rules/testing.md:153-155`) and `-rA`, and the output is read for skips.

A file must be downloaded for a hook on its read to fire, or for `_fetch` to see it at all. The sync loop skips a listed file whose revision equals the stored one before any download (`rag_tasks.py:2129-2137`), and `withdrawn` is filled only from a download (`rag_tasks.py:2269-2272`). So a test that needs a download in run N changes that file's size or mtime before run N.

| Test | Required by | Checks |
|---|---|---|
| `test_a_folder_is_searchable_and_a_second_sync_downloads_nothing` | e2e checks 1, 2, 7 | Run 1 `done`, every file tracked at `sftp://sync@sftp.test:<port>/...`, a phrase found by search. Run 2: no `open` in `_Record`, `skipped` = all |
| `test_a_touched_file_is_downloaded_once_and_then_skipped` | e2e check 3 | One `open`, hash equal, `source_revision` updated in the chunks, run 3 no `open` |
| `test_an_edit_that_keeps_the_size_and_the_second_is_read_only_by_a_full_run` | D3 | Same-length edit with `os.utime` back: skipped. Set the mode to `full`: `updated`, new text searchable |
| S `test_a_refused_login_flags_the_source_removes_nothing_and_the_next_good_run_clears_it` | requirements | `credential_refused_at` set, every document kept, password absent from `error_message` and `last_error`. Good run: `done`, flag cleared |
| `test_a_wrong_host_key_fails_the_sync_and_flags_nothing` | e2e check 8 | `error`, host key sentence, nothing removed, flag not set |
| `test_a_file_deleted_before_its_download_is_withdrawn_and_its_document_removed` | requirements | Run 1 ingests `a.md`, `b.md`. Before run 2, edit `a.md` and give `b.md` a new size, so run 2 must download both. A hook on `a.md`'s first read deletes `b.md` (path order: `a.md` first). Run 2: `b.md` meets "no such file" and its folder no longer names it: `WithdrawnFile`. Run 2 `done`, `updated` = 1, `removed` = 1, `total` excludes `b.md`, `b.md`'s document and tracked row gone |
| `test_a_folder_that_cannot_be_listed_removes_nothing_and_says_which` | requirements | Delete one file, refuse one subfolder: `error`, note names the folder and "could not be listed completely", every document kept |
| `test_a_listed_file_is_never_skipped_on_the_revision_of_an_upload_with_its_name` | D5 | Upload `report.md` (via `PgVectorStore.insert_document` in the base's scope, as `test_deletion_reconciliation.py:1987`). `/a/report.md` (upload's bytes) and `/b/report.md` (other bytes, same length and mtime). Run 1: `/b` opened and its text searchable at its address. Run 2: both files at their own addresses. No assertion on the upload's revision after run 1: `/b` replaces the upload in run 1 (`ingestion.py:186-204`, `rag_tasks.py:2218-2220`), so such an assertion could not fail. This case fails only when both conditions are undone (section 7.6) |
| `test_an_upload_keeps_no_revision_when_a_listed_file_with_its_bytes_is_synced` | D5, the stamp rule | Upload `report.md`. Only `/a/report.md`, with the upload's bytes, is listed. After the run: `/a` opened, hash equal, the upload's chunks still carry an empty `source_revision` |
| `test_a_listed_file_is_downloaded_although_an_upload_with_its_name_holds_its_revision` | D5, the skip rule | Upload `report.md`, then `PgVectorStore.set_source_revision` gives it `/a/report.md`'s `size:mtime` (the state an older version can leave, `revision.md` H4). `/a/report.md` is listed with other bytes and that `size:mtime`. After the run: `/a` opened, and its text searchable at its own address |
| `test_a_file_changed_during_its_read_fails_keeps_its_document_and_is_read_by_the_next_run` | requirements | Run 1 ingests the file. Before run 2, edit it (a new size), so run 2 downloads it. A hook grows it after its first read in run 2: `error`, failed 1, note sentence, the run 1 document kept. Run 3 without the hook: `updated` |

### 7.5 Real servers and end to end (plans only, need user approval for containers)

Real servers, recipes in `real-servers.md` "Common setup" and sections 1-5:

| Server | Logins | Note |
|---|---|---|
| atmoz/sftp (OpenSSH, chroot) | key, password | Wait 25 s between runs (`PerSourcePenalties`) |
| linuxserver/openssh-server | key, password | Same wait |
| SFTPGo 2.7.6 | key, password | FSTAT reads the path |
| ProFTPD 1.3.8c plain | key, password | LSTAT follows links |
| ProFTPD 1.3.8c with `DirFakeMode` | key, password | New variant: add `DirFakeMode 0640` alone to the `VirtualHost` of the section 4 recipe, as the requirements name it. No recipe exists yet. `DirFakeUser` and `DirFakeGroup` stay out: owner and group are compared with the listing (D4), so a server that put a fake owner in READDIR attributes would fail every file with E25. A28.1 says they change only the long name, and no run has checked it |
| Apache MINA SSHD 2.20.1, and 5b with `eddsa` | key (ECDSA, then ed25519), password | Code 19 for a root that names a file |

Command (from `real-servers.md` "How the tests were run"): `SFTP_TEST_* uv run pytest tests/integration/test_sftp_connector.py -q --no-cov -k real -p no:randomly -rA`. Pass bar: every `[real]` id passes on every server and login (20 cases on the old branch, section 7.3 marks them R). A real server may give either sentence for a file renamed over the path, and the test accepts both there (section 7.3). The run also confirms that READDIR and LSTAT agree for an unchanged file (step 4 of `_fetch`).

End to end, on a stack in its own compose project (`e2e-run.md` "Setup"): loopback ports, subnet `10.231.7.0/24`, SFTP server at `.10`, an embedding endpoint the user chooses (session rule). Image built from the branch with the default extras.

| Check | Expected |
|---|---|
| 0. `import asyncssh` in the app and worker containers | Loads, without the `mirage` extra |
| 1-8 of `e2e-run.md` | As before, through `_run_source_sync` on 1.125.0 |
| 9. Test connection in the wizard (or `POST /api/v1/knowledge-bases/{kb_id}/sync-sources/check`) | `ok` with good values. One finding each for a wrong password, a wrong host key, a missing root |
| 10. Wrong password in the vault, sync, fix it, sync | Flagged, then cleared |
| 11. After a good sync: edit a large first file and give the last file a new size, so the next run downloads both (section 7.4). Start the run, and delete the last file while the first downloads | Run `done`, `removed` = 1. The deleted file is withdrawn, and its document and tracked row are removed in the same run |
| 12. After a good sync: edit a large first file and give every later file a new size, so the next run downloads each of them (section 7.4: an unchanged file is skipped before any download, `rag_tasks.py:2129-2137`). Start the run, and rename the root while the first file downloads | The first file and each later file fail with E29, every document is kept, run `error`. The next run meets E14 and removes nothing |
| 13. Allowlist empty on API and worker, then `["10.231.7.10"]` | Refused on save and at sync, then accepted |
| 14. Server log | No `open` for skipped files, no key material in any log or row (`e2e-run.md` extra checks) |

### 7.6 Mutation checks

Undo each rule, run the named test, confirm it fails. Run the mutants in a copy of `backend/`, and never while the real-server runs read the same tree: the old run had to redo results for that reason (`real-servers.md` "Why the final runs used a copy of backend/").

| Rule | Test that must fail |
|---|---|
| Skip only at the same address (`rag_tasks.py:2129-2134`) | `test_a_revision_on_a_document_matched_by_name_skips_nothing`, `test_a_revision_an_upload_holds_never_skips_a_listed_file`, `test_a_listed_file_is_downloaded_although_an_upload_with_its_name_holds_its_revision`. Not `test_a_listed_file_is_never_skipped_on_the_revision_of_an_upload_with_its_name`: it fails only when both conditions are undone |
| Stamp only at the same address (`rag_tasks.py:2157-2161`) | `test_a_document_matched_by_name_is_never_stamped_with_a_revision`, `test_an_upload_matched_by_name_never_takes_a_listed_revision`, `test_an_upload_keeps_no_revision_when_a_listed_file_with_its_bytes_is_synced` |
| Both conditions at once | `test_a_listed_file_is_never_skipped_on_the_revision_of_an_upload_with_its_name` |
| `_stored` reads `source_path` | `test_the_stored_documents_own_address_comes_with_its_id` |
| L1 against the listing | `test_a_file_changed_after_the_listing_fails_before_a_byte_is_read_and_the_next_listing_reads_it` |
| F2 against F1 (size, mtime, type) | `test_a_file_changed_during_the_read_fails[in-process-rewritten-in-place]` and `test_a_file_whose_mtime_or_type_alone_moves_during_the_read_fails[fstat-mtime-...]`, by the sentence "changed while it was downloaded": a file grown in place also moves L2, so the case fails only on the sentence (old rows D32, D33 in `review/mutation-checks.md`) |
| F2 identity against F1 | `test_a_file_whose_owner_or_mode_changes_during_the_read_fails` |
| F1's mode compared with L1, not the listing (D4) | `test_an_open_file_is_compared_with_the_listing_only_where_both_answer[listing-fakes-the-mode]` (mutant: the listing's mode) |
| F1's owner and group compared with the listing, not L1 (D4) | `test_an_open_file_that_is_not_the_listed_one_is_refused_before_a_byte_is_read[link-before-the-lstat]` (mutant: L1's owner and group) |
| L2 against L1 | `test_a_file_renamed_over_during_the_read_fails[in-process-longer]` and `test_a_file_whose_mtime_or_type_alone_moves_during_the_read_fails[lstat-type-...]`, by the sentence "was replaced while it was downloaded" |
| `_gone` true -> `WithdrawnFile` | `test_a_file_deleted_after_the_listing_is_withdrawn`, `test_a_file_deleted_before_its_download_is_withdrawn_and_its_document_removed` |
| `_gone` false -> `ExternalServiceError` | `test_a_file_the_server_still_lists_but_cannot_stat_is_a_failure` |
| A gone folder confirms a deletion only while the root answers (`_names_in`) | `test_a_root_renamed_after_the_listing_withdraws_nothing`. The opposite mutant (a gone folder never confirms): `test_a_file_deleted_after_the_listing_is_withdrawn[in-process-its-folder]` |
| The root check follows a link (`sftp.stat`, not `sftp.lstat`) | `test_a_folder_deleted_under_a_root_that_is_a_link_is_withdrawn` |
| `PermissionDenied` -> `SourceCredentialRefused` | `test_a_refused_login_is_the_credential_refused`, `test_a_refused_login_flags_the_source_removes_nothing_and_the_next_good_run_clears_it` |
| Trivial auth -> `BadRequestError` | `test_a_server_that_lets_anyone_in_is_not_the_credential_refused` |
| Key that does not open -> `SourceCredentialRefused` | `test_a_private_key_that_does_not_open_is_the_credential_refused` |
| A login that fails its re-parse -> its own sentence | `test_a_stored_login_that_no_longer_passes_its_checks_is_the_credential_refused_in_its_own_words` |
| No user name -> `ConfigurationError`, not the credential | `test_a_worker_with_no_user_name_is_told_to_set_logname_and_the_credential_is_not_flagged` (mutants: no `getpass` check, and `SourceCredentialRefused` in place of `ConfigurationError`) |
| Any other `Exception` from `asyncssh.connect` -> E13 | `test_a_handshake_that_breaks_with_another_error_is_the_servers_fault` |
| Reconnect failure -> `SourceChangedDuringSync` | `test_a_failed_reconnect_stops_the_sync`, `test_a_server_gone_after_the_listing_stops_the_sync` |
| A login refused on a reconnect stays `SourceCredentialRefused` (not wrapped) | `test_a_login_refused_on_a_reconnect_is_the_credential_refused`, `test_a_login_refused_after_the_listing_stops_the_sync_as_the_credential_refused` |
| First connect raised as it is | `test_a_failed_first_connect_is_raised_as_it_is` |
| Host binding in `_login` (`if not credential.allows(...)` made `if False:`) | `test_a_secret_bound_to_another_host_or_port_is_refused_before_anything_is_dialled` |
| `allows` rules (port 22 by default, any other port written in the bound host) | `test_an_ssh_login_allows_only_its_host_and_port_with_22_by_default` (its `2222` and `443` cases) |
| Test connection bounds | `test_a_connection_test_uses_its_own_shorter_bounds`, `test_check_gives_up_on_a_stalled_server_inside_its_bounds` |
| The check deadline over the dial loop | `test_a_connection_test_with_three_silent_addresses_ends_by_its_deadline_with_our_sentence` |
| The check deadline over the name lookup | `test_a_connection_test_whose_name_resolves_slowly_ends_by_its_deadline` |
| E5 names the bound in use | `test_a_connection_test_uses_its_own_shorter_bounds` (it reads "8 seconds") |
| Test connection reads the root, and closes the folder in `finally` | `test_check_signs_in_and_reads_the_root_once` (one CLOSE counted) |
| `anext(entries, None)` in `_probe` | `test_check_passes_on_an_empty_root_that_lists_no_dot_entries` |
| `check()` calls `_parse` outside the `try` | Equivalent mutant: `_parse` raises a pydantic `ValidationError`, which `except AppException` does not catch inside the `try` either |
| File deadline from the cap | `test_a_file_deadline_grows_with_the_upload_cap_and_never_falls_below_its_floor`. In `_fetch`: `test_a_download_past_its_deadline_fails_and_the_next_file_reads[cap]` (mutant: `FILE_SECONDS` alone, the sentence says 0.5) and `[floor]` (mutant: the cap term alone, the sentence says 0) |
| E31 names the file's own deadline, not `FILE_SECONDS` | `test_a_download_past_its_deadline_fails_and_the_next_file_reads[cap]` (the sentence says 1, `FILE_SECONDS` is 0.5) |
| The bounds are read at call time, not frozen at import | `test_a_request_the_stall_aborted_reports_the_stall` ("within 0.2 seconds"), `test_a_stall_beside_other_folders_fails_the_listing_with_the_stall` ("within 1 seconds"), `test_a_connection_test_with_three_silent_addresses_ends_by_its_deadline_with_our_sentence` (patched `CHECK_*`) |
| `aclose` waits the request bound of its mode | `test_a_connection_that_does_not_close_in_time_is_aborted[sync]` and `[check]` |
| `private_allowlist=deployment_allowlist()` in `validate_config` | `test_a_private_host_is_refused_unlisted_and_accepted_listed_by_validate_config` |
| Same in `_connect` | `test_a_private_host_is_dialled_only_when_listed` |
| `deployment_allowlist`, not `mcp_allowlist` | `test_a_host_on_the_mcp_allowlist_is_not_an_sftp_host` |
| `extra="forbid"` | `test_a_config_with_a_field_it_does_not_know_is_refused` |
| Extension bounds | `test_a_list_of_file_types_is_bounded_and_the_field_named` |
| IDNA mismatch refused in `ssh_host`, with its own sentence in every caller | `test_a_name_whose_idna_spellings_differ_is_refused_with_the_ascii_advice` (`ssh_host` and the login, commit 2) and `test_an_internationalized_host_is_stored_idna_encoded_and_an_ipv6_host_without_brackets` (`SftpConfig`, commit 4) (mutants: no IDNA check, and the login mapping it to `_NOT_A_BOUND_HOST`) |
| The login's shape refusals name the port and the brackets (`_NOT_A_BOUND_HOST` passed to `ssh_host`) | `test_an_ssh_login_s_host_is_one_host_and_an_optional_port` (its `path`, `user`, `ipv6-zone`, `wildcard`, `two-trailing-dots`, `port-without-a-host` and `label-starting-with-a-hyphen` cases) |
| Other `ssh_host` rules (underscore kept, IPv6 compressed, scheme or path refused) | `test_a_host_is_spelled_once_by_ssh_host_and_the_login`, `test_anything_but_one_host_is_refused` |
| `saslprep` of the user name at save | `test_a_user_name_ssh_cannot_send_is_refused_when_the_login_is_stored` |
| `SFTPNotADirectory` -> no folder | `test_a_root_the_server_answers_not_a_directory_for_is_no_folder` |
| `hide_input_in_errors` on `SecretCreate`, `SecretUpdate` | `test_a_refused_login_is_not_repeated_in_the_error_on_any_path_that_parses_it`, its `secret-create`, `secret-create-json` and `secret-update` cases with `password-too-short` (the one refusal whose `input` still holds the value) |
| `hide_input_in_errors` on `_STORABLE_ADAPTER` | the same test, its `vault-adapter` and `vault-adapter-json` cases with `password-too-short` |
| Our refusals carry `input=None` (the one-method rule raised as a bare `ValueError` again) | the same test's `errors()` check, its `key-and-password` cases |
| Key check in `update_reporting` | `test_a_rotation_to_a_key_that_does_not_open_is_refused` |
| Key check before the budgets block | `test_a_rotation_to_a_key_that_does_not_open_takes_no_pricing_lock` |
| Key check after the edit permission | `test_a_caller_who_may_not_edit_the_secret_starts_no_child` |
| The key child imports nothing of the application | `test_the_child_file_imports_nothing_of_the_application` (mutant: a module-level `from app.core import secret_kinds`) |
| Credential field names, every connector | `test_a_password_private_key_or_passphrase_in_the_config_is_refused` (the `web` and `s3` cases fail when the names leave the shared set) |
| `sftp` purpose | `test_an_ssh_login_is_stored_under_the_sftp_purpose`, `test_sftp_can_be_keyed_and_the_connector_reads_that_kind` |
| asyncssh deferred | `test_importing_the_app_loads_none_of_the_deferred_sdks` (move `import asyncssh` to module level) |
| SPDX `License` field | `test_a_license_field_that_is_an_spdx_expression_is_read_as_one`, `test_a_license_field_with_a_deprecated_spdx_id_still_falls_through` |
| Server glyph | "draws an SFTP server as a server" |
| Vault mark | `provider-row.test.tsx` "draws what a service does" |
| Kept hardening K1-K14 and the old rules | The old design §Mutation checks table and A7, re-mapped to the tests of sections 7.1 and 7.3. Drop its `SYNC_ALLOWED_HOSTS`, report and `ChangedSinceListing` rows, and its X13 and X14 rows (they targeted `_bound_host_allows`, which is dropped: the host-binding rows above replace them). Expected equivalent mutants as in `review/mutation-checks.md` "Survivors" (D01a `config=None` in the options, D19a, A12e). D36a disappears: `_fetch` returns nothing |

### 7.7 Reviews

The requirements ask for independent reviewers with no time limit. Phase 5 (tests) and Phase 7 (implementation) each run the dev-agent review loop, with `vstorm-code-review` for the implementation diff and its Correctness and Verification angles for the tests. A reviewer gets the code under review, `requirements.md`, `user-decisions.md`, and this design as the contract to check the code against. A reviewer gets none of the author's verdicts: no earlier review answers, no resolution notes, and no claim that a check passed. A finding is fixed, or refused with evidence, and the next round checks it again.

## 8. Commit layout

Conventional Commits, at most 72 characters, no AI attribution. Each commit body ends with `Refs #29`.

How the dev-agent phases give these commits. This departs from the dev-agent skill, and the departure is recorded here. The skill makes one tests commit in Phase 5 and one implementation commit in Phase 7 (`.claude/skills/dev-agent/SKILL.md`, Phases 5 and 7), and the requirements ask for the dependency, the secret kind and the core rule as commits of their own. So:

1. Phase 5 makes one tests commit, as the skill says: every test file of section 7. Its SHA goes to `state.json` as `test_commit_sha`.
2. Phase 7 makes the implementation commits, as the skill says.
3. At the end of Phase 7, before any push, the local commits are cut again: `git reset --soft <base>`, then `git restore --staged .`, then for each row of the table below `git add` of its files and `git commit`. `<base>` is the tip of `dev_branch` after the Phase 3 fast-forward: the marker commit and the merged design. It is recorded in `state.json` before Phase 4. A reset to the marker commit alone would drop the merged design commit, which is on the remote branch, and the next push would then need a force push.
4. `git add -p` is not available, so a file with hunks for two commits is staged by hunk: `git diff -- <file>` into a patch in the scratch folder, cut to the hunks of that commit, then `git apply --cached <patch>`. Two files need it: `backend/pyproject.toml` (commits 1, 2 and 5) and `backend/app/services/rag/connectors/__init__.py` (commits 3 and 5).
5. Each new commit is then checked out in turn (detached `HEAD`), its gates run, and `dev_branch` is checked out again. The venv and `node_modules` stay in place. The tree of the last commit must equal the tree before the re-cut (`git diff <tip before the re-cut> HEAD` is empty).

Each commit passes its own gates, except commit 4, which is red alone and is squashed on merge.

| # | Message | Files |
|---|---|---|
| 1 | `build(deps): add asyncssh and read an SPDX License field` | `backend/pyproject.toml` (the dependency hunk), `backend/uv.lock`, `scripts/license_inventory.py`, `licenses/policy.toml`, `THIRD_PARTY_NOTICES.md`, `backend/tests/test_license_inventory.py`, `backend/tests/test_import_cost.py` |
| 2 | `feat(secrets): add the ssh_credentials secret kind` | `backend/app/core/ssh_key_check.py` (the core key module, section 4.3), `backend/app/core/secret_kinds.py`, `backend/app/services/organization_secret.py`, `backend/app/schemas/secret.py`, `backend/pyproject.toml` (the `app/core/ssh_key_check.py` line of both lists), `backend/tests/test_ssh_key_check.py`, `backend/tests/test_secrets.py`, `backend/tests/test_secret_purposes.py` (the PORT `sftp` purpose test), `backend/tests/api/test_secret_routes.py`, `backend/tests/api/test_no_secret_escapes.py`, `backend/app/core/catalog/services.json` (the `sftp` entry, section 4.10: the ported tests of `tests/test_secrets.py` store a login with purpose `sftp`) |
| 3 | `feat(rag): compare a revision only at the document's own address` | `backend/app/services/rag/ingestion.py`, `backend/app/worker/tasks/rag_tasks.py`, `backend/app/services/rag/connectors/__init__.py` (the `RemoteFile.revision` comment hunk), `backend/tests/test_connector_sync_state.py`, `backend/tests/test_rag_document_lookup.py`, `backend/tests/integration/test_sync_source_revisions.py`. Body: before SFTP only Dropbox reports a revision, and its id address matches no upload, so no release could show the defect. The rule is for the connector that follows, which is why the type is `feat` and not `fix` |
| 4 | `test(rag): cover the sftp sync connector` | `backend/tests/test_sftp_connector.py`, `backend/tests/integration/test_sftp_connector.py`, `backend/tests/integration/test_sftp_source_sync.py`, `backend/tests/test_sync_source_credentials.py`, `backend/tests/test_secret_purposes.py` (the NEW registry test only: it reads `CONNECTOR_REGISTRY`, which commit 5 fills) |
| 5 | `feat(rag): sync a knowledge base from an sftp server` | `backend/app/services/rag/connectors/sftp.py`, `backend/app/services/rag/connectors/__init__.py` (the registry hunk), `backend/app/services/sync_source.py`, `backend/app/core/config.py` (comment), `backend/pyproject.toml` (the `sftp.py` line of both lists), `frontend/src/types/secrets.ts`, `frontend/src/components/vault/provider-icon.tsx`, `frontend/src/components/vault/provider-row.test.tsx`, `frontend/src/components/rag/connector-icon.tsx`, `frontend/src/components/rag/connector-icon.test.tsx`. Body: the credential names `password`, `private_key` and `passphrase` are now refused in every connector's config, and why that is not a breaking change (section 4.8) |
| 6 | `docs(rag): document the sftp sync connector` | Section 4.13 pages and their `.pl.md`, `.de.md`, `.es.md`, `README.md`, `README.de.md`, `README.es.md`, `README.pl.md`, `README.tr.md`, `CHANGELOG.md`, and `docs/howto/add-sync-connector.md` with its `.pl.md`, `.de.md` and `.es.md` (user decision Q3). Each translation is recorded with the `--update` list of section 4.13 |

Local gates per commit. Make targets run from the root, backend commands from `backend/`, frontend commands from `frontend/`. In one pytest command the `tests/integration/` files go together at the end: an integration file, then a plain file, then another integration file loses `tests/integration/conftest.py` (`.claude/skills/backend-tests/SKILL.md:67-71`). Every commit also runs the meta tests `tests/test_security_marker.py tests/test_coverage_gate.py tests/test_ci_parity.py tests/test_import_cost.py tests/test_license_inventory.py`.

| # | Lint | Tests | Other |
|---|---|---|---|
| 1 | `make lint-backend` | `tests/test_license_inventory.py tests/test_import_cost.py` | `make licenses-check`: the regenerated notices match the script |
| 2 | `make lint-backend` | `tests/test_ssh_key_check.py tests/test_secrets.py tests/test_secret_purposes.py tests/api/test_secret_routes.py tests/api/test_no_secret_escapes.py` | The coverage check below, for `app/core/ssh_key_check.py`, `secret_kinds.py` and `organization_secret.py` |
| 3 | `make lint-backend` | `tests/test_connector_sync_state.py tests/test_rag_document_lookup.py tests/test_connector_sync_modes.py tests/test_dropbox_connector.py`, then `tests/integration/test_sync_source_revisions.py tests/integration/test_dropbox_source_sync.py tests/integration/test_sharepoint_source_sync.py tests/integration/test_web_source_sync.py` | The integration files need Postgres (section 7.4). Requirement D5: Dropbox behaviour does not change |
| 4 | `make lint-backend`. ty does not check `tests/` (`pyproject.toml:610-614`), so a test that imports the module of commit 5 passes lint | Two groups, both the expected red state. `--collect-only` on the three files that import the `sftp` module (`tests/test_sftp_connector.py`, then `tests/integration/test_sftp_connector.py tests/integration/test_sftp_source_sync.py`): each fails only on the missing module. `tests/test_sync_source_credentials.py` and `tests/test_secret_purposes.py` name `"sftp"` as a string and import no `sftp` module (`old:backend/tests/test_sync_source_credentials.py:138,289,415,428`, `old:backend/tests/test_secret_purposes.py:16-27,169-205`), so they collect: run them, and record which cases fail and why. Expected: the cases that name `sftp` and need the registry (no registry entry until commit 5: `test_sftp_can_be_keyed_and_the_connector_reads_that_kind` and the `sftp` cases of `tests/test_sync_source_credentials.py`; the catalog entry exists since commit 2, so the PORT purpose test passes), and the `s3` and `web` cases of `test_a_password_private_key_or_passphrase_in_the_config_is_refused` (the three names join the shared set in commit 5). Any other failure is a defect of the tests commit | none |
| 5 | `make lint` (frontend files) | The commit 4 files, then `tests/test_untrusted_remote_names.py tests/test_sync_source_check.py`, which iterate the registry, with the integration files last. `cd frontend && bunx vitest run src/components/rag/connector-icon.test.tsx src/components/vault/provider-row.test.tsx` | The coverage check below, for `sftp.py` |
| 6 | `make lint` (it runs `check_docs_i18n.py`, `Makefile:396`) | none | `make docs-build` (`--strict`, a dead link fails) |

Coverage check, after commit 5 and again on the final tree. After commit 2 the same check runs with only the files that exist there, and `--include=app/core/ssh_key_check.py`. CI runs the 100 % gate first, and no push happens before the user says so, so a gap would show late:

```bash
cd backend && uv run pytest tests/test_ssh_key_check.py tests/test_secrets.py \
  tests/test_secret_purposes.py tests/api/test_secret_routes.py tests/test_sftp_connector.py \
  tests/integration/test_sftp_connector.py --cov=app --cov-report= --cov-fail-under=0 -q
uv run coverage report -m --include=app/services/rag/connectors/sftp.py,app/core/ssh_key_check.py
uv run coverage report -m --include=app/core/secret_kinds.py,app/services/organization_secret.py --fail-under=0
```

The two new modules must reach 100 %, lines and branches (`fail_under = 100`, `branch = true` in `pyproject.toml`). For the two changed modules that are already gated, no line or branch that this change adds may be in the missing list (compare with `git diff -U0 <base> -- <file>`): other files of the suite cover their old lines.

Gates that do not run on the laptop. The final report names each one.

| Gate | Why not here |
|---|---|
| `make test` (the full backend suite and the 100 % platform gate), any whole-directory pytest | CI only (requirements, `AGENTS.md` "Verification"). The coverage check above stands in for the new modules |
| `make test-integration` as a whole, `make test-migrations`, `make db-check` | CI only. No model and no migration change here |
| `make test-frontend`, `make test-frontend-cov` (frontend coverage), `make build-frontend` | CI only. The touched vitest files run |
| `make test-e2e` | CI only. It needs a backend and its seed |
| `make check`, `make audit`, `make audit-frontend`, `make eval-parsing-check` | CI only (requirements) |
| CI and CodeQL on GitHub | Do not run: GitHub blocks Actions on the fork for this branch, and no push happens before the user says so |
| The Postgres integration files of commits 3, 4 and 5 | Skipped until the user agrees to a test-database container (section 7.4) |
| Real servers and the end-to-end stack | Only with the user's approval of containers (section 7.5) |

## 9. Open questions and risks

Questions for the user (all three closed):

| # | Question | Evidence | Recommendation |
|---|---|---|---|
| Q1 | Closed (user, 2026-12-16): an SSH login holds exactly one sign-in method, a password or a private key with an optional passphrase, never both. Applied in D2, section 4.2 and the ported tests. The refusal carries no secret (section 4.2) | `user-decisions.md` | Done |
| Q2 | Closed (user, 2026-12-16): SFTP is named as an allowlist reader only in the `config.py` comment and in the pages of the requirements' docs list. `deployment_profile.py:270-272`, `docs/security.md` and `docs/deploy.md:509-510` do not change | `user-decisions.md` | Done |
| Q3 | Closed (user, 2026-12-16): yes. Commit 6 adds "stored at the file's own address" to the `RemoteFile.revision` bullet of `docs/howto/add-sync-connector.md:117-120` and of its Polish, German and Spanish pages, each recorded with `scripts/check_docs_i18n.py --update`. Applied in sections 3.3, 4.13 and 8. Resolves C-09 and T-18 | `user-decisions.md` | Done |

Risks:

| Risk | Evidence | Handling |
|---|---|---|
| Silent staleness from `size:mtime` | `sftp-core.md §3.3`, `real-servers.md` note 1 | Documented. Remedy is one `full` run. No per-run mode exists (`api/routes/v1/rag.py:820-838`) |
| A file that is edited during every run fails on every run, and the run shows `error` | D4, section 5 | Documented. Leave such files out with the type list or another folder |
| L1 against the listing on a server whose READDIR and LSTAT disagree would fail every file on every run | `real-servers.md` table row 1 shows agreement on five servers | Visible, never silent. The real-server runs re-check it |
| The allowlist is shared and opens every port on a listed host to every organization | `config.py:1478-1489`, `docs/configuration.md:74` | Docs and the `### Upgrading` note. The host key and the bound login limit the damage, not the reach |
| A name whose IDNA 2003 and 2008 spellings differ must be typed as `xn--` | `secret_kinds.py:459-471` | Sentence says so |
| `packaging.licenses._spdx` is private | `sftp-surround.md §5` | `test_the_deprecated_spdx_ids_come_from_packaging` fails loudly on a move |
| The trivial-auth mapping reads asyncssh's own reason string | asyncssh `connection.py:2642-2643` | Pinned by a unit test and the in-process "lets anyone in" server |
| Test connection runs asyncssh and a key open in the API process | `sync_source.py:352-390` | Key bounded by the save-time check (about 0.2 s for RSA 4096, 5 s at most). Every other wait is under the check deadline (section 4.1.1) |
| Test connection gives up sooner than a sync: a server that answers a request in 4 s passes a sync (30 s) and fails the check (3 s) | section 4.1.1 | The docs say that Test connection uses shorter bounds than a sync |
| A worker with no user name fails every SFTP sync. The chart's OpenShift values set none | `charts/agenticos/values-openshift.yaml:9,11`, asyncssh `connection.py:8236-8241` | E36 names `LOGNAME`, and the docs say to set it. The chart is not changed in this run (`notes-for-user.md`) |
| A local user name that asyncssh's `saslprep` refuses (an unusual `LOGNAME`) gives a raw `SASLPrepError` from the options build, so that one case is not an `AppException`: a sync shows "(SASLPrepError)", and Test connection answers HTTP 500 | asyncssh `connection.py:8349-8350`, round-1 review "Out of scope" | Recorded in `notes-for-user.md`, not handled in this run |
| The tests commit (4) is red alone | dev-agent TDD flow | Squashed on merge |
| The re-cut of section 8 splits `backend/pyproject.toml` and `connectors/__init__.py` by hunk, by hand | section 8, step 4 | Each commit is checked out and its gates run. The final tree must equal the tree before the re-cut |
| The Postgres integration tests may not run on the laptop | section 7.4 | Ask before the container. If the user says no, the report names each skipped file |
| Real-server and end-to-end runs need Docker on a shared laptop | session rules in `state.json` | Ask before starting any container |
