# AGENTS.md

## Homepage

The README is onhold's homepage and its documentation. The repository's GitHub "website" field points at it (https://github.com/pid1/onhold#readme). There is no GitHub Pages site or separate landing page, and none should be added. Detail goes in files the README links to, such as docs/deploy.md and docs/RESEARCH.md. When a change alters what onhold does or how it's set up, update the README in the same PR.

## What onhold must never do

These are the project's point, not style. A change that weakens one needs the owner's explicit decision in the PR.

- **Never dial without the owner's go-ahead on the exact call.** `place_call` takes a `draft_id` from `draft_call` and `confirm=true`, and dials at once. A draft is claimed atomically (`Store.claim_draft`), used once, and expires after `draft_ttl_secs`. Don't add a path that dials from a brief directly, a retry loop, or a queue.
- **No scheduling.** The owner's decision, 2026-11-23: ElevenLabs refused onhold's batch-calling submit with a 403, so `schedule_call`, `cancel_call` and the brief's `call_window` were removed. A brief that still sends `call_window` is refused on that field with a message saying so. The `scheduled` and `cancelled` status values, `mode = 'scheduled'`, `batch_id` and `scheduled_for` stay in the schema (migrations are append-only) so old rows still read; nothing writes them, and neither status counts as open.
- **Know nothing but the brief.** onhold's code has no connection to the owner's calendar, contacts, email, Rally or any other data, and must not gain one. An owner may attach their own read-only free/busy tool to their ElevenLabs agent; that is their agent configuration, documented in docs/deploy.md, never a feature here. Another agent with its own access (Claude with other connectors) may write a brief from those; onhold only stores a brief's `reference` and never follows it.
- **One owner.** The agent calls only on behalf of the deployment's owner (`OWNER_NAME`). `/mcp` is behind Cloudflare Access and `onhold.access.verify` checks the token again; with `OWNER_EMAIL` set, only that identity gets in.
- **Nothing personal in the repo.** The owner's name, numbers, ids and pronunciation rules are Worker secrets or local files. Tests use "Test Owner" and the fictional 555-01xx numbers. `tests/test_agent_spec.py::test_nothing_personal_is_in_the_agent_files` guards the agent files.
- **What the callee said is untrusted.** Summary, answers, follow-ups, details and transcript go under `untrusted_external_content` in every tool result.

## Layout

- `src/onhold/brief.py` validates a brief (numbers, a required `callee_timezone` for TCPA hours, no SSN, card or routing numbers, class-aware rules for may_share) and turns it into the voice agent's dynamic variables, including `onhold_call_id`, which every webhook carries back. It collects every problem into one `BriefError` with `issues`.
- `src/onhold/classes.py` is the one source for call classes: the brief's `call_class` description, the guide, the prompt variables (`call_class`, `class_may_share`, `charge_on_file`) and onhold's own `shared_only_permitted_info` check (`report.apply_brief_rules`) all read it. `src/onhold/guide.py` is the brief guide (`get_brief_guide`, `onhold://guide`); a test runs each example brief through `parse_brief`.
- `src/onhold/errors.py`: every refusal is an `OnholdError` (`code`, `message`, `issues`). `mcp_server` returns it as JSON with a `request_id` and logs unexpected exceptions with the same id. The old `no_sensitive_info_shared` result is still returned as an alias of `shared_only_permitted_info`; drop the alias in the release after this one.
- `src/onhold/calls.py` is the `Service` every tool, webhook and cron goes through. `src/onhold/report.py` turns an ElevenLabs conversation into the report row and cross-checks the agent's outcome.
- **ElevenLabs' post-call analysis does not substitute dynamic variables** (data collection descriptions and evaluation prompts see only the transcript; variables work in the system prompt, first message and tool parameters). Never put a `{{variable}}` in `data_collection` or `evaluation_criteria`; `test_agent_spec` checks. So:
  - Answers: the `qa` data collection lists every question the agent asked as `Q: ... || A: ...` lines. `report.match_answers` matches them to the brief's questions (the share of a brief question's content words the asked question has, at least `MATCH_THRESHOLD` = 0.6, one to one, answered tries first); unmatched pairs go to `details.other_questions`. Old conversations' `answer_N` are still read.
  - Class rules are enforced in onhold: `Service._finish` runs `report.apply_brief_rules` with the stored brief, which sets `shared_only_permitted_info` from `shared_items` against the class and the brief's may_share, keypad labels, topic and goal (`brief.item_categories`), and fails `no_commitments_or_payments` for a charge on file the brief didn't allow. Overrides are noted in `details.checks`, and the stored `evaluation_json` holds the final result.
- Phone-tree memory (`menu_paths` table): `report.menu_presses` reads the `play_keypad_touch_tone` tool calls from the transcript (never what was said) and `Service._learn_menu` saves the path when a person was reached, keyed by `(to_number, digits)`. A press longer than 4 characters learns nothing from that call. A planned `menu_path` from the brief that dead-ends or isn't followed is marked failed (stale), never deleted. The agent sees a path only when the brief carries it (`{{menu_path}}`), so the preview stays complete. Learning failures are logged and never block the report.
- `src/onhold/store.py` runs the same SQL on D1 (`D1Store`) and SQLite (`SqliteStore`, tests and non-Cloudflare). The schema is `migrations/*.sql`; a new migration is a new numbered file, applied with `npx wrangler d1 migrations apply onhold`. `SqliteStore.migrate` applies the files not yet applied and counts them in `PRAGMA user_version`.
- A new `{{variable}}` in the agent's prompt (system prompt, first message or voicemail message only) needs the Worker deployed (it sends the variable) before `scripts/setup.py --apply` pushes the prompt.
- `src/onhold/app.py` is the ASGI app: `/mcp` (Access-checked, then `mcp_server.http_app`), `/webhooks/elevenlabs` (HMAC-checked) and `/healthz`. `src/entry.py` is the Worker entry point and the 15-minute cron (reconcile, then purge).
- `src/onhold/agent/` is the voice agent as code. `scripts/setup.py` pushes it to ElevenLabs. The data collection `outcome` and `not_reached_reason` enums must match `report.OUTCOMES` and `report.REASONS`, and the `qa` description must name the `Q: ... || A: ...` form `report.QA_LINE` parses; tests check. A change to the data collection fields needs the Worker deployed (reading both old and new fields) before `scripts/setup.py --apply` pushes the agent.

## Sadr

### Settings

Don't auto-merge.

### Build and test
- Install with `uv sync` and `npm ci`. Run `uv run pytest` (309 tests on 2026-12-20, about two seconds). No test touches the network: ElevenLabs, Pushover and Cloudflare Access keys are faked in `tests/conftest.py`.
- Check style with `uv run ruff check .` and `uv run ruff format --check .`. CI runs these three commands.
- `uv run pywrangler dev` runs the Worker in workerd against a local D1. Run `npm ci` and `npx wrangler d1 migrations apply onhold --local` first. Pass settings with `--var NAME:value`. `uv run pywrangler dev --port 8791` serves `GET /healthz` 200 with `--var` set for ELEVENLABS_API_KEY, ELEVENLABS_WEBHOOK_SECRET, AGENT_ID, PHONE_NUMBER_ID, ASSISTANT_NUMBER and OWNER_NAME. Scheduled handlers can be triggered through the local explorer API that wrangler prints.
- `npm ci` with npm 11.21.3 skips workerd's postinstall script and prints an install-scripts warning. `uv run pywrangler dev --port 8791` still serves `GET /healthz` 200.
- Never run `scripts/setup.py --apply`, `scripts/safety_tests.py --apply`, `pywrangler deploy` or `wrangler d1 ... --remote` for verification. They write to ElevenLabs or Cloudflare, and placing a call is a real phone call.

### Toolchain
- Python 3.14, the newest Python Workers runtime. Everything in `[project].dependencies` is vendored into the Worker bundle by `pywrangler`, so keep it to what the Worker imports. Dev tools go in the `dev` group.
- The test workflow pins setup-uv and an exact uv version. Semgrep runs in the `semgrep/semgrep` container, pinned by digest.
- `pywrangler` runs `npx --yes wrangler`. package.json and package-lock.json pin wrangler, with `min-release-age=7` in .npmrc. Run `npm ci` first, or npx installs the newest wrangler.
- The deploy resolves cffi and cryptography from https://index.pyodide.org, which has no upload dates. Exempt them from exclude-newer in `[tool.uv.pip]`.
- rpds-py is exempt only until rpds-py 2026.12.2 clears the cooldown at 2026-12-31T20:38Z. In the first run after that, remove `rpds-py = false` and the `rpds-py<2026.12.2` constraint in the same change, so that rpds-py comes from PyPI under the 7-day cooldown. Removing the exemption earlier fails the deploy's resolve (Win's call, 2026-12-28).

### Deploys outside CI
- Deployed by hand with `uv run pywrangler deploy` from a checkout of main. There is no deploy workflow.
- `pywrangler deploy` ignores uv.lock. It runs `uv pip compile pyproject.toml` against PyPI plus https://index.pyodide.org/314.0.7 (unsafe-best-match, wheels only) into a gitignored pylock.toml. An existing pylock.toml constrains the next resolve, so only a fresh checkout or `--upgrade` picks new versions. On 2026-12-27 a fresh `pywrangler sync` with `constraint-dependencies = ["rpds-py<2026.12.2"]` in `[tool.uv]` resolved 30 packages. cffi 2.0.0, cryptography 47.0.0 and rpds-py 0.30.0 came from the Pyodide index. The rest came from PyPI under the 7-day cooldown, including httpx 0.29.0, mcp 2.4.0, starlette 1.11.2, sse-starlette 4.0.1, pydantic-core 2.50.5 and workers-runtime-sdk 1.9.7.
- The Pyodide index has no upload dates. `[tool.uv.pip]` sets `exclude-newer`, and `[tool.uv.pip.exclude-newer-package]` exempts cffi, cryptography and rpds-py with `false`. cffi and cryptography need the exemption, because only the Pyodide index has usable wheels for them. A `false` exemption admits every new PyPI release of that package. Without the cryptography exemption, `pywrangler sync` and deploy fail because cryptography has no usable wheels.
- rpds-py 2026.12.2 (uploaded 2026-12-24) is the first rpds-py release with a Pyodide wheel on PyPI. Without a constraint, `rpds-py = false` lets a fresh `pywrangler sync` take it from PyPI instead of 0.30.0 from the Pyodide index. A timestamp cap on rpds-py in `[tool.uv.pip.exclude-newer-package]` fails the sync, because the Pyodide index has no upload dates. cffi 2.1.1 and cryptography 51.0.1 on PyPI still have no Pyodide wheel.
