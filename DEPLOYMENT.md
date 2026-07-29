# Deployment — GitHub + Azure

Target platform: GitHub for source control and CI/CD, Azure for hosting. Nothing here is provisioned yet — this is the Phase 10 target, each step needs an Azure subscription and account you control.

## Target architecture

```
GitHub repo ──push──▶ GitHub Actions ──build & push──▶ Azure Container Registry
                                                              │
                                        ┌─────────────────────┼─────────────────────┐
                                        ▼                     ▼                     ▼
                              Container App: web    Container App: api    Container App: mcp-server
                              (Next.js, public)      (FastAPI, internal    (Python MCP, internal
                                                       ingress only)        ingress only)
                                        │                     │                     │
                                        └─────────┬───────────┴──────────┬──────────┘
                                                   ▼                     ▼
                                     Azure Database for PostgreSQL    Azure Key Vault
                                     Flexible Server                  (secrets/API keys)
```

All three services deploy as separate Azure Container Apps inside one Container Apps Environment, so they share a virtual network and can reach each other over internal DNS without exposing the API or MCP server to the internet directly — only `web` gets external ingress.

## 1. Container registry

```bash
az group create -n rg-ai-governance-lab -l eastus
az acr create -n aigovlabacr -g rg-ai-governance-lab --sku Basic
```

## 2. Database — Azure Database for PostgreSQL Flexible Server

```bash
az postgres flexible-server create \
  -g rg-ai-governance-lab -n aigovlab-db \
  --tier Burstable --sku-name Standard_B1ms \
  --storage-size 32 --version 16
```

Copy the connection string into `DATABASE_URL` / `DIRECT_URL`. Run migrations from CI (`npx prisma migrate deploy`) rather than locally against prod.

## 3. Secrets — Azure Key Vault

```bash
az keyvault create -n aigovlab-kv -g rg-ai-governance-lab
az keyvault secret set --vault-name aigovlab-kv -n DATABASE-URL --value "<conn-string>"
az keyvault secret set --vault-name aigovlab-kv -n AUTH-SECRET --value "<generated>"
az keyvault secret set --vault-name aigovlab-kv -n AUTH-GITHUB-SECRET --value "<from-oauth-app>"
az keyvault secret set --vault-name aigovlab-kv -n OPENAI-API-KEY --value "<key>"
```

Container Apps reference these as secret-backed env vars via managed identity rather than plaintext env vars in the app definition.

## 4. Container Apps environment

```bash
az containerapp env create -n aigovlab-env -g rg-ai-governance-lab -l eastus

# api and mcp-server: internal only
az containerapp create -n aigovlab-api -g rg-ai-governance-lab \
  --environment aigovlab-env --image aigovlabacr.azurecr.io/api:latest \
  --ingress internal --target-port 8000 \
  --min-replicas 1 --max-replicas 3

az containerapp create -n aigovlab-mcp -g rg-ai-governance-lab \
  --environment aigovlab-env --image aigovlabacr.azurecr.io/mcp-server:latest \
  --ingress internal --target-port 8765 \
  --min-replicas 1 --max-replicas 2

# web: external ingress
az containerapp create -n aigovlab-web -g rg-ai-governance-lab \
  --environment aigovlab-env --image aigovlabacr.azurecr.io/web:latest \
  --ingress external --target-port 3000 \
  --min-replicas 1 --max-replicas 5
```

`NEXT_PUBLIC_API_URL` on `web` points at the api Container App's internal FQDN; `MCP_SERVER_URL` on `api` points at the mcp-server Container App's internal FQDN.

## 5. Auth — GitHub OAuth

1. GitHub → Settings → Developer settings → OAuth Apps → New OAuth App.
2. Homepage URL: the `web` Container App's external FQDN (or a custom domain mapped to it).
3. Callback URL: `https://<web-fqdn>/api/auth/callback/github`.
4. Store Client ID/Secret in Key Vault as above.

## 6. CI/CD — GitHub Actions

Each app (`apps/web`, `apps/api`, `mcp-server`) gets its own workflow, triggered on changes under its path, that: builds the image, pushes to ACR, then runs `az containerapp update` to roll out the new image. A shared workflow runs `prisma migrate deploy` against the database before the api rollout. Auth to Azure uses OIDC federated credentials (no long-lived Azure secrets stored in GitHub).

## Checklist before going live

- [ ] Rotate all secrets out of `.env.example` placeholders into Key Vault
- [ ] `AUTH_SECRET` matches between web and api
- [ ] `prisma migrate deploy` run against production database from CI, not a laptop
- [ ] `api` and `mcp-server` Container Apps have `--ingress internal` only — never external
- [ ] GitHub Actions uses OIDC federated identity to Azure, not a stored service principal secret
- [ ] Custom domain + managed TLS certificate on the `web` Container App
- [ ] Azure Monitor / Log Analytics workspace wired to the Container Apps environment
- [ ] Smoke-test GitHub OAuth login end to end against the deployed domain
