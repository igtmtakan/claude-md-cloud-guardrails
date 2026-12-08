# CLAUDE.md & SPEC.md Cloud Guardrails (AWS / GCP / Cloudflare)

Practical, copy-pasteable engineering rules and safety guardrails for AI coding agents (**Claude Code**, **Cursor**, **Windsurf**, and more) across **AWS**, **Google Cloud (GCP)**, and **Cloudflare**.

👉 **Interactive Zero-Signup Generator (100% Browser-Side, EN / JA):**
**[https://getknowhow.dev/tools/claude-md-generator](https://getknowhow.dev/tools/claude-md-generator)**

Generate `CLAUDE.md`, `docs/SPEC.md`, and `.cursorrules` tailored to your cloud platform and stack in one click—nothing is uploaded to a server.

---

## Cloud-Specific Guardrail Matrix

| Guardrail Area | AWS | Google Cloud (GCP) | Cloudflare |
|---|---|---|---|
| **IAM & Secrets** | Least-privilege IAM (no `Action: "*"` / `Resource: "*"`); use Secrets Manager / SSM | Dedicated least-privilege Service Accounts; Secret Manager & ADC; never commit JSON keys | Separate `.dev.vars` from `wrangler.toml`; never hardcode tokens or secrets |
| **Safe Deploy Preflight** | Run `cdk diff` or `terraform plan` before apply | Deploy Cloud Run with `--no-traffic`, verify health, then route traffic | Run `wrangler deploy --dry-run` and local preview checks before publishing |
| **Database Safety** | No unreviewed destructive DDL on prod RDS / DynamoDB | No direct prod Cloud SQL / Firestore writes; test migrations on staging | Test D1 migrations locally before running `--remote` |
| **Cost & Limits** | Guard NAT Gateway sprawl, Lambda recursion, CloudWatch log retention | Cap BigQuery bytes billed & Cloud Run `max-instances` | Prevent unbounded Workers subrequests or KV/R2 write loops |

---

## Starter `CLAUDE.md` Template

```markdown
# Engineering Rules (CLAUDE.md)

## 1. Source of Truth
- Read `docs/SPEC.md` before writing code.
- Keep diffs tightly scoped to the requested task; do not refactor unrelated modules.

## 2. Hard Safety Boundaries
- Never print, log, or commit secrets, `.env` files, or cloud service account keys.
- Never run destructive production commands (deletes, force pushes, unverified prod DB writes).
- Minimize new dependencies and justify any newly added package.

## 3. Cloud Preflight Rules
- AWS: Enforce least-privilege IAM and run `cdk diff` or `terraform plan` before infrastructure changes.
- GCP: Deploy Cloud Run revisions with `--no-traffic` first and verify health before routing traffic.
- Cloudflare: Verify locally and run `wrangler deploy --dry-run` before production deploys.

## 4. Definition of Done
Run and pass all checks before reporting completion:
- `npm run typecheck`
- `npm run test`
- `npm run build`
```

---

## More Free Browser-Side Developer Tools

All free, zero-signup, and client-side at **[getknowhow.dev/tools](https://getknowhow.dev/tools)**:

- 🛠 **[CLAUDE.md & SPEC.md Generator (AWS / GCP / Cloudflare)](https://getknowhow.dev/tools/claude-md-generator)**
- 🧩 **[Structured Prompt Builder (XML / JSON / Markdown)](https://getknowhow.dev/tools/prompt-builder)**
- 🔒 **[HTTP Security & Cache Headers Generator (AWS / GCP / Cloudflare / Nginx / Next.js)](https://getknowhow.dev/tools/security-headers-generator)**
- ✍️ **[SEO Heading Structure & Readability Checker](https://getknowhow.dev/tools/seo-heading-checker)**
- 🖼️ **[OGP, X Card & JSON-LD Meta Tag Generator](https://getknowhow.dev/tools/ogp-meta-generator)**

## Contributing

Issues and PRs adding tested guardrails for Terraform, Kubernetes, Azure, Go, or Python stacks are very welcome!
