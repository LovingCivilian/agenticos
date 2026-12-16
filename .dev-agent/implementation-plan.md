# Implementation plan: SFTP knowledge-base sync connector on upstream 1.125.0

Run: dev-agent `sftp-sync` (`.dev-agent/state.json`). Work tree: `/home/madany/agenticos-sftp`.
Phase 6 works on `feat/sftp-sync` after the Phase 3 fast-forward.

Inputs, in order of authority:

1. `.dev-agent/user-decisions.md` (wins over the requirements' wording).
2. `.dev-agent/design.md` (the contract for every name, number and sentence).
3. `.dev-agent/requirements.md`.

## How to use this plan

1. The design is the contract. This plan puts the design into a work order and names, for each file, what to write and in which order. Each item cites `design.md §x.y`. When this plan and the design differ, the design wins.
2. The tests from Phase 4 win over this plan on a detail that the design leaves open (section 4 lists the known ones). Write each deviation in the Phase 6 notes. Do not change a test file.
3. Port, do not re-invent. A part that the design marks PORT or ADAPT comes from the old work tree `/home/madany/agenticos-rework-sftp` (branch `feat/sftp-sync-connector`). Copy it, then change only what the design row says. Never edit the old work tree.
4. Path forms in this plan: `old:sftp.py:762` is `/home/madany/agenticos-rework-sftp/backend/app/services/rag/connectors/sftp.py`, line 762. `old:<path>` is any other path in that tree. A bare `backend/...` path is in the new work tree.
5. Read before code. Backend: `.claude/rules/architecture.md`, `code-style.md`, `exceptions-security.md`, `schemas-models.md` (for `schemas/secret.py`), `testing.md`. Skills: `rag-knowledge`, `vault-secrets`, `backend-tests`. Frontend: `.claude/rules/frontend.md`. Docs: skills `project-docs` and `ste-writing`, and `docs/howto/translate.md`.
6. Text rules for code and comments (design §1): no amendment number (A1-A32), no design file name, no `#29` in code. Upstream numbers such as `#937` stay. A comment says why. A docstring holds the contract.
7. Phase 6 does not commit, push or open a PR. Phase 7 makes the commits (the re-cut of design §8). No container starts without the user's yes (section 2.4).

## 0. Design gaps found while planning (resolved)

Two gaps were found. Both were about the commit layout (design §8). G1 and G2 were accepted on 2026-12-16 and were applied to the design. G1: `TestSshHost` checks `ssh_host` and the SSH login only, and the `SftpConfig` case of `straße` stays in `tests/test_sftp_connector.py` (commit 4). G2: the `sftp` entry of `services.json` moves to commit 2, and so does the PORT test `test_an_ssh_login_is_stored_under_the_sftp_purpose`. `test_sftp_can_be_keyed_and_the_connector_reads_that_kind` stays in commit 4, because it reads the registry.

### Notes that are not gaps

- The task brief names `vectorstore.py` for the same-address rule. The design changes no line of it. `_group_documents` already puts `source_path` in `additional_info` (`backend/app/services/rag/vectorstore.py:483-488`), and `_first_document` returns its answer through `_group_documents` (`vectorstore.py:1667`). So `vectorstore.py` does not change (design §4.6, §3.3 row "key order in `_group_documents`": DROP).
- `frontend/node_modules` does not exist in the work tree. `make licenses`, `make licenses-check`, `make lint-frontend` and vitest need it (`Makefile:780-793`). Section 2.1 installs it.
- The backend venv has an editable install that points at `/home/madany/agenticos-sftp/backend` (`backend/.venv/lib/python3.15/site-packages/_editable_impl_agenticos.pth`). A copy of `backend/` that reuses this venv imports the original code. Section 2.5 handles this for the mutation checks.

## 1. Work order and commit map

Phase 6 works through the groups in this order. Each group ends with its own tests and lint before the next group starts. The commit column is the design's re-cut (design §8). Commit 4 holds the test files from Phase 5, so no Phase 6 group makes it.

| Group | Content | Files | Commit (design §8) |
|---|---|---|---|
| P | Prerequisites, no code | none | none |
| 1 | Dependency and licence script | `backend/pyproject.toml` (dependency hunk), `backend/uv.lock`, `scripts/license_inventory.py`, `licenses/policy.toml`, `THIRD_PARTY_NOTICES.md` | 1 |
| 2 | The `ssh_credentials` secret kind | `backend/app/core/ssh_key_check.py` (new), `backend/pyproject.toml` (the `ssh_key_check.py` line of both lists), `backend/app/core/secret_kinds.py`, `backend/app/schemas/secret.py`, `backend/app/services/organization_secret.py`, and `backend/app/core/catalog/services.json` | 2 |
| 3 | The same-address core rule | `backend/app/services/rag/ingestion.py`, `backend/app/worker/tasks/rag_tasks.py`, `backend/app/services/rag/connectors/__init__.py` (the `RemoteFile.revision` comment hunk) | 3 |
| 4a | `sftp.py`: constants, `_shown`, `_file_seconds`, `SftpConfig` | `backend/app/services/rag/connectors/sftp.py` (new), `backend/pyproject.toml` (the `sftp.py` line of both lists) | 5 |
| 4b | `sftp.py`: internal classes and functions | `sftp.py` | 5 |
| 4c | `sftp.py`: connector skeleton, mode helpers, `validate_config`, `_parse`, `_login` | `sftp.py` | 5 |
| 4d | `sftp.py`: the connection (`_options`, `_refused`, `_drop`, `_forget`, `_call`, `_connect`, `_start`, `_client`, `aclose`) | `sftp.py` | 5 |
| 4e | `sftp.py`: the listing (`list_files`, `_walk`, `_visit`, `_read_folder`, `_root_refused`) | `sftp.py` | 5 |
| 4f | `sftp.py`: the fetch chain (`_fetch`, `_ask`, `_unread`, `_gone`, `_names_in`, `_read`, `_close`) | `sftp.py` | 5 |
| 4g | `sftp.py`: Test connection (`_probe`, `check`) | `sftp.py` | 5 |
| 4h | Registry | `backend/app/services/rag/connectors/__init__.py` (the registry hunk) | 5 |
| 5 | Service, config comment | `backend/app/services/sync_source.py`, `backend/app/core/config.py` | 5 |
| 6 | Frontend | `frontend/src/types/secrets.ts`, `frontend/src/components/vault/provider-icon.tsx`, `frontend/src/components/rag/connector-icon.tsx` | 5 |
| 7 | Docs | the pages of design §4.13 and their translations, `README.md` and its four translations, `CHANGELOG.md` | 6 |
| 8 | Final verification | none | none (Phase 7 re-cuts) |

Order rules inside the groups:

1. Add a path to the coverage and ty lists only after its file exists. `tests/test_coverage_gate.py::test_every_pattern_matches_something` fails on a path that matches nothing.
2. The registry line (4h) comes last in group 4. `_refuse_an_invalid_config` and `list_connectors` instantiate every registered class, and an abstract or broken class in the registry breaks every connector's tests.
3. `SftpConnector` is abstract until `list_files` and `_fetch` exist. To run the tests of 4c and 4d before 4e and 4f, give `list_files` and `_fetch` a temporary body that raises `NotImplementedError` in 4c. Replace both in 4e and 4f. Group 8 checks that no such body is left (`grep -n NotImplementedError backend/app/services/rag/connectors/sftp.py` finds nothing).
4. Where a unit test drives a connect through `list_files` or `download_file`, it turns green only when 4e or 4f exists. Run each sub-step's tests with `-k` and read which failures belong to a later sub-step. Do not start the next sub-step while a failure belongs to the current one.

Phase 7 re-cut (design §8 steps 1-5), for the record: `<base>` is the tip of `feat/sftp-sync` after the Phase 3 fast-forward, recorded in `state.json` before Phase 4. Two files go to two or more commits by hunk: `backend/pyproject.toml` (commits 1, 2, 5) and `backend/app/services/rag/connectors/__init__.py` (commits 3, 5). The tree of the last commit must equal the tree before the re-cut. Commit messages: Conventional Commits, at most 72 characters, body ends with `Refs #29`, no AI attribution line of any kind (`AGENTS.md` "Git", requirements "Text and git rules").

## 2. Commands

Make targets run from the work tree root. Backend commands run from `backend/`. Frontend commands run from `frontend/`. In one pytest command, put the `tests/integration/` files together at the end (`.claude/skills/backend-tests/SKILL.md:67-71`). Add `-p no:randomly` when a failure needs a fixed order (`pytest-randomly` is installed, `backend/pyproject.toml:313`).

Meta tests, run at the end of every group (requirements, "Verification bar"):

```bash
cd backend && uv run pytest tests/test_security_marker.py tests/test_coverage_gate.py \
  tests/test_ci_parity.py tests/test_import_cost.py tests/test_license_inventory.py -q
```

### 2.1 Prerequisites (group P)

No container. These commands may use the network.

```bash
cd /home/madany/agenticos-sftp && git status --short && git branch --show-current
# Expect feat/sftp-sync and the Phase 5 tests commit on top of <base>.
cd frontend && bun install --frozen-lockfile
# Needed by make licenses, make licenses-check, make lint-frontend and vitest.
cd backend && uv run --no-sync python -c "import app; print(app.__file__)"
# Expect /home/madany/agenticos-sftp/backend/app/__init__.py.
cd backend && uv run pytest --collect-only -q tests/test_sftp_connector.py 2>&1 | tail -3
# Expect the TDD red state: an import error on app.services.rag.connectors.sftp.
```

### 2.2 Per group (no container)

| Group | Commands |
|---|---|
| 1 | `cd backend && uv lock`, then `git diff --stat backend/uv.lock` (only the root package's requirement lines change, asyncssh stays 2.24.1). `make licenses`, then `git diff THIRD_PARTY_NOTICES.md` (expect `asyncssh` new, `sniffio` and `tqdm` changed, design §4.12). `make licenses-check`. `cd backend && uv run pytest tests/test_license_inventory.py tests/test_import_cost.py -q`. `make lint-backend`. Meta tests |
| 2 | `cd backend && uv run pytest tests/test_ssh_key_check.py -x -q`. Then `uv run pytest tests/test_secrets.py tests/test_secret_purposes.py tests/api/test_secret_routes.py tests/api/test_no_secret_escapes.py -q` The coverage check of section 2.3 for `app/core/ssh_key_check.py`. `make lint-backend`. Meta tests |
| 3 | `cd backend && uv run pytest tests/test_connector_sync_state.py tests/test_rag_document_lookup.py tests/test_connector_sync_modes.py tests/test_dropbox_connector.py -q`. `make lint-backend`. The Postgres files of section 2.4 row 1 wait for the user's yes. Meta tests |
| 4a-4g | Unit: `cd backend && uv run pytest tests/test_sftp_connector.py -x -q -k "<names of this sub-step>"`. In-process server, no database, no container: `uv run pytest tests/integration/test_sftp_connector.py -x -q -rs -k "<names>"` with no `SFTP_TEST_*` variable set, so the `[real]` cases skip (read `-rs` to confirm the skip reason). `make lint-backend` at the end of 4a and of 4g |
| 4h | `cd backend && uv run pytest tests/test_untrusted_remote_names.py tests/test_sync_source_check.py tests/test_sync_source_credentials.py tests/test_secret_purposes.py tests/test_sftp_connector.py tests/integration/test_sftp_connector.py -q`. The coverage check of section 2.3 for `sftp.py`. `make lint-backend`. Meta tests |
| 5 | `cd backend && uv run pytest tests/test_sync_source_credentials.py tests/test_sync_source_check.py tests/test_secrets.py tests/test_secret_purposes.py -q` `make lint-backend`. The whole-sync file of section 2.4 row 1 waits for the user's yes. Meta tests |
| 6 | `cd frontend && bunx vitest run src/components/rag/connector-icon.test.tsx src/components/vault/provider-row.test.tsx`. `make lint-frontend` |
| 7 | Restamp, from the root, after every translation is rewritten: `python3 scripts/check_docs_i18n.py --update <the 25 paths of section 3.7.12>`. `make lint` (it runs `check_docs_i18n.py`, `check_docs_paragraphs.py` and codespell). `make docs-build` (`--strict`, a dead link fails) |
| 8 | Section 2.3 (the full coverage check), the meta tests, `make lint`, `grep -n NotImplementedError backend/app/services/rag/connectors/sftp.py` (no hit), `git diff <base> --stat` (only the files of section 1 and the Phase 5 test files), section 2.5 (mutation checks) |

### 2.3 Coverage check for the new gated modules (no container)

From design §8. After group 2, run it with the files that exist then and only `--include=app/core/ssh_key_check.py` in the second command. After group 4h and in group 8, run it whole:

```bash
cd backend && uv run pytest tests/test_ssh_key_check.py tests/test_secrets.py \
  tests/test_secret_purposes.py tests/api/test_secret_routes.py tests/test_sftp_connector.py \
  tests/integration/test_sftp_connector.py --cov=app --cov-report= --cov-fail-under=0 -q
uv run coverage report -m --include=app/services/rag/connectors/sftp.py,app/core/ssh_key_check.py
uv run coverage report -m --include=app/core/secret_kinds.py,app/services/organization_secret.py --fail-under=0
```

Pass bar: the two new modules at 100 %, lines and branches. For `secret_kinds.py` and `organization_secret.py`, no line or branch that this change adds is in the missing list (compare with `git diff -U0 <base> -- <file>`).

### 2.4 Commands that need a container: ask the user first, never start on their own

Session rules (`state.json`): ask before any container, stack or `make dev`, and ask which embedding endpoint the end-to-end sync uses. Until the user says yes, each row below is "skipped, not run" in every report.

| # | What | Commands after the user's yes |
|---|---|---|
| 1 | Postgres integration tests: groups 3 and 5 | `make docker-test-db`, then `cd backend && POSTGRES_HOST=localhost POSTGRES_PORT=5433 POSTGRES_USER=postgres POSTGRES_PASSWORD=postgres uv run pytest tests/integration/test_sync_source_revisions.py tests/integration/test_dropbox_source_sync.py tests/integration/test_sharepoint_source_sync.py tests/integration/test_web_source_sync.py tests/integration/test_sftp_source_sync.py -q -rA`. Read the output for skips. `make docker-test-db-down` at the end |
| 2 | Real SFTP servers (design §7.5): atmoz, linuxserver, SFTPGo 2.7.6, ProFTPD 1.3.8c plain and with `DirFakeMode 0640`, Apache MINA 2.20.1 (and 5b with `eddsa`), each with a key and a password | Recipes in `/home/madany/repos/agenticos/.dev-agent/real-servers.md` "Common setup" and sections 1-5. Per server and login: `cd backend && SFTP_TEST_HOST=... SFTP_TEST_PORT=... SFTP_TEST_USER=... SFTP_TEST_PASSWORD=...` (or `SFTP_TEST_KEY_FILE=...`) `SFTP_TEST_HOST_KEY=... SFTP_TEST_ROOT=... uv run pytest tests/integration/test_sftp_connector.py -q --no-cov -k real -p no:randomly -rA`. Wait 25 s between OpenSSH runs (`PerSourcePenalties`). Run in a copy of `backend/` with its own venv, never while mutants run (section 2.5) |
| 3 | End-to-end stack (design §7.5, checks 0-14) | Own compose project, loopback ports, subnet `10.231.7.0/24`, SFTP server at `.10`, image built from the branch with the default extras, the embedding endpoint the user names. Setup in `/home/madany/repos/agenticos/.dev-agent/e2e-run.md` |

### 2.5 Mutation checks (no container, after group 8's other checks)

Design §7.6 lists each rule and the test that must fail. Method:

1. Copy `backend/` to a scratch folder without `.venv`. Run `uv sync --frozen` in the copy, so it gets its own venv and its own editable install.
2. Check the copy: `uv run --no-sync python -c "import app; print(app.__file__)"` must print a path inside the copy. A copy that reuses the original venv imports the original code, and every mutant then survives.
3. For each row: undo the rule in the copy, run the named test with `-p no:randomly`, confirm it fails, restore the rule.
4. Never run mutants while a real-server run (section 2.4 row 2) reads the same tree (design §7.6).
5. Record the expected equivalent mutants of design §7.6 last row (D01a, D19a, A12e, and the `check()` `_parse` row).

### 2.6 Gates that never run on the laptop

From design §8 and the requirements: `make test`, any whole-directory pytest, `make test-integration`, `make test-migrations`, `make db-check`, `make test-frontend`, `make test-frontend-cov`, `make build-frontend`, `make test-e2e`, `make check`, `make audit`, `make audit-frontend`, `make eval-parsing-check`, CI and CodeQL on GitHub. The final report names each of them as "not run".

## 3. Files and items, in the order to write them

### 3.1 Group 1: dependency and licence (commit 1, design §4.11, §4.12, D1, D11)

#### 3.1.1 `backend/pyproject.toml`, the dependency hunk

1. At the end of `[project] dependencies`, after `"pyotp>=2.9,<3",` (`backend/pyproject.toml:250`), add the comment block and the line of design §4.11 word for word: `"asyncssh[bcrypt]>=2.24.1",`.
2. Contract: asyncssh becomes a main dependency. The `mirage` extra and the dev group keep their own `mirage-ai[...ssh...]` requirement (`pyproject.toml:286-299`). No `(#29)` in the comment (design §3.3 row "main dependency").
3. deptry: no change (`pyproject.toml:412-418`, design §4.11 table).

#### 3.1.2 `backend/uv.lock`

1. `cd backend && uv lock`.
2. Contract: asyncssh stays 2.24.1, bcrypt stays 5.0.0. Only the root package's requirement lines change. If any other package moves, stop and report it. Do not accept an upgrade.

#### 3.1.3 `scripts/license_inventory.py`

Port the script part of `591e9a6ea1` from the old tree (`git -C /home/madany/agenticos-rework-sftp show 591e9a6ea1 -- scripts/license_inventory.py`). Items in order:

1. Imports, after `from packaging.requirements import Requirement` (`scripts/license_inventory.py:67`): `InvalidLicenseExpression`, `canonicalize_license_expression` from `packaging.licenses`, and `LICENSES` from `packaging.licenses._spdx` (packaging 26.4 is locked, design §0).
2. `DEPRECATED_SPDX_IDS: frozenset[str]`: every id that `LICENSES` marks `deprecated` (32 at packaging 26.4, probed). Built from the table, never typed by hand. `test_the_deprecated_spdx_ids_come_from_packaging` pins this.
3. `superseded(identifier: str) -> bool`: true when the id is in `DEPRECATED_SPDX_IDS` (compare in the table's key form).
4. `spdx_expression(text: str) -> str | None`: the canonical SPDX expression when `text` is a valid SPDX expression whose ids are all current. `None` for empty text, free text (`InvalidLicenseExpression`) and an expression with a deprecated id.
5. `python_license(...)` (`scripts/license_inventory.py:665-683`): a new second step right after `License-Expression`: `spdx_expression(license_field)`. A match returns it with the evidence label of `591e9a6ea1`. Free text goes on to the aliases, the classifiers and the licence file text, as before.
6. Contract: `License-Expression` still wins over a `License` field. A free-text field and a field with a deprecated id still fall through. Tests: the five of design §7.2 row `test_license_inventory.py`.

#### 3.1.4 `licenses/policy.toml`

1. `[review.python."tqdm"]` (`licenses/policy.toml:112-116`): `license = "MPL-2.0 AND MIT"`. The obligations name both texts (port the old entry).
2. New `[review.python."asyncssh"]` after `tqdm`: `license = "EPL-2.0 OR GPL-2.0-or-later"`, `status = "accepted"`. Taken under EPL-2.0, without electing the Secondary License. Names the importers: `app/services/rag/connectors/sftp.py`, `app/core/secret_kinds.py` (key header check and user-name check) and `app/core/ssh_key_check.py` (the child). `fulfilled_by`: unmodified wheel, licence ships, source link. No AGPL text in the entry (that question goes to the PR description, design §4.12).

#### 3.1.5 `THIRD_PARTY_NOTICES.md`

1. `make licenses` writes it. Never edit it by hand.
2. Expected diff: `asyncssh` new, `sniffio` (`MIT OR Apache-2.0`) and `tqdm` (`MPL-2.0 AND MIT`) changed, and the counts that follow from them. `outcome` is not in the image, so its row does not appear (design §0). Any other row change: stop and report.
3. `make licenses-check` must pass.

### 3.2 Group 2: the `ssh_credentials` secret kind (commit 2, design §4.2-§4.5, D2, D7)

#### 3.2.1 `backend/app/core/ssh_key_check.py` (new, design §3.2, §4.3)

Port `old:backend/app/services/ssh_key_check.py` (142 lines). Items in order:

1. Module docstring (ADAPT, `old:...ssh_key_check.py:1-21`): the threat (RSA validation with the GIL held, the KDF cost). The parent runs `python -I <this file>`, not `-m`. The reason: any `app.core` import runs `app/core/__init__.py`, which builds `settings` and reads a `.env`. No amendment number.
2. Imports: the standard library only, at module level (`json`, `re`, `sys`, `dataclasses`). asyncssh only inside `inspect`. No `app` import anywhere: `test_the_child_file_imports_nothing_of_the_application` pins this.
3. `MAX_RSA_BITS: int = 4096`.
4. `MAX_RSA_PRIME_GAP_BITS: int = 16`.
5. `KEY_PARSE_ERRORS: tuple[type[Exception], ...] = (ValueError, OverflowError, ZeroDivisionError, RecursionError, re.error)`.
6. `KeyReport`: frozen dataclass, `opens: bool`, `algorithm: str | None`, `rsa_bits: int | None`, `rsa_prime_gap: int | None`. Properties `rsa_too_large` (bits over `MAX_RSA_BITS`), `rsa_unbalanced` (gap over `MAX_RSA_PRIME_GAP_BITS`), `on_a_security_key` (an `sk-` algorithm).
7. `inspect(key: str, passphrase: str | None) -> KeyReport`: first import with `unsafe_skip_rsa_key_validation`, then for RSA a validated re-import from PKCS#8 (`export_private_key(format_name)`). Never raises for a bad key: catches `KEY_PARSE_ERRORS` and answers `opens=False`.
8. `main() -> None`: reads one JSON object `{"key", "passphrase"}` from stdin, writes the report as JSON to stdout.
9. `if __name__ == "__main__": main()`. `test_ssh_key_check.py` runs the file as `__main__` with `runpy.run_path` (design §3.4, §7.2).

#### 3.2.2 `backend/pyproject.toml`, the `ssh_key_check.py` lines

After the file of 3.2.1 exists: `"app/core/ssh_key_check.py",` right after `"app/core/secret_kinds.py",` in the ty override list (`pyproject.toml:687`) and in the coverage `include` list (`pyproject.toml:1844`). Same position in both lists (`tests/test_coverage_gate.py:263-268`). Re-read the line numbers before each insert: the first insert moves the later lines.

#### 3.2.3 `backend/app/core/secret_kinds.py` (design §4.2, §3.3 rows `old:secret_kinds.py`)

Items in order:

1. Imports: `from app.core.ssh_key_check import KEY_PARSE_ERRORS, MAX_RSA_BITS, KeyReport`. asyncssh stays out of module level (`tests/test_import_cost.py`). `ipaddress` and `re` if the host code needs them.
2. Module docstring (`secret_kinds.py:10-67`): an `ssh_credentials` entry, after `dropbox_app` (line 52), before `microsoft_oauth_app`. It says: a user name with a private key (and an optional passphrase) or a password, never both, bound to one host and port. The key is opened in a child process when it is stored. (`git_token` has no entry in that list today. Do not add one.)
3. `SecretKind.SSH_CREDENTIALS = "ssh_credentials"`, right after `GIT_TOKEN` (`secret_kinds.py:114`). The column is `String(32)`, so no migration.
4. `_NOT_ONE_HOST = "The host is a host name or an IP address alone, e.g. sftp.example.com."` and `ssh_host(value: str, not_one_host: str = _NOT_ONE_HOST) -> str`, beside `_ascii_host` (`secret_kinds.py:459-471`). Contract, the table of design §4.2:
   - Trim, lower case.
   - An IP address (bare, or IPv6 in brackets) comes back compressed and without brackets. A `%` zone is refused (`ipaddress` accepts a scope id, so refuse it on purpose).
   - A name: each label matches `[a-z0-9_](?:[a-z0-9_-]{0,61}[a-z0-9_])?`. An underscore is a label character. No empty label, no trailing dot, at most 253 characters in its ASCII form.
   - A non-ASCII name is encoded with IDNA 2003 (`host.encode("idna")`) and IDNA 2008 (`httpx.URL(...).raw_host`). Two different spellings: `ValueError("Write this host name in its ASCII (xn--) form.")` with this exact sentence for every caller. A name that a codec cannot encode (IDNA 2008 refuses 254 encoded characters): `ValueError(not_one_host)`.
   - A scheme, a path, `@`, `*` or any other shape: `ValueError(not_one_host)`.
   - `_ascii_host` does not change (other kinds use it, and its sentences differ: no final period).
5. The SSH login constants (PORT, `old:secret_kinds.py:351-404`): `MAX_KEY_ROUNDS`, `MAX_KEY_ITERATIONS`, `MAX_PRIVATE_KEY_CHARACTERS`, `MAX_PASSWORD_CHARACTERS`, `_LENGTH_LIMITS`, `MAX_PBKDF2_KEY_BYTES`.
6. The refusal sentences (PORT, `old:secret_kinds.py:406-430`).
7. `_OPENSSH_MAGIC`, `_READABLE_BLOCKS` (PORT, `:432-439`).
8. `_KeyHeader` (PORT, `:441`).
9. `_pbe_work` (PORT, `:446`).
10. `_first_private_key_line` (PORT, `:472`).
11. `_key_header` (PORT, `:485`): imports `asyncssh.public_key._match_next`, `asyncssh.asn1.der_decode`, `asyncssh.packet.SSHPacket` inside the function (all present in 2.24.1).
12. `_key_header_refusal` (PORT, `:558`).
13. `_refused_on(field: str, sentence: str)` (ADAPT, `:581-598`): raises a field-located refusal with `input=None`. An empty `field` keeps the location of the field validator that raises it (probed on pydantic 2.14.4, design §3.3 row `_refused_on`).
14. `_HOST_AND_PORT`, `_NOT_A_BOUND_HOST` (PORT, `:603-608`). `_NOT_A_BOUND_HOST` keeps "... with an optional port, e.g. sftp.example.com or [2001:db8::7]:2222. An IPv6 address goes in brackets."
15. `class SshCredentialsSecret(_SecretBase)` (ADAPT, `old:secret_kinds.py:610`). Put it after the helpers above. Contract (design §4.2):
    - `model_config = ConfigDict(hide_input_in_errors=True)`. It merges with `_SecretBase`'s `extra="forbid", frozen=True`.
    - Fields with the old titles and descriptions: `kind: Literal[SecretKind.SSH_CREDENTIALS]`, `username: str` (1-255, pattern `^[^\s\x00-\x1f\x7f-\x9f]+$`), `host: str` (max 253 + `len(":65535")`), `private_key: CredentialStr | None` (max `MAX_PRIVATE_KEY_CHARACTERS`, `x-textarea`), `passphrase: SealedStr | None` (1 to `MAX_PASSWORD_CHARACTERS`), `password: CredentialStr | None` (max `MAX_PASSWORD_CHARACTERS`).
    - `_short_enough_to_read` (field validator, mode `before`, on `private_key`, `passphrase`, `password`): the length check before any decode, raised through `_refused_on` with an empty location. Never a `PydanticCustomError` (its `input` would be the over-long secret).
    - `_a_user_name_ssh_can_send` (field validator on `username`, NEW): `asyncssh.saslprep.saslprep(value)` must accept it (import inside the validator). `SASLPrepError`: `ValueError("The user name has a character that an SSH login cannot send.")`. The stored value stays as typed.
    - `_spelled_as_a_source_host` (field validator on `host`): split with `_HOST_AND_PORT`. Remove one trailing dot from the host part. Call `ssh_host(host, _NOT_A_BOUND_HOST)`. IPv6 back in brackets. Port 1-65535, leading zeros dropped. A bad shape, a bad port, or a shape refusal from `ssh_host`: `_NOT_A_BOUND_HOST`. Only the IDNA refusal keeps its own xn-- sentence.
    - `_one_method_and_a_key_that_can_be_read` (model validator, mode `after`): exactly one of `private_key` and `password` (user decision Q1). Both: `_refused_on("password", "An SSH login holds a private key or a password, not both. Remove one of them.")`. Neither: `_refused_on("private_key", "An SSH login needs a private key or a password.")`. `passphrase` only with a key (the old sentence, through `_refused_on("passphrase", ...)`). Then the cheap header checks through `_key_header_refusal`, raised with `_refused_on`. No bare `ValueError` in this validator: its `input` would be the whole model, secrets included.
    - `hint` (property): `self.username[-4:]`.
    - `allows(self, hostname: str, port: int) -> bool`: `hostname` as `SftpConfig` spells it. Port 22 matches the bound host with or without `:22`. Any other port must be written in the bound host. Own body, no shared helper with `GitTokenSecret`.
    - `opening_refusal(self, report: KeyReport | None) -> tuple[str, str] | None`: PORT `old:secret_kinds.py:713-734`. Answers `(field, sentence)` or `None`. `None` as `report` is the child's timeout.
16. The three unions: `SshCredentialsSecret` in `StorableSecret` (`secret_kinds.py:905-925`), `TypedSecret` (`:928-947`) and `SecretValue` (`:956-978`). Put it after `GitTokenSecret` in each.
17. `_STORABLE_ADAPTER: TypeAdapter[StorableSecret] = TypeAdapter(StorableSecret, config=ConfigDict(hide_input_in_errors=True))` (`secret_kinds.py:982`). The outermost setting decides what `str()` shows (design §0).
18. `_KIND_MODELS[SecretKind.SSH_CREDENTIALS] = SshCredentialsSecret`, after `GIT_TOKEN` (`:1068-1087`).
19. `_KIND_LABELS[SecretKind.SSH_CREDENTIALS] = ("SSH login", "A user name with a private key or a password, for an SFTP server, and the one host it may be used with.")`, after `GIT_TOKEN` (`:1089-1166`).
20. `GitTokenSecret` does not change.

Dependencies: item 4 before item 15 (`ssh_host` default argument). Items 5-14 before item 15.

#### 3.2.4 `backend/app/schemas/secret.py` (design §4.5)

1. `SecretCreate` (`schemas/secret.py:33`) and `SecretUpdate` (`schemas/secret.py:81`): `model_config = ConfigDict(hide_input_in_errors=True)`, with the comment of `old:backend/app/schemas/secret.py`. Pydantic merges it with `BaseSchema.model_config`.
2. Contract: `str()` and `repr()` of a `ValidationError` from these models show no input. `errors()` still has `input`, and our own refusals carry `input=None` (3.2.3 item 15). The one known exception, upstream's `CredentialStr` length check, is in `notes-for-user.md` and stays.

#### 3.2.5 `backend/app/services/organization_secret.py` (design §4.4)

Port `old:organization_secret.py:68-160` and `:734-757`. Items in order:

1. Imports: `asyncio`, `sys`, `json`, `from pathlib import Path`, `from app.core import ssh_key_check`, `KeyReport`, `SshCredentialsSecret`, `InternalError`, `ExternalServiceError` (whatever is not imported yet).
2. `KEY_CHECK_SECONDS = 5.0`: the child's budget, start included.
3. `MAX_CONCURRENT_KEY_CHECKS = 2`: per event loop.
4. `_KEY_CHECKS_BUSY`: the old sentence.
5. `_KEY_CHECK_COMMAND = (sys.executable, "-I", str(Path(ssh_key_check.__file__)))`. Not `-m` (design §4.3). Upstream's `html_parse` launcher does the same (`backend/app/workflows/nodes/html_parse/_handler.py:128,312-314`).
6. `_key_check_gates` and `_key_check_gate()`: one semaphore of `MAX_CONCURRENT_KEY_CHECKS` per running event loop (PORT).
7. `async _open_in_a_child(key: str, passphrase: str | None) -> KeyReport | None`: the gate first. Both slots busy: `ExternalServiceError(message=_KEY_CHECKS_BUSY, code="SERVICE_BUSY")` (503). Start `_KEY_CHECK_COMMAND` with `env={}`, the key and passphrase as JSON on stdin only (never in argv or env). Wait at most `KEY_CHECK_SECONDS`. On timeout: kill, reap shielded, answer `None`. On cancel: kill and reap shielded, then re-raise. A child that exits without a report: `InternalError`.
8. `OrganizationSecretService._refuse_a_key_that_does_not_open(value) -> None` (async): only for an `SshCredentialsSecret` with a `private_key`. Opens the key with `_open_in_a_child`, asks `value.opening_refusal(report)`, and on a refusal raises `refused_field(f"value.{field}", sentence)` (`backend/app/core/field_errors.py:160-171`).
9. Call site in `create`: right after `await self._refuse_duplicate_name(ctx, name)` (`organization_secret.py:318`), before `seal_secret` (`:319`).
10. Call site in `update_reporting`: inside `if value is not None:`, right after `self._refuse_kind_change(secret, value)` (`organization_secret.py:449`), before `if not ctx.has(Perm.BUDGETS_MANAGE):` (`:450`). So a refused key takes no pricing advisory lock (`hold_subject`), and a caller without `secrets:edit` starts no child (`_get` with `Perm.SECRETS_EDIT` at `:429` comes first).

Tests that pin the order: `test_a_rotation_to_a_key_that_does_not_open_is_refused`, `test_a_rotation_to_a_key_that_does_not_open_takes_no_pricing_lock`, `test_a_caller_who_may_not_edit_the_secret_starts_no_child` (design §7.6).

#### 3.2.6 `backend/app/core/catalog/services.json` (design §4.10, commit 2)

Write the entry of section 3.5.3 now, so that the `purpose="sftp"` tests of `tests/test_secrets.py` and the PORT test of `tests/test_secret_purposes.py` can pass. It goes in commit 2.

### 3.3 Group 3: the same-address core rule (commit 3, design §4.6, §4.7, D3, D5)

#### 3.3.1 `backend/app/services/rag/ingestion.py`

1. `StoredDocument` (`ingestion.py:59-72`): new last field `source_path: str | None = None`, the stored document's own address.
2. Its docstring: the first rule "Both fields or neither" becomes "These facts are one document's, or none", and it keeps its reason (`#548`). Add: the revision of a listed file speaks for one address, so a caller compares it only when the two addresses agree. Keep "Absent means no match ...".
3. `_stored(doc)` (`ingestion.py:76-83`): add `source_path=meta.get("source_path") or None`. An empty string becomes `None`, as the other fields do.
4. Contract: `existing_document` and its fallback by name (`backend/app/services/rag/vectorstore.py:1590-1612`) now carry the matched document's own address. An upload has an empty `source_path`, so `None`.

#### 3.3.2 `backend/app/worker/tasks/rag_tasks.py`

1. Revision skip (`rag_tasks.py:2129-2134`): add `and existing.source_path == remote_file.source_path` after `existing.document_id`, before the revision compare (design §4.6 code block).
2. Record after an equal hash (`rag_tasks.py:2157-2161`): add the same condition after `existing.document_id`, before `existing.source_revision != remote_file.revision`.
3. Comment at `rag_tasks.py:2125-2128`: replace with the "New" text of design §4.6 table row 1, reflowed to the block's width.
4. Comment at `rag_tasks.py:2162-2163`: replace with the "New" text of row 2.
5. Nothing else in the loop changes. `source_revision=remote_file.revision or ""` at `:2242` stays (design §2 row "The stored revision is the listing's").

#### 3.3.3 `backend/app/services/rag/connectors/__init__.py`, the comment hunk

`RemoteFile.revision` comment (`__init__.py:43-45`): keep the three lines and add "An equal value is taken as unchanged. A connector whose value can repeat for other bytes (SFTP's size and mtime) says what it misses in its docstring, and a `full` run reads every file." (design §4.6 row 3). This hunk goes to commit 3. The registry hunk (3.4.8) goes to commit 5.

#### 3.3.4 `backend/app/services/rag/vectorstore.py`

No change (section 0, notes).

Effect to confirm with the group 3 tests: Dropbox keeps its skip and its stamp (its address `dropbox://...` is found by address), and `tests/test_dropbox_connector.py` stays green (requirement 5, design §4.6 "Effects").

### 3.4 Group 4: `backend/app/services/rag/connectors/sftp.py` (new, commit 5, design §3.1, §4.1, §5, §6)

The base is `old:sftp.py` (1607 lines). Port its parts in the order below and change only what each item says. asyncssh is imported inside the functions that use it, never at module level. Types for annotations come from a `TYPE_CHECKING` block (`old:sftp.py:134-143`).

Names that tests patch must be read through a module attribute at call time:

- `asyncssh.connect`, `asyncssh.import_private_key`: call them as `asyncssh.<name>(...)` after `import asyncssh` inside the function. Never `from asyncssh import connect`.
- `resolve_pinned_url` and `deployment_allowlist`: import them by name at module level (`from app.core.sanitize import ...`), so `sftp.resolve_pinned_url` can be patched (design §7.4).
- `getpass`: `import getpass` at module level and call `getpass.getuser()`.
- `settings`: `from app.core.config import settings`, read `settings.MAX_UPLOAD_SIZE_MB` at call time.
- Every bound constant: read the module global at call time. No default argument and no instance field holds a copy (design §4.1.1).

#### 3.4.1 Sub-step 4a: module head, constants, `_shown`, `_file_seconds`, `SftpConfig`

1. Module docstring (ADAPT, `old:sftp.py:1-91`, design §3.1 row 1). Keep: the host binding, the address, `size:mtime` and its gap, the hardening, untrusted names, the key cost, the link race, `getpass`. Remove: `fetch_file`, "returns the revision", `ChangedSinceListing`, `SYNC_ALLOWED_HOSTS`, and the A30 sentence of the link-race paragraph (`old:sftp.py:69-72`). The `getpass` paragraph says that the connector names `LOGNAME` (E36). The bounds paragraph says that one file's deadline grows with the cap from a floor of `FILE_SECONDS`. Add: verify-or-raise, `WithdrawnFile`, the allowlist, Test connection and its deadline.
2. Imports (ADAPT, `old:sftp.py:93-143`): standard library (`asyncio`, `copy`, `getpass`, `logging`, `math`, `posixpath`, `re`, `socket`, `time`, `dataclasses`, `datetime`, `pathlib.Path`, `typing`, `urllib.parse.quote`), `pydantic`, `settings`, `AppException`, `BadRequestError`, `ConfigurationError`, `ExternalServiceError`, `UrlRefusedError`, `deployment_allowlist`, `resolve_pinned_url`, `SecretKind`, `SshCredentialsSecret`, `StorableSecret`, `ssh_host`, `KEY_PARSE_ERRORS`, and from `app.services.rag.connectors`: `BaseSyncConnector`, `ConfigRefusal`, `ConnectionCheck`, `ConnectorConfig`, `RemoteFile`, `RemoteListing`, `SourceChangedDuringSync`, `SourceCredentialRefused`, `WithdrawnFile`. Not: `spelled_host`, `STORED_CONFIG`, `saving`, `normalized_extensions`, the shared `DEFAULT_EXTENSIONS`, `ChangedSinceListing`. The import from `app.services.rag.connectors` works as in `dropbox.py`: the package imports this module at its end.
3. Constants (design §4.1.1 table, values exact): `CONNECT_SECONDS = 30.0`, `KEEPALIVE_SECONDS = 30.0`, `REQUEST_SECONDS = 30.0`, `CHECK_SECONDS = 12.0`, `CHECK_CONNECT_SECONDS = 8.0`, `CHECK_REQUEST_SECONDS = 3.0`, `LISTING_SECONDS = 1800.0`, `FILE_SECONDS = 1200.0`, `MIN_BYTES_PER_SECOND = 85 * 1024`, `LISTING_CONCURRENCY = 4`, `CHUNK_BYTES = 255 * 1024`, `MAX_DEPTH = 32`, `MAX_FOLDERS = 10_000`, `MAX_NAMES = 1_000_000`, `MAX_FILES = 100_000`, `MAX_NAME_BYTES = 255`, `MAX_PATH_BYTES = 4096`, `MAX_LISTED_BYTES = 64 * 1024 * 1024`, `DEFAULT_EXTENSIONS = (".pdf", ".docx", ".md", ".txt")`, `MAX_EXTENSIONS = 100`, `MAX_EXTENSION_CHARACTERS = 16`, `_REGULAR = 1`, `_DIRECTORY = 2`, `_SYMLINK = 3`, `_UNKNOWN = 5`. The keepalive count is 3. Port the old comments for each (`old:sftp.py:150-206`).
4. `_HOST_KEY_TYPES`, `_SCHEMES` (`frozenset({"sftp"})`), `_MIB` (PORT, `old:sftp.py:197-206`). `_KEY_TYPE`, `_PUBLIC_KEY_LINE`, `_PORT_IN_HOST` (PORT, `:210-214`). `_NOT_A_HOST_KEY` (ADAPT, `:216-223`: the old `_NOT_A_HOST` sentence goes, `ssh_host` owns the host sentence). `_CONTROL` (PORT, `:225`: C0, DEL, C1, U+2028, U+2029). `_EXTENSION = re.compile(r"^\.[a-z0-9]{1,10}$")` (design §4.1.2).
5. `_shown(text) -> str` (PORT, `old:sftp.py:228`): control characters become `?`, and the text is shortened as the old one does. Every remote name passes it before it reaches a sentence or a log line (K13).
6. `_file_seconds(cap: int) -> float` (NEW, design §4.1.1): `return max(FILE_SECONDS, math.ceil(cap / MIN_BYTES_PER_SECOND))`. 1200 at 10 MB, 1205 at 100 MB, 6024 at 500 MB. With `MIN_BYTES_PER_SECOND = math.inf` the cap term is 0.
7. `class SftpConfig(BaseModel)` (design §4.1.2):
   - `model_config = ConfigDict(extra="forbid")`.
   - Fields with the titles and descriptions of `old:sftp.py:273-299`: `host: str`, `port: int = Field(default=22, ge=1, le=65535)`, `root_path: str`, `host_key: str = Field(..., json_schema_extra={"x-textarea": True})`, `include_subfolders: bool = True`, `extensions: list[str] = Field(default_factory=lambda: list(DEFAULT_EXTENSIONS))`. Each required field keeps its `title`: the base `validate_config` names it in "Missing required field: <title>".
   - `_host`: `ValueError("Put the port in the Port field, and the host alone here.")` when `_PORT_IN_HOST` matches. Else `return ssh_host(value)` with the default sentence.
   - `_root_path` (PORT, `old:sftp.py:316-336`): trimmed, absolute, no control character, no `..`, a leading `//` folded, at most 1024 characters.
   - `_host_key` (PORT, `old:sftp.py:338-376`): one public key line of a type in `_HOST_KEY_TYPES`, kept as `<type> <base64>`. A `known_hosts` or `authorized_keys` line gets the "Paste only the key type and the key" sentence. `asyncssh.import_public_key` must succeed. Catch `KEY_PARSE_ERRORS` and raise `_NOT_A_HOST_KEY` `from None`.
   - `_extensions` (ADAPT, always applied, no `STORED_CONFIG`), in this order: trim, lower case, drop blanks, add the leading dot, refuse an entry over `MAX_EXTENSION_CHARACTERS` (before the pattern), refuse an entry that does not match `_EXTENSION`, drop duplicates in one pass and keep the first order, refuse more than `MAX_EXTENSIONS`, refuse an empty result. Each sentence names its bound.
   - `server(self) -> str`: `<host>:<port>`, an IPv6 host in brackets (PORT, `:383`).
   - `url(self) -> str`: `sftp://<server>`, the port always written (PORT, `:388`, K14).
   - `authority(self, username: str) -> str`: `sftp://<quote(username, safe='')>@<server>` (PORT, `:397`, K14).
8. `backend/pyproject.toml`: now that the file exists, add `"app/services/rag/connectors/sftp.py",` after `"app/services/rag/connectors/dropbox.py",` in the ty override list (`pyproject.toml:723`) and in the coverage `include` list (`pyproject.toml:1880`). Above it in each list, the comment `# Which host is sent the SSH login, and what a server it chose may send back.` (design §4.11).

Tests green after 4a: the Form tests that build `SftpConfig` directly, the Address tests, `test_a_file_deadline_grows_with_the_upload_cap_and_never_falls_below_its_floor`, `test_the_file_type_constants_are_asyncssh_s`.

#### 3.4.2 Sub-step 4b: internal classes and functions (design §4.1.3, PORT unless named)

In order, from `old:sftp.py:407-672`:

1. `_Stat` with `of`, `revision` (`f"{size}:{mtime}"`, `None` without both) and `moved_from` (compares size and mtime where both answers carry them). Design §3.1 rows.
2. `_Identity` with `of` and `differs` (owner, group, mode). A `NamedTuple`, because `_fetch` uses `_replace`.
3. `_Listed` (what the listing said of one file) and `_UNLISTED` (a file `_fetch` gets without a listing, tests only).
4. `_Target` (ADAPT): path (bytes), shown name, account, `seconds: float` (NEW: the length of this file's deadline, which E31 names) and `deadline` (monotonic). Docstring: "`deadline` is when the file's own `seconds` run out".
5. `_Walk` with its fields, `stop`, `past_deadline`, `note`, `unreadable`, `listing`. `complete` comes from the walk, not from `not problems`. Bad names keep `complete`. Untyped entries, unreadable folders and bounds set `complete=False`.
6. `_date` (an mtime that a datetime cannot hold gives no date).
7. `_remote_file`: no revision over the cap, so the file reaches `_fetch` and fails visibly.
8. `_megabytes`.
9. `_readable` (ADAPT): not regular is E26 (`ExternalServiceError`). Over the cap is E22 (`BadRequestError` with `size_bytes`, `limit_bytes`). Docstring: "taken as a deletion, would have the file's document removed" in place of "would have the file skipped on every run".
10. `_scandir(sftp, folder: bytes)`: the async generator cast, its `aclose` sends the folder's CLOSE.

Tests green after 4b: `test_the_stat_revision_needs_both_size_and_mtime`.

#### 3.4.3 Sub-step 4c: connector skeleton, mode helpers, `validate_config`, `_parse`, `_login`

1. `class SftpConnector(BaseSyncConnector)`: `CONNECTOR_TYPE = "sftp"`, `DISPLAY_NAME = "SFTP server"`, `SECRET_KIND = SecretKind.SSH_CREDENTIALS`, `CONFIG_MODEL = SftpConfig`. Docstring (ADAPT, `old:sftp.py:673-688`): "A reconnect that fails stops the sync, so one sync sends one refused login at most" in place of the kept-refusal sentence.
2. `__init__` (ADAPT, `old:sftp.py:690-710`): `_conn`, `_sftp`, `_ended`, `_host = ""`, `_parents`, `_listed`, `_config`, `_opened`, `_stalled`, plus `_deadline: float | None = None` and `_connected: bool = False`. No `_refusal`.
3. `_connect_seconds(self) -> float`: `CONNECT_SECONDS if self._deadline is None else CHECK_CONNECT_SECONDS`.
4. `_request_seconds(self) -> float`: `REQUEST_SECONDS if self._deadline is None else CHECK_REQUEST_SECONDS`.
5. `_left(self, bound: float) -> float`: `bound` when `self._deadline is None`. Else `left = self._deadline - time.monotonic()`. When `left <= 0`: raise `ExternalServiceError(f"{self._host} did not answer within {CHECK_SECONDS:g} seconds.")` (E5 with `CHECK_SECONDS`). Else `min(bound, left)`.
6. `_timeout_sentence` (or inline): a timeout names the number that ran out. With `wait = self._left(bound)`, the number is `bound` when `wait >= bound`, else `CHECK_SECONDS`. Format every number with `:g` ("0.2", "1", "8", "12"). Section 4, A1 and A2.
7. `validate_config(self, config) -> ConfigRefusal | None` (ADAPT, `old:sftp.py:712`, model `git.py:260-288`):
   1. `refusal = await super().validate_config(config)`. Return it when set.
   2. `SftpConfig.model_validate(config)`. On `ValidationError`: the first entry of `exc.errors(include_url=False, include_input=False)`, `field = str(loc[0])` when `loc` is not empty, message with the prefix "Value error, " removed. Return `ConfigRefusal(message, field)`.
   3. `await asyncio.to_thread(resolve_pinned_url, parsed.url(), _SCHEMES, private_allowlist=deployment_allowlist())`. `UrlRefusedError`: `ConfigRefusal(message=str(exc), field="host")`.
   4. Return `None`. Never raise.
8. `_parse(self, config) -> SftpConfig` (ADAPT, `old:sftp.py:874`): parse once per config value. Keep a deep copy of the config and the parsed model in `self._config`. `model_validate` gets no `context`. A config that no longer parses raises the raw pydantic `ValidationError` (E41).
9. `_login(credential, parsed) -> SshCredentialsSecret` (staticmethod, PORT, `old:sftp.py:891`, sentences `:899-918`): `BadRequestError` E1 for `None` and for another kind. E2 when `not credential.allows(parsed.host, parsed.port)`. Runs before anything is resolved or dialled.
10. Temporary bodies for `list_files` and `_fetch` that raise `NotImplementedError` (section 1, order rule 3). Remove them in 4e and 4f.

Tests green after 4c: the Form tests through `validate_config` (`test_validate_config_names_the_field_it_refuses`, `test_the_address_check_runs_off_the_event_loop`, `test_the_url_checked_for_ssrf_always_names_the_port`, `test_a_host_with_a_scheme_path_user_or_port_is_refused_on_the_host_field`, `test_a_config_with_a_field_it_does_not_know_is_refused`, `test_a_list_of_file_types_is_bounded_and_the_field_named`, `test_validate_config_refuses_a_host_inside_the_network_on_the_host_field`), `test_a_private_host_is_refused_unlisted_and_accepted_listed_by_validate_config`, `test_a_listed_host_that_resolves_to_loopback_link_local_or_metadata_is_still_refused` (its `validate_config` part), `test_a_host_on_the_mcp_allowlist_is_not_an_sftp_host` (its `validate_config` part), `test_an_sftp_source_has_no_version_so_every_run_lists`.

#### 3.4.4 Sub-step 4d: the connection

In order:

1. `_options(login, host_key: str, connect_seconds: float) -> SSHClientConnectionOptions` (staticmethod, ADAPT, `old:sftp.py:921`). Runs in a thread. Steps in this order (design §4.1.4):
   1. `getpass.getuser()`. `OSError` (Python 3.13 and later) or `KeyError`: raise E36, `ConfigurationError("This worker has no user name, and the SSH client needs one. Set LOGNAME in the environment of the API and the worker.")`. Never `SourceCredentialRefused`.
   2. Re-parse the login (`old:sftp.py:948`). A pydantic `ValidationError`: raise `SourceCredentialRefused("The SSH login in the Vault does not pass this version's checks. Store it again.")` `from None` (E11, second sentence).
   3. For a key login: `asyncssh.import_private_key(key, passphrase)`. Catch `KEY_PARSE_ERRORS` around this call only. Raise `SourceCredentialRefused("The private key in the Vault could not be read with its passphrase.")` `from None` (E11, first sentence). Log the host only, never the key text.
   4. The option literal of `old:sftp.py:941-982` (design §4.1.6): `config=None`, `username`, `password` (password login only), `client_keys` (the key, or `None` for a password), `ignore_encrypted=False`, `known_hosts=([pinned], [], [], [], [], [], [])`, `agent_path=None`, `agent_forwarding=False`, `gss_host=None`, `gss_kex=False`, `gss_auth=False`, `x509_trusted_certs=None`, `x509_trusted_cert_paths=[]`, `pkcs11_provider=None`, `host_based_auth=False`, `public_key_auth` and `password_auth` (only the method in use), `kbdint_auth=False`, `preferred_auth`, `disable_trivial_auth=True`, `compression_algs=["none"]`, `proxy_command=None`, `keepalive_interval=KEEPALIVE_SECONDS`, `keepalive_count_max=3`, `connect_timeout=connect_seconds`, `login_timeout=connect_seconds`. No `tunnel=None` (it has no effect, design §4.1.6).
   - Old catch around the whole call goes (it read a user-name `SASLPrepError` as a key that does not open).
2. `_refused(exc, parsed, login) -> AppException` (staticmethod, ADAPT, `old:sftp.py:985-1034`). Log first: `logger.warning("SFTP connect to %s failed: %s: %s", host, type(exc).__name__, _shown(str(exc)))`. Then, in this order:
   1. `asyncssh.HostKeyNotVerifiable`: E6 `BadRequestError`.
   2. `asyncssh.KeyExchangeFailed`: E7 `BadRequestError`.
   3. `asyncssh.PermissionDenied` whose `reason == "Trivial auth disabled"` (`asyncssh connection.py:2641-2642`): E9 `BadRequestError("<h> let this worker in without checking its login, so the sync stopped. Check the server's settings.")`.
   4. `asyncssh.PermissionDenied`: E8 `SourceCredentialRefused("The login to <h> as <u> did not complete. Check the user name and the key or password in the Vault.")`.
   5. `asyncssh.ConnectionLost`: E10 `ExternalServiceError("The connection to <h> was lost.")`.
   6. `asyncssh.ChannelOpenError`: E12 `BadRequestError("<h> has no SFTP service for <u>.")`.
   7. `asyncssh.SFTPError`: E13 `ExternalServiceError("<h> answered the start of the SFTP session in a way this worker cannot use.")`.
   8. Anything else: E13 `ExternalServiceError("<h> closed the connection.")`.
   - The `KEY_PARSE_ERRORS` branch goes (`_options` raises E11 itself).
3. `_drop(self)` (PORT, `old:sftp.py:1036`): abort the connection and forget it.
4. `_forget(self)` (PORT, `old:sftp.py:1042`): forget the connection and its session watcher, answer the old connection.
5. `_call[T](self, request: Awaitable[T]) -> T` (ADAPT, `old:sftp.py:1050-1112`):
   1. `bound = self._request_seconds()`, `wait = self._left(bound)` (this can raise E5). The named number: `bound` or `CHECK_SECONDS` (item 6 of 3.4.3).
   2. Run the request with `wait` as its limit. On expiry: abort the connection first (`_drop`), then cancel the request and await it, then raise `ExternalServiceError(f"{self._host} did not answer within {named:g} seconds.")` (K8).
   3. A lost connection: drop, log with `_shown`, raise `ExternalServiceError(f"The connection to {self._host} was lost.")`.
   4. `PacketDecodeError` becomes `SFTPBadMessage` (as old).
6. `_connect(self, parsed, login) -> SSHClientConnection` (ADAPT, `old:sftp.py:1149`):
   1. Resolve: `asyncio.to_thread(resolve_pinned_url, parsed.url(), _SCHEMES, private_allowlist=deployment_allowlist())`. In Test connection only, under `asyncio.timeout(self._left(CHECK_SECONDS))`. Its `TimeoutError`: E42, the E5 sentence with `CHECK_SECONDS`. The thread is left to end on its own. `UrlRefusedError` (and its subclass `SSRFBlockedError`, E39): `BadRequestError(message=str(exc))`.
   2. Options: when `self._opened` is `None`, `self._opened = await asyncio.to_thread(self._options, login, parsed.host_key, self._connect_seconds())`. The `AppException`s of `_options` pass through. Not bounded by the check deadline (the save-time key check bounds it).
   3. Dial each pinned IP in order: `asyncssh.connect(ip, pinned.port, flags=socket.AI_NUMERICHOST, config=None, options=self._opened)` (K1, K7). In Test connection, compute `wait = self._left(self._connect_seconds())` before the `try` and wrap the connect in `asyncio.timeout(wait)`. Compute it outside the `try`, so that its E5 stops the loop and is not caught as a dial failure.
   4. Catch order inside the loop (`TimeoutError` is a subclass of `OSError` since Python 3.11, so it comes first): `TimeoutError`: keep E5 with the named number (`self._connect_seconds()`, or `CHECK_SECONDS` when the deadline was the smaller), go on. `OSError`: log, keep E4 `ExternalServiceError("<h> could not be reached on port <p>.")`, go on. `asyncssh.Error`: raise `self._refused(exc, parsed, login)` at once. Any other `Exception`: raise E13 at once, with its type and `_shown(str(exc))` in the log (section 4, A3).
   5. After the loop: raise the kept failure of the last address.
   - Every failure of `_connect` is an `AppException`.
7. `_start(self, conn, parsed, login) -> SFTPClient` (PORT, `old:sftp.py:1216`): `await self._call(conn.start_sftp_client(path_encoding=None, sftp_version=3))`. An `asyncssh.Error`: `self._refused(...)`.
8. `_client(self, parsed, login) -> SFTPClient` (ADAPT, design §4.1.5):
   1. An open connection with a live session (`_sftp`, `_ended` not done, `_conn` not closed): return the session.
   2. Else `_drop()`, then `self._host = parsed.host` (before `_connect`: `_left` and `_call` name it), then `_connect` and `_start`.
   3. `SourceCredentialRefused`: `_drop()`, raise it as it is.
   4. Any other `AppException`: `_drop()`. First connect (`self._connected` is `False`): raise it as it is. Reconnect: raise `SourceChangedDuringSync(message=f"The sync lost its connection to {parsed.host}, and a new connection failed: {exc.message}")` `from exc` (E34).
   5. Success: keep `_sftp`, start the `_ended` watcher (`asyncio.ensure_future(sftp.wait_closed())`), set `self._connected = True`.
   - No kept refusal and no `with_traceback`.
9. `aclose(self) -> None` (ADAPT, `old:sftp.py:859`): `close()`, then `asyncio.wait_for(conn.wait_closed(), self._request_seconds())`, `abort()` on timeout. Not `_left`. Safe twice and before a connection. Never raises.

Tests green after 4d (some need 4e for a `list_files` call): `test_a_request_past_its_deadline_aborts_the_connection_before_it_waits`, `test_a_request_the_stall_aborted_reports_the_stall`, `test_aclose_is_safe_twice_and_before_a_connection`, `test_a_connection_that_does_not_close_in_time_is_aborted[sync]` and `[check]`, `test_the_connection_options_read_nothing_from_the_worker`, `test_the_connection_options_bound_the_connect_and_keep_it_alive`, `test_compression_is_never_negotiated`, `test_the_private_key_opens_off_the_event_loop`, `test_a_private_key_that_does_not_open_is_the_credential_refused`, `test_a_damaged_private_key_is_refused_in_our_words`, `test_a_stored_login_that_no_longer_passes_its_checks_is_the_credential_refused_in_its_own_words`, `test_no_refusal_carries_the_servers_own_text`.

#### 3.4.5 Sub-step 4e: the listing

1. `list_files(self, config, credential) -> RemoteListing` (ADAPT, `old:sftp.py:740`): `parsed = self._parse(config)`, `login = self._login(credential, parsed)`, `sftp = await self._client(parsed, login)`, `return await self._walk(sftp, parsed, login)`. Docstring `Raises:`: `BadRequestError`, `SourceCredentialRefused` (a refused login, a key that does not open), `ExternalServiceError`, `ConfigurationError` (names `LOGNAME`, E36).
2. `_walk` (PORT, `old:sftp.py:1238`): `LISTING_CONCURRENCY` readers, a bounded queue, `LISTING_SECONDS`, the result sorted by path. Fills `self._listed` (path to `_Listed`) for `_fetch`.
3. `_visit` (PORT, `old:sftp.py:1295`): a refused root raises `_root_refused(...)`. A refused folder below it is E17 (`unreadable`), and the walk goes on.
4. `_read_folder` (PORT, `old:sftp.py:1312`): `anext(entries, None)` through `_call`, names before types, links skipped, the extension filter, the folder CLOSE through `_call` in `finally`.
5. `_root_refused(exc, parsed, login) -> AppException` (staticmethod, ADAPT, `old:sftp.py:1395`): `SFTPNoSuchFile` or `SFTPNotADirectory` (MINA, code 19): E14 `BadRequestError("There is no folder <r> on <h>, or it is not a folder.")`. `SFTPPermissionDenied`: E15. Other: E16. `<r>` is the root through `_shown`.
6. Remove the temporary `list_files` body.

Tests green after 4e: the unit Connection group (`test_each_pinned_address_is_dialled_numerically_and_never_the_name`, `test_the_sftp_session_takes_names_as_bytes_and_speaks_version_3`, `test_a_refused_sftp_session_does_not_leave_its_connection_open`, `test_when_every_address_fails_the_last_one_decides_the_sentence`, `test_a_refused_address_moves_on_to_the_next_and_a_login_refusal_does_not`, `test_a_refused_login_is_the_credential_refused`, `test_a_server_that_lets_anyone_in_is_not_the_credential_refused`, `test_a_failed_first_connect_is_raised_as_it_is`, `test_a_worker_with_no_user_name_is_told_to_set_logname_and_the_credential_is_not_flagged` (its `list_files` part), `test_a_handshake_that_breaks_with_another_error_is_the_servers_fault` (its first-connect part), `test_no_log_record_holds_a_secret_of_the_login`, `test_a_server_s_message_reaches_the_log_on_one_line`), the Root sentences group, the Allowlist dial tests, and in the integration file the groups Links/types/folders, Root, Listing mechanics, Bounds, Names/logs, and Login/host key.

#### 3.4.6 Sub-step 4f: the fetch chain

1. `_fetch(self, file, dest_path, config, credential) -> None` (ADAPT, `old:sftp.py:762`, design §4.1.4 steps 1-10). In this order:
   1. `parsed = self._parse(config)`, `login = self._login(credential, parsed)`, `sftp = await self._client(parsed, login)`.
   2. `cap = settings.MAX_UPLOAD_SIZE_MB * _MIB` (read now). `seconds = _file_seconds(cap)`. `target = _Target(path=file.id.encode(), name=_shown(file.name), account=login.username, seconds=seconds, deadline=time.monotonic() + seconds)`. `listed = self._listed.get(file.id, _UNLISTED)`.
   3. L1: `path_stat = await self._ask(sftp, target, sftp.lstat(target.path), "before")`. `before = _readable(path_stat, target, cap)`.
   4. NEW: `if before.moved_from(listed.stat)`: raise E23 `ExternalServiceError(f"{target.name} changed after this sync listed it, so it was not read. The next sync reads it.")`. No byte is read.
   5. OPEN: `handle = await self._ask(sftp, target, sftp.open(target.path, "rb", block_size=0), "before")`.
   6. F1: `first = await self._ask(..., handle.stat(), "before")`. `opened = _readable(first, target, cap)`. `seen = _Identity.of(first)`. `expected = listed.identity._replace(permissions=path_stat.permissions)`. `if expected.differs(seen)`: raise E25 (the sentence of `old:sftp.py:828-833`). Owner and group come from the listing, the mode from L1 (D4, `DirFakeMode`). The A30 fallback branch goes.
   7. Reads: `received = await self._read(sftp, target, handle, dest_path, cap, opened.size)`.
   8. F2 and L2: `last = await self._ask(..., handle.stat(), "while")`, `after = _Stat.of(last)`, `moved = _Stat.of(await self._ask(..., sftp.lstat(target.path), "while"))`. CLOSE in `finally` through `_close`.
   9. Decisions, in this order: (a) `after != opened` or `_Identity.of(last).differs(seen)`: E24 `ExternalServiceError(f"{target.name} changed while it was downloaded. The next sync reads it again.")`. (b) `moved != before`: E24 `ExternalServiceError(f"{target.name} was replaced while it was downloaded. The next sync reads it again.")`. (c) `received > cap`: `BadRequestError` (`old:sftp.py:844-851`). (d) size known and not `received`: `ExternalServiceError` (`old:sftp.py:852-856`).
   10. Return `None`. The sync loop stores `remote_file.revision` (`rag_tasks.py:2242`).
2. `_ask[T](self, sftp, target, request, when) -> T` (ADAPT, `old:sftp.py:1424`): through `_call`. `SFTPNoSuchFile`: `raise await self._unread(sftp, target, when)`. `SFTPPermissionDenied`: E30 `BadRequestError("The account <u> may not read <n>.")`. Other `SFTPError`: E30 `ExternalServiceError("The server refused to read <n>.")`. Server text to the log through `_shown`.
3. `_unread(self, sftp, target, when) -> WithdrawnFile | ExternalServiceError` (ADAPT, `old:sftp.py:1518`): `WithdrawnFile(f"{target.name} was deleted {when} it was downloaded.")` when `_gone` answers true (E27). Else E28 `ExternalServiceError("The server lists <n>, but answers that it does not exist.")`.
4. `_gone(self, sftp, target) -> bool` (ADAPT, `old:sftp.py:1528`): one parent listing per folder per sync (`self._parents`). Docstring: "taken for a deletion, its document would be removed".
5. `_names_in(self, sftp, folder, name, target) -> frozenset[int] | None` (ADAPT, `old:sftp.py:1559`): bytes compare, hashes kept, bounded by `MAX_NAMES` and the file deadline. NEW for a folder that answers `SFTPNoSuchFile`: one `sftp.stat` (not `lstat`, it follows a link as OPENDIR does) of the root of `self._config`'s parsed model, through `_call`. A root that answers a folder: `frozenset()` (the folder is gone). Anything else, or no root: raise E29 `ExternalServiceError("The server answers that <n> does not exist, and its folder could not be listed to confirm it.")`. Do not cache the root answer. A failed listing, `MAX_NAMES` or the file deadline: E29 too.
6. `_read(self, sftp, target, handle, dest_path, cap, size) -> int` (ADAPT, `old:sftp.py:1459`): chunked READs of `CHUNK_BYTES` through `_call`, stop at the reported size, the cap and `target.deadline`. Checks `len(data)` (K11). The deadline sentence: E31 `f"{target.name} did not download within {target.seconds:g} seconds."`. Docstring `Raises:` says "the file's deadline passed". A local write failure stays a raw `OSError` (E40).
7. `_close(self, sftp, target, handle) -> None` (PORT, `old:sftp.py:1502`): a refused CLOSE is logged, a stalled one drops the connection (E35). Never fails the file.
8. Remove the temporary `_fetch` body.

Tests green after 4f: unit Credential group (`test_a_source_without_a_credential_or_with_another_kind_is_refused`, `test_a_secret_bound_to_another_host_or_port_is_refused_before_anything_is_dialled`), `test_a_connection_lost_during_a_request_is_dropped_and_the_next_file_opens_a_new_one`, `test_an_sftp_session_that_ended_while_its_connection_stays_open_is_opened_again`, `test_the_private_key_is_opened_once_a_sync_and_reused_to_reconnect`, `test_a_failed_reconnect_stops_the_sync`, `test_a_login_refused_on_a_reconnect_is_the_credential_refused`, the reconnect part of `test_a_handshake_that_breaks_with_another_error_is_the_servers_fault`, and in the integration file the groups Read, Change, Delete, Identity, Stalls/reconnects, Reconnect stops, Revision edge cases, Caps/replies, Tree, Not regular, Isolation.

#### 3.4.7 Sub-step 4g: Test connection

1. `_probe(self, sftp, parsed, login) -> None` (NEW, design §4.1.4): the shape of `_visit` at depth 0 with one READDIR. `entries = _scandir(sftp, parsed.root_path.encode())`. `await self._call(anext(entries, None))` (a root with no entry is a pass: a bare `anext` would raise `StopAsyncIteration`, an HTTP 500). `await self._call(entries.aclose())` in `finally`. An `asyncssh.SFTPError` from either call: raise `self._root_refused(exc, parsed, login)`. Section 4, A7.
2. `check(self, config, credential) -> ConnectionCheck` (NEW, design §4.1.4):
   1. `parsed = self._parse(config)`, outside the `try`.
   2. `self._deadline = time.monotonic() + CHECK_SECONDS`. This also puts the instance in the check mode. Do not reset it at the end: the `aclose` after the check uses `CHECK_REQUEST_SECONDS`.
   3. `try`: `login = self._login(credential, parsed)`, `sftp = await self._client(parsed, login)`, `await self._probe(sftp, parsed, login)`.
   4. `except AppException as exc`: `return ConnectionCheck(ok=False, findings=[exc.message])`.
   5. `return ConnectionCheck(ok=True)`. Stores nothing.

Tests green after 4g: the unit Test connection group (`test_the_check_deadline_and_the_key_open_fit_inside_the_api_limit`, `test_a_connection_test_uses_its_own_shorter_bounds`, `test_a_connection_test_with_three_silent_addresses_ends_by_its_deadline_with_our_sentence`, `test_a_connection_test_whose_name_resolves_slowly_ends_by_its_deadline`, `test_a_connection_test_reports_a_missing_credential_and_a_wrong_host_binding_as_findings`), the `check()` parts of the E36 and the handshake tests, and the integration Test connection group. `test_the_connector_listing_offers_a_connection_test_for_sftp` waits for 4h.

#### 3.4.8 Sub-step 4h: registry (`backend/app/services/rag/connectors/__init__.py`, design §4.7)

After the `dropbox` lines (`__init__.py:297-299`), in the same shape:

```python
from app.services.rag.connectors.sftp import SftpConnector

CONNECTOR_REGISTRY["sftp"] = SftpConnector
```

This hunk goes to commit 5. Tests green after 4h: `tests/test_untrusted_remote_names.py` (no override of `download_file`), `tests/test_sync_source_check.py`, the kind map in `tests/test_sync_source_credentials.py` (9 connectors), the schema tests over the registry (`test_no_connector_config_schema_carries_a_credential_field`, `test_every_declared_field_is_something_the_wizard_can_draw`, `test_a_required_field_is_refused_by_the_label_the_form_shows`), `test_the_connector_listing_offers_a_connection_test_for_sftp`, and `test_sftp_can_be_keyed_and_the_connector_reads_that_kind` in `tests/test_secret_purposes.py`.

### 3.5 Group 5: service and config comment (commit 5)

#### 3.5.1 `backend/app/services/sync_source.py` (design §4.8)

1. Rename `_RETIRED_CREDENTIAL_FIELDS` (`sync_source.py:65-67`) to `_CREDENTIAL_FIELDS` and add `"password"`, `"private_key"`, `"passphrase"`.
2. Move the comment of `sync_source.py:60-62` back above the set, and extend it with the text of design §4.8: the last three are an SSH login's, and a password posted in a config would sit in plaintext in a JSONB column. `_CHECK_SECONDS = 20` stays, without that comment above it.
3. `_refuse_a_credential_in_the_config` (`sync_source.py:70-95`): use the new name. Its logic does not change: a name is refused only when the connector's `CONFIG_MODEL` lacks it.
4. Contract: every connector type now refuses these three names on create, Test connection and update, with the vault sentence and `details.fields`. The sync loop does not run this check, so a stored source keeps syncing. Not a breaking change (design §4.8, commit 5 body).

Test: `test_a_password_private_key_or_passphrase_in_the_config_is_refused` over `sftp`, `s3` and `web`.

#### 3.5.2 `backend/app/core/config.py` (design §4.9)

Comment of `OUTBOUND_PRIVATE_ALLOWLIST` (`config.py:1480-1488`): "the git, web, S3 and A2A clients" becomes "the git, web, S3, SFTP and A2A clients". Reflow the block. No other change. No new setting.

#### 3.5.3 `backend/app/core/catalog/services.json` (design §4.10)

Group 2 writes it (section 3.2.6, commit 2). After the `dropbox` entry, the last entry of the array (`services.json:209-217`), add:

```json
{
  "id": "sftp",
  "label": "SFTP server",
  "category": "connector",
  "kind": "ssh_credentials",
  "help_url": "https://man.openbsd.org/ssh-keygen.1",
  "description": "An SSH login an SFTP sync source reads a folder with, bound to its host. Prefer a key to a password."
}
```

No `icon` key (SFTP has no brand). Keep the file's two-space JSON layout.

### 3.6 Group 6: frontend (commit 5, design §4.10)

1. `frontend/src/types/secrets.ts` (`:13-31`): add `| "ssh_credentials"` after `| "git_token"` in `SecretKind`. Do not add `github_app` (out of scope, `notes-for-user.md`).
2. `frontend/src/components/vault/provider-icon.tsx`: import `Server` from `lucide-react` (keep the import list sorted: after `Route`, before `TrainFront`). Add `sftp: Server` to `SERVICE_MARKS` (`:32-58`), with a short comment if the neighbours have one (an SFTP server is a server, not a brand). Without it the vault draws an "s" monogram (`:120-121`).
3. `frontend/src/components/rag/connector-icon.tsx`: `import { Database, Globe, Server } from "lucide-react"`. `const Glyph = type === "web" ? Globe : type === "sftp" ? Server : Database`. The docstring names the server glyph: "the website connector a globe, an SFTP server a server, anything else a database".
4. No message file changes (labels come from the backend, the wizard from the schema).

Tests (from Phase 4, not changed here): `connector-icon.test.tsx` "draws an SFTP server as a server", `provider-row.test.tsx` row `["sftp", "lucide-server"]`.

### 3.7 Group 7: docs (commit 6, design §4.13)

Rules for every page:

- Prose in ASD-STE100 (skill `ste-writing`). Short sentences, active voice.
- No paragraph over 115 words (`scripts/check_docs_paragraphs.py`). Split a long one into a list.
- No double backticks (`scripts/check_backticks.py`).
- A translated page pins each English anchor: `## Konfiguracja SFTP { #sftp-setup }`. New headings get new pinned anchors in all three translations, in the English order.
- Write the English page first. Then rewrite the same passage in `.pl.md`, `.de.md` and `.es.md` (README also `.tr.md`). Restamp all 25 translations at the end (3.7.12), never a translation that nobody rewrote.
- Use the terminology of `docs/howto/translate.md`.

#### 3.7.1 `docs/howto/configure-sync-sources.md` and `.pl.md`, `.de.md`, `.es.md`

1. Intro list (`:3-5`): add an SFTP server.
2. CLI comment (`:34`): add `sftp` to the example list.
3. New CLI example "Add an SFTP source", after "Add a Dropbox source" (`:97-113`), before "Trigger sync manually" (`:114`). `--type sftp`, `--secret-id` the SSH login, a `--config` with `host`, `port`, `root_path`, `host_key`. A line that links to `#sftp-setup`.
4. UI step 3 (`:142-144`): add "SFTP server" to the connector list.
5. UI step 5 (`:147-149`): SFTP joins SharePoint and Dropbox for Test connection. For SFTP the test waits less than a sync does, so a slow server can fail the test and still sync.
6. "What a second sync does" (`:203-229`): an SFTP file with an unchanged size and mtime is skipped without a download, and what that misses (link to the new section).
7. New section `## SFTP setup` after the Dropbox section (after `### Network` at `:844-850`, before `## API reference` at `:851`). Subsections:
   1. Get the host key: `ssh-keyscan`, then compare `ssh-keygen -lf` with the fingerprint the administrator gives.
   2. Add an SSH login to the Vault: user name, bound host (with the port when not 22), a private key with an optional passphrase, or a password, never both. A key is preferred. The key is opened when it is stored.
   3. SFTP connector config fields: a table of `host`, `port`, `root_path`, `host_key`, `include_subfolders`, `extensions` (at most 100 types, at most 16 characters each).
   4. What a sync reads and transfers: the address `sftp://<user>@<host>:<port><path>`, the revision `size:mtime`, the gap (an edit that keeps the size and the whole-second mtime is not seen), how to run `full` once (set the mode to `full`, trigger a sync, wait until that run has finished, set the mode back. A run reads the mode when it starts, and the trigger takes no mode), the bounds, the cap, links and special files skipped, names left out, four folders at a time, a file changed after the listing or during its read fails once and the next run reads it. One sentence on the address: a change of the user name, the host or the port gives every file a new address, the next complete run ingests every file again and removes the old documents.
   5. Network: `OUTBOUND_PRIVATE_ALLOWLIST` and its reach (every organization, every port), the pinned host key, no `~/.ssh`, no agent, no Kerberos, confine the account, OpenSSH `PerSourcePenalties`. One sentence on `LOGNAME`: a worker or API process that runs under a user ID with no user name needs `LOGNAME` set, and without it every SFTP sync and Test connection stops with a sentence that says so (E36).
8. Troubleshooting: one entry for each user-facing sentence of design §6 (E1-E16, E20, E22-E31, E33, E34, E36, E39 at least), headed `### SFTP: "<sentence start>"`, after the Dropbox entries (`:1239-1299`), before "Scheduled syncs are not running" (`:1300`). Plus "SFTP (`sftp`) is available." in the list under "Unknown connector type" (`:1033-1042`).

#### 3.7.2 `docs/secrets.md` and translations

1. Kinds table (`:98-112`): row `ssh_credentials` after `git_token`: a user name with a private key (optional passphrase) or a password, and the one host and port it may be used with.
2. A paragraph after `git_token`'s (`:134-137`): the bound host, the key opened at save in a child process with a 5 s budget, RSA at most 4096 bits, no security keys (`sk-`), the hint is the end of the user name.

#### 3.7.3 `docs/file-processing.md` and translations

1. `:2044-2049`: SFTP's size and mtime as a revision that can miss a change, `full` as the remedy, and the skip before the download only for a document stored at the file's own address.
2. `:2145-2148`: "..., an `aws_credentials` pair for S3, a `git_token` for a Git repository or an `ssh_credentials` login for an SFTP server, declared ...".
3. `:2163-2165`: "Posting the old field names, or an SSH login's `password`, `private_key` or `passphrase`, is answered with ...". It applies to every connector.
4. `:2335-2337`: SFTP shipped as the `sftp` connector, with a link to `howto/configure-sync-sources.md#sftp-setup`.

#### 3.7.4 `docs/howto/add-sync-connector.md` and translations (user decision Q3)

Only the `RemoteFile.revision` bullet (`:117-120`): "A file whose revision equals the stored one is skipped before the download" becomes "A file whose revision equals the one stored at the file's own address is skipped before the download". The same clause in `.pl.md:128-131`, `.de.md:130-133`, `.es.md:125-128`. Nothing else on the page.

#### 3.7.5 `docs/configuration.md` and translations

`:74`, the `OUTBOUND_PRIVATE_ALLOWLIST` cell: "Read by ... the `git`, `web`, `s3` and `sftp` connectors ..." and "wherever the name is resolved (workflow HTTP steps, git, web, S3, SFTP, A2A, ...)".

#### 3.7.6 `docs/data-protection.md` and translations

`:270`: an SFTP source pulls documents in too. Its login sends the server the user name and the password, or a signature made with the key. The key itself never leaves.

#### 3.7.7 `docs/licenses.md` and translations

1. `:50`: the evidence list adds "a `License` field that is a valid SPDX expression".
2. `:109`: `tqdm` is `MPL-2.0 AND MIT`.
3. A new row "EPL-2.0 OR GPL-2.0-or-later (`asyncssh`)": taken under EPL-2.0, the obligation (licence text, source availability) and how it is met (unmodified wheel, licence ships, source linked in the notices).

#### 3.7.8 `README.md`, `README.de.md`, `README.es.md`, `README.pl.md`, `README.tr.md`

The two connector lines in each: `README.md:378` and `:410`, the same rows at `:380` and `:412` in de, es, pl, and `README.tr.md:382` and `:414`. Name SFTP servers among the sync sources. No figure, no count.

#### 3.7.9 `CHANGELOG.md`, under `## [Unreleased]` (English only)

Headings in the file's order: `### Added`, `### Changed`, `### Fixed`, `### Upgrading`.

1. `### Added`: the SFTP connector, the SSH login kind, Test connection for SFTP, and in the same entry: an SFTP file is compared with a stored revision only at its own address.
2. `### Changed`: a sync source's config that holds `password`, `private_key` or `passphrase` is refused for every connector, as `service_account_json` and the S3 keys already are. A source that already holds one keeps syncing, and an edit of its config must remove the key.
3. `### Fixed`: the licence inventory reads a valid SPDX `License` field (`sniffio` and `tqdm` rows).
4. `### Upgrading`: hosts already in `OUTBOUND_PRIVATE_ALLOWLIST` are now also reachable over SSH by SFTP sources of every organization, on every port. Review the list.
5. No "Fixed" entry for the same-address rule (design §4.13).

#### 3.7.10 Pages that do not change

`docs/about/*`, the README figures, `docs/security.md`, `docs/deploy.md`, `docs/kubernetes.md`, `docs/architecture.md`, `mkdocs.yml` (no new page).

#### 3.7.11 Order inside group 7

English pages, then the translations page by page, then README, then CHANGELOG, then the restamp, then `make lint` and `make docs-build`.

#### 3.7.12 The restamp

One run from the root, after every translation is rewritten:

```bash
python3 scripts/check_docs_i18n.py --update \
  docs/howto/configure-sync-sources.pl.md docs/howto/configure-sync-sources.de.md docs/howto/configure-sync-sources.es.md \
  docs/secrets.pl.md docs/secrets.de.md docs/secrets.es.md \
  docs/file-processing.pl.md docs/file-processing.de.md docs/file-processing.es.md \
  docs/configuration.pl.md docs/configuration.de.md docs/configuration.es.md \
  docs/data-protection.pl.md docs/data-protection.de.md docs/data-protection.es.md \
  docs/licenses.pl.md docs/licenses.de.md docs/licenses.es.md \
  docs/howto/add-sync-connector.pl.md docs/howto/add-sync-connector.de.md docs/howto/add-sync-connector.es.md \
  README.pl.md README.de.md README.es.md README.tr.md
```

### 3.8 Group 8: final verification

1. Section 2.3 in full. Both new modules at 100 %.
2. The meta tests. `make lint`.
3. `grep -n NotImplementedError backend/app/services/rag/connectors/sftp.py`: no hit.
4. `grep -rn "#29\|A[0-9]\{1,2\}\b\|design.md" backend/app/services/rag/connectors/sftp.py backend/app/core/ssh_key_check.py`: no amendment number, no design file, no fork issue in code (read each hit, an upstream `#NNN` is allowed).
5. `git diff <base> --stat`: only the files of section 1 and the Phase 5 test files. No test file changed by Phase 6 (`git diff <test_commit_sha> --stat -- backend/tests 'frontend/src/*.test.tsx'` is empty).
6. Section 2.5, mutation checks.
7. The Phase 6 notes: each deviation from this plan, each test that decided an ambiguity, and each gate that did not run (section 2.4, 2.6).

## 4. Ambiguities, and what the plan assumes

The design leaves these details open. A Phase 4 test may settle each one either way. Where a test decides, the test wins.

| # | Point | Plan assumes |
|---|---|---|
| A1 | How a timeout knows which number ran out. `_left(bound) -> float` answers only the wait | The caller keeps `bound` and compares: `wait >= bound` names `bound`, else `CHECK_SECONDS`. In a sync the answer is always `bound` |
| A2 | The format of `<s>` in E5 and E31 | `:g` everywhere: "0.2", "1", "8", "12", "1205". The design's examples ("within 1 seconds", "0.2 seconds", "8 seconds") and the old `{REQUEST_SECONDS:g}` (`old:sftp.py:1094`) agree |
| A3 | The E13 sentence for an exception from `asyncssh.connect` that is not an `asyncssh.Error`. Design §6 E13 gives two sentences and does not pair this case with one | "<h> closed the connection.": `_connect` routes it through `_refused`, whose last branch it reaches, and `_refused` logs the type and `_shown(str(exc))`. Chained `from None`, as the old `_refused` callers chain |
| A4 | The order inside `_connect`: resolve first or options first | Resolve first (the design row order), then options (cached), then the dial. E36 still dials nothing. A refused host does not wait for the key open |
| A5 | `ssh_host`: its own IDNA code or `_ascii_host` with remapped sentences | Own code beside `_ascii_host`, the same IDNA 2003 and IDNA 2008 rule. The xn-- sentence ends with a period, as design §4.2 writes it. `_ascii_host` does not change |
| A6 | Whether `check()` clears `_deadline` when it ends | It does not. The `aclose` after the check then waits `CHECK_REQUEST_SECONDS` (design §4.1.4, `aclose` row) |
| A7 | In `_probe`, a refused folder CLOSE, and a CLOSE failure after a READDIR that already failed | As the walk does at the root (`_visit` with `_read_folder`): an `SFTPError` from the READDIR or the CLOSE becomes `_root_refused`. An exception in `finally` replaces the first one, as in the old walk. Every outcome is an `AppException` |
| A8 | `_left` when the deadline is exactly reached | `left <= 0` raises E5 with `CHECK_SECONDS` |
| A9 | `_file_seconds` returns an `int` when the cap term wins (`max(float, int)`) | Kept as written in design §4.1.1. `:g` prints both the same. The annotation stays `float` |
| A10 | Sentences the design names but does not quote: passphrase without a key, `_KEY_CHECKS_BUSY`, the key-check refusals, the identity sentence E25 detail, the bound sentences of `_Walk.stop`, the other two E31 sentences, the field titles and descriptions of `SftpConfig` and `SshCredentialsSecret` | Port them word for word from the old code that the design row cites. The ported tests assert them |
| A11 | Where in `secret_kinds.py` the SSH login block sits | After `ssh_host`, so its helpers sit together. `SecretKind`, the unions and the two dicts get their entry right after `GIT_TOKEN` or `GitTokenSecret` |
| A12 | The `ssh_credentials` entry in the `secret_kinds.py` module docstring: the design cites `:10-67`, and that list has no `git_token` entry | After `dropbox_app`, the other connector kind |
| A13 | How a test reaches `getpass.getuser` | `import getpass` at module level and `getpass.getuser()` at call time. A patch of `getpass.getuser` or of `sftp.getpass.getuser` reaches it |
| A14 | Which tests in 4c and 4d can run before `list_files` and `_fetch` exist | Temporary `NotImplementedError` bodies make the class concrete. Tests that drive a connect through `list_files` or `download_file` are expected to fail until 4e or 4f (section 1, order rule 4) |
| A15 | The CHANGELOG and docs wording | Free text that holds the facts of design §4.13 and passes the docs gates |

## 5. Out of the plan

Phase 6 does not do these. Each one is a "no" from the requirements, a user decision or the design.

From the requirements ("Not in this change", decision 12):

1. A `Source.SFTP` filter value (`backend/app/services/rag/filters.py`).
2. Edits to `docs/about/*`.
3. The README figures and counts (`docs/assets/readme/figures.html`, the `.webp` files).
4. Anything in the S3 connector.
5. The sync-log colour fix (`sync-source-logs.tsx`, `RAGSyncLogItem.error_message`).
6. The shared A->B->A gap.
7. SSRF address forms in `sanitize.py`.

From the user's decisions:

8. A login with both a key and a password (Q1: exactly one method).
9. SFTP in `deployment_profile.py:270-272`, `docs/security.md` or `docs/deploy.md` (Q2).
10. A new setting. No `SYNC_ALLOWED_HOSTS`, no `_listed_hosts`, no data-protection report row for it.
11. Any change on `docs/howto/add-sync-connector.md` other than the one clause (Q3).

From the design:

12. No change to `GitTokenSecret`, `_ascii_host`, SharePoint, or the shared connector package's extensions.
13. No `fetch_file`, `FetchedFile`, `ChangedSinceListing`, `restamp_revision`, `STORED_CONFIG`, `saving`, shared `normalized_extensions`.
14. No settle window, no `remote_version` override, no sticky `_refusal` cache, no new shared exception.
15. No change to `vectorstore.py`, and no change to the key order of `_group_documents`.
16. No migration, no model change, no new page, no onboarding or dashboard change.
17. No handling of a `LOGNAME` that asyncssh's `saslprep` refuses (a risk row in design §9).
18. No fix of the upstream findings in `.dev-agent/notes-for-user.md`: the raw name in the per-file note (`rag_tasks.py:2279-2282`), "1 files failed.", `may_replace`, `_SECRET_MODELS` coverage, `github_app` in `secrets.ts`, "Updating a source", the `CredentialStr` input, `aclose` outside the timeouts in `sync_source.py`, the SharePoint and Dropbox `check` 500, `docs/file-processing.md` "A change signal", `docs/architecture.md:121`, the OpenShift chart and `docs/kubernetes.md`.
19. No change to Mirage or its SSH mount.
20. No change to a test file in Phase 6.
21. No commit, push, PR or container start without the user's yes. No `make check` or full suite on the laptop.
