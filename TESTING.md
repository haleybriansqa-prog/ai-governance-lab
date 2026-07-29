# Testing

This project was built and verified in a sandboxed environment where the npm
registry rejects every package (403 on all of `npm install`) and PyPI blocks
`mcp`, `pydantic`, `fastapi`, and `openai` specifically (403), while stdlib
and a small set of pre-cached packages (`pyyaml`) install fine. Real `npm
run build` / `pytest` / `pip install -r requirements.txt` therefore could
not be executed end-to-end in this session. Rather than skip verification,
every phase drew a hard architectural line between **tested pure logic**
and **untested protocol/integration wrappers**, and verified everything on
the tested side of that line by actually running it.

## The verified / unverified boundary

**Tested (executed, with passing assertions in this session):**

- All business logic: risk scoring, framework compliance validation,
  control/gap/report generation, intent classification, the assistant
  orchestrator, and the security threat-assessment engine.
- Every test file below was run directly with `python3` or
  `node --experimental-strip-types` — no test framework install required,
  because the logic files are dependency-free (stdlib/pyyaml on the Python
  side, relative imports with no npm packages on the TypeScript side).

**Not executed (written correctly against documented APIs, but not run):**

- `mcp-server/server.py`'s `FastMCP`/Pydantic wrapper layer (needs `mcp` +
  `pydantic`, blocked in this sandbox).
- `apps/api`'s FastAPI routes and the OpenAI Responses API integration
  (needs `fastapi` + `openai`, blocked).
- The Next.js app's actual `npm run build` / typecheck / lint (needs
  `npm install`, blocked — see the static checker below for what stands in
  for this).
- Docker image builds and the Azure Container Apps deploy workflow (no
  Docker daemon or Azure credentials in this sandbox).

Every file on the "not executed" side carries a docstring/comment saying so
explicitly, and delegates as much logic as possible to a tested module
underneath it, so the untested surface is a thin, mechanical wrapper rather
than logic that could hide a bug.

## Test suites (all passing as of the last full run)

| Suite | File | How it's run | Assertions |
|---|---|---|---|
| MCP tool logic | `mcp-server/tests/test_tools.py` | `python3 tests/test_tools.py` | 60 |
| Assistant orchestrator | `apps/web/lib/assistant/orchestrator.test.ts` | `node --experimental-strip-types` | 28 |
| Report generators | `apps/web/lib/reports/generators.test.ts` | `node --experimental-strip-types` | 17 |
| Security threat assessment | `apps/web/lib/security/threat-assessment.test.ts` | `node --experimental-strip-types` | 10 |

**Total: 115 passing assertions across 4 suites, re-verified after every phase.**

These are plain `assert`-based runner scripts (no pytest/jest, since neither
could be installed) — each prints `=== ALL CHECKS PASSED (N assertions) ===`
on success and throws on the first failure.

### Cross-language consistency check

The risk-scoring algorithm and the framework-validation rule engine are
each implemented twice — once in Python (`mcp-server/tools/risk.py`,
`tools/validation.py`) for the MCP server, once in TypeScript
(`apps/web/lib/risk-scoring.ts` / `lib/assistant/risk-calc.ts`,
`lib/assistant/framework-validation.ts`) for the web app's assistant, so the
assistant can reason about compliance without a network round trip to the
MCP server. Both implementations were run against the same test systems and
produced identical output (e.g. 92.9% vs. 11.2% compliance averages for a
low-risk vs. maximally-exposed system), which is the strongest evidence
available in this sandbox that the two stay in sync. Each file's docstring
points at its counterpart as a reminder to update both together.

## Static verification (everything that couldn't be executed directly)

`verify_web.py` (repo root) scans every `.ts`/`.tsx` file in `apps/web` and:

- resolves every `@/`-aliased and relative import against a real file on
  disk (catches typos/renames that would otherwise only surface at
  `next build` time)
- cross-checks every non-relative import against the packages actually
  declared in `apps/web/package.json`
- checks brace/paren/bracket balance per file, after stripping strings,
  comments, and template literals

As of the Phase 10 pass: **106 files scanned, 0 import-resolution issues, 0
undeclared-dependency issues, 0 balance issues.**

A second pass (the "client-hook audit") greps every file for React hook/
event-handler usage (`useState`, `useEffect`, `onClick=`, etc.) and confirms
the file's first line is `"use client";` — this is the #1 way an App Router
component silently breaks at runtime, and it's fully mechanical to check
without a real Next.js build.

`mcp-server/frameworks/*.yaml` (10 files) and every `package.json`/
`components.json` in the repo are also parsed with `yaml.safe_load` /
`json.load` to catch malformed config before it ever reaches a real
install.

`.github/workflows/ci.yml` and `.github/workflows/deploy.yml` were both
validated with `yaml.safe_load` to confirm they parse as well-formed GitHub
Actions YAML. Their actual execution (real `npm ci`, real `docker build`,
real Azure login) has not run anywhere — this repo has not been pushed to
GitHub or connected to Azure from this session.

## What running this for real would still need to verify

If you clone this repo and have working registry access:

1. `npm install` at the root, then `npm run typecheck && npm run lint &&
   npm run build --workspace=apps/web` — the static checker above is a
   stand-in for this, not a replacement.
2. `pip install -r requirements.txt` in both `apps/api` and `mcp-server`,
   then actually start the MCP server (`python server.py`) and confirm a
   real MCP client can list and call its 14 tools.
3. `docker build` each of the three `Dockerfile`s and confirm the
   `output: "standalone"` Next.js image actually serves traffic.
4. The GitHub Actions workflows themselves, once pushed — `ci.yml` on a
   real PR, `deploy.yml` against a real Azure Container Apps environment
   with the OIDC federated credential set up per `docs/DEPLOYMENT.md`.

None of these require new code — they're the "first real run" of code that
was written carefully against documented APIs but has only been verified
statically in this environment.
