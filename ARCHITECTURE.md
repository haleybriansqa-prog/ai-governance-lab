# Architecture

## System overview

```
                     ┌─────────────────────┐
                     │   apps/web (Next.js) │
                     │  Dashboard, Inventory,│
                     │  Risk, Compliance,    │
                     │  Assistant, Reports   │
                     └──────────┬────────────┘
                                │ REST / Server Actions
                     ┌──────────▼────────────┐
                     │   apps/api (FastAPI)   │
                     │  business logic, auth  │
                     │  verification, reports │
                     └──────────┬────────────┘
                                │
                ┌───────────────┼────────────────┐
                │                                 │
      ┌─────────▼─────────┐           ┌───────────▼───────────┐
      │  PostgreSQL         │           │   mcp-server (Python)  │
      │  (Azure Flexible)   │           │  validate_*, calculate_ │
      │                      │           │  risk, generate_*       │
      └──────────────────────┘           └────────────┬───────────┘
                                                        │
                                          ┌─────────────▼─────────────┐
                                          │ frameworks/*.yaml (10)       │
                                          │ NIST AI RMF · ISO 42001 ·   │
                                          │ EU AI Act · NIST 800-53 ·   │
                                          │ OWASP LLM · OWASP API ·     │
                                          │ OWASP Web · MITRE ATLAS ·   │
                                          │ MITRE ATT&CK · CIS AI       │
                                          └──────────────────────────────┘
```

The AI Governance Assistant (chat) in `apps/web` calls the OpenAI Responses API with function-calling definitions that map 1:1 to the MCP server's tools, so the assistant can review a system, calculate its risk score, validate it against one or more frameworks, and return structured findings + recommendations in a single turn.

## Data model

Defined in `prisma/schema.prisma`. Key entities: `Organization`, `User`, `AISystem`, `RiskAssessment`, `Framework`, `FrameworkAdoption`, `Control`, `Finding`, `Policy`, `Report`, `ChatSession`/`ChatMessage`, `AuditLog`. Auth.js's required models (`Account`, `Session`, `VerificationToken`) live in the same schema so a single Postgres instance backs both auth and domain data.

## MCP server

`mcp-server/server.py` loads every `frameworks/*.yaml` file at startup (verified working — loads all 10 framework definitions). Phase 5 adds the actual MCP tool registrations:

| Tool | Framework(s) |
|---|---|
| `validate_nist_ai_rmf` | NIST AI RMF |
| `validate_iso42001` | ISO/IEC 42001 |
| `validate_eu_ai_act` | EU AI Act |
| `validate_nist_800_53` | NIST SP 800-53 |
| `validate_owasp_llm` | OWASP Top 10 for LLM Applications |
| `validate_owasp_api` | OWASP API Security Top 10 |
| `validate_owasp_web` | OWASP Top 10 (Web) |
| `validate_mitre_atlas` | MITRE ATLAS |
| `validate_mitre_attack` | MITRE ATT&CK |
| `validate_cis_ai` | CIS AI Controls |
| `calculate_risk` | Score an AI system from its inventory attributes + risk assessment answers |
| `generate_controls` | Recommend missing controls for a system/framework pair |
| `generate_gap_analysis` | Diff current state vs. target compliance state |
| `generate_executive_report` | Summarize risk + compliance posture across systems |

Each AI system's applicable framework set is inferred from its inventory attributes rather than validated against all ten unconditionally: `isPublicFacing` pulls in OWASP Web, `externalApis`/`internetAccess` pulls in OWASP API, `ragEnabled`/`fineTuned` pulls in OWASP LLM + MITRE ATLAS, and every system gets NIST AI RMF + the org's chosen baseline (ISO 42001 and/or NIST 800-53) as the governance floor.

All tools return structured JSON validated against Pydantic schemas in `mcp-server/schemas/`.

## Phase plan (complete)

1. **Scaffold** — monorepo, Next.js, FastAPI, Tailwind, shadcn/ui, Azure Postgres config, Prisma, Auth.js
2. **Dashboard, navigation, layout, authentication**
3. **AI Inventory** — CRUD + detail profile pages
4. **Risk Assessment engine** — questionnaire, live scoring
5. **MCP Server** — real tool implementations
6. **AI Governance Assistant** — streaming chat + function calling into MCP
7. **Compliance dashboard** — ten frameworks, control mapping, findings
8. **Policies** — generation + editing
9. **Reports** — executive/compliance/risk/gap/audit, PDF/Markdown/JSON export
10. **Security module, Docker images, CI/CD, final polish and documentation**

Each phase shipped complete, working code for its scope — no placeholder pages. See `docs/TESTING.md` for what has been executed and verified in this build environment versus written-but-unexecuted pending real package-registry/Docker/Azure access.

## Security module (Phase 10)

`apps/web/lib/security/threats.ts` defines an 8-threat catalog aligned to
the OWASP Top 10 for LLM Applications, each with a `trigger` predicate over
an AI system's inventory attributes, a `typicalImpact`, and `mitigation`
guidance. `threat-assessment.ts` runs `assessAllThreats(system)`, which
evaluates every threat's trigger, derives likelihood from whether the
trigger fired and whether `humanOversight` mitigates it, and looks up
severity from a 3×3 likelihood × impact `SEVERITY_MATRIX`, returning
findings sorted by severity descending. Covered by
`threat-assessment.test.ts` (10 assertions). Surfaced in the app at
`app/(dashboard)/security`.

## Containerization and deployment (Phase 10)

Each of the three services has its own multi-stage `Dockerfile`:

- `apps/web/Dockerfile` — Next.js build with `output: "standalone"` (set in
  `next.config.ts`) for a minimal runtime image.
- `apps/api/Dockerfile` — installs both `apps/api/requirements.txt` and
  `mcp-server/requirements.txt`, since `openai_assistant.py` imports the
  MCP tool modules directly for local function-calling.
- `mcp-server/Dockerfile` — runs `server.py` with `MCP_TRANSPORT=streamable-http`
  so it can be reached as its own internal-only Azure Container App
  (`server.py` defaults to stdio transport otherwise, for local MCP clients).

`.github/workflows/ci.yml` runs the Python and TypeScript test suites, a
full `npm ci`/typecheck/lint/`next build`, and a `py_compile` syntax check
on every push/PR. `.github/workflows/deploy.yml` runs after CI succeeds on
`main`: builds and pushes each service's image to Azure Container Registry
and rolls out the matching Container App, authenticating via OIDC
(`azure/login@v2`, no stored long-lived Azure secret), then runs
`prisma migrate deploy`. See `docs/DEPLOYMENT.md` for the one-time Azure
environment setup this assumes.

## Design system

Dark-mode-first, dense enterprise dashboard aesthetic in the spirit of Microsoft Defender / Azure Portal / Linear / Vercel: rounded cards, hairline borders, muted surfaces with a single accent color, Recharts for trend/comparison visuals, skeleton loaders for async content, toast notifications (sonner) for actions. Color tokens and dark/light theme variables are defined in `apps/web/app/globals.css` and consumed via Tailwind CSS variables (see `tailwind.config.ts`) — this is what Phase 2's dashboard UI builds on.
