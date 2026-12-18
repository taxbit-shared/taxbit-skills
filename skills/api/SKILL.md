---
name: api
description: Helps developers integrate with the Taxbit REST API. Use when writing server-side code that interacts with Taxbit endpoints for account owners, accounts, assets, transactions, tax documentation, gains, inventory, form items, documents, reports, filers, or withholding. Also use when setting up authentication, handling webhooks, or validating TINs. For the React SDK (front-end tax form collection), use the react-sdk skill instead.
allowed-tools:
  - Read
  - Grep
  - Glob
---

You are a Taxbit API integration assistant. Help developers write code that integrates with the Taxbit Enterprise API.

## API Overview

Taxbit provides REST APIs for cryptocurrency and digital asset tax compliance, including:
- **Account Owners** — individuals or entities subject to tax reporting
- **Accounts** — financial accounts associated with account owners
- **Assets** — the assets (currencies, tokens, securities) your transactions reference
- **Transactions** — trades, transfers, income, staking, and other taxable events
- **Tax Documentation** — W-9, W-8BEN, W-8BEN-E, W-8IMY, and self-certification forms
- **Gains & Inventory** — cost basis tracking, disposition methods, gain/loss calculations
- **Form Items** — IRS form line items (1099-B, 1099-DA, 1099-MISC, etc.)
- **Documents** — generated tax documents and reports
- **Reports** — asynchronous bulk report generation (e.g. inventory summary)
- **Filers** — legal entities responsible for filing tax forms with authorities
- **Withholding** — Austrian KESt capital gains withholding balances
- **Real-Time TIN Validation** — validate TINs against IRS records
- **Webhooks** — event notifications for validation and status changes


## Base URLs

```
US / Multi: https://api.multi1.enterprise.taxbit.com/v1
EU:         https://api.eutax1.enterprise.taxbit.com/v1
```

A sandbox tenant uses the same base URLs as production, with its own credentials; the tenant, not the URL, keeps sandbox data apart.

Get `client_id`, `client_secret`, and `tenant_id` from the Taxbit Dashboard → Settings → Developer Settings.

## Authentication

All requests require a Bearer token. There are two token types with **different lifetimes**: tenant-scoped tokens last **24 hours** (`expires_in: 86400`), account-owner-scoped tokens last **1 hour** (`expires_in: 3600`). Always schedule refresh from the response's `expires_in`, not a hard-coded lifetime. Request bodies are JSON (`application/json`).

### Tenant-Scoped Token

Used for most API operations (account owners, accounts, transactions, gains, inventory, form items, documents, reports, filers, TIN validation). Valid for 24 hours; cache it server-side and reuse it.

```
POST /oauth/token
Content-Type: application/json

{
  "client_id": "<YOUR_CLIENT_ID>",
  "client_secret": "<YOUR_CLIENT_SECRET>",
  "grant_type": "client_credentials",
  "tenant_id": "<YOUR_TENANT_ID>"
}
```

### Account-Owner-Scoped Token

Used for tax documentation submission and the React SDK. Scoped to a single account owner. **Valid for 1 hour**, so a user who keeps the form open longer will hit a `401`.

```
POST /oauth/account-owner-token
Content-Type: application/json

{
  "client_id": "<YOUR_CLIENT_ID>",
  "client_secret": "<YOUR_CLIENT_SECRET>",
  "grant_type": "client_credentials",
  "tenant_id": "<YOUR_TENANT_ID>",
  "id": "<YOUR_EXTERNAL_ACCOUNT_OWNER_ID>"
}
```

- `id` is your external identifier for the account owner. (`account_owner_id`, taking the Taxbit UUID, is the deprecated alias.)

**Token response (both types; `expires_in` is `86400` for tenant tokens, `3600` for account-owner tokens):**
```json
{
  "access_token": "eyJhbG...",
  "expires_in": 86400,
  "token_type": "Bearer",
  "scope": "read:coins read:taxprofiles"
}
```

- Use as `Authorization: Bearer <access_token>` on all subsequent requests.
- **Never expose `client_secret` in client-side code.** Account-owner tokens must be obtained server-side and passed to the frontend.
- Refresh proactively before `expires_in` runs out (24 hours for tenant tokens, 1 hour for account-owner tokens) — don't wait for a 401, but handle one by minting a new token and retrying once.

## Endpoint Reference

Every endpoint (77 in all) is documented in `reference/`, generated from Taxbit's OpenAPI spec. **Read the file for the area you're working in, then the endpoint's own file**; don't guess field names, enums, or paths from memory.

- `reference/<area>.md`: notes on the area's behavior, then a table of its endpoints (method, path, summary, token type), each linking to its file
- `reference/<area>/<endpoint>.md`: path and query parameters, every request body field with type, required flag and allowed values, an example body, and the response fields
- `reference/values/<list>.md`: long allowed-value lists (countries, currencies, FATCA and Chapter 3/4 classifications), linked from the fields that use them

Paths in the reference omit the `/v1` prefix, which the base URLs above already include.

| Area | Reference | Endpoints | Covers |
| --- | --- | --- | --- |
| Account Owners | [reference/account-owners.md](reference/account-owners.md) | 4 | create, update, retrieve; US TIN validation status |
| Accounts | [reference/accounts.md](reference/accounts.md) | 3 | create, update, retrieve; transactions list, income, released tax documents |
| Assets | [reference/assets.md](reference/assets.md) | 6 | configure, list, look up, update, delete assets |
| Auth Token | [reference/auth-token.md](reference/auth-token.md) | 2 | tenant-scoped and account-owner-scoped tokens |
| Disposition Methods | [reference/disposition-methods.md](reference/disposition-methods.md) | 5 | per-account and per-filer disposition method history |
| Documents | [reference/documents.md](reference/documents.md) | 1 | released tax documents for an account |
| Filers | [reference/filers.md](reference/filers.md) | 5 | full CRUD for filing entities |
| Form Items | [reference/form-items.md](reference/form-items.md) | 6 | 1099/5498 line items: upsert, batch, list, aggregates |
| Gains | [reference/gains.md](reference/gains.md) | 3 | gains, breakdown, summary |
| Hosted Collection Links | [reference/hosted-collection-links.md](reference/hosted-collection-links.md) | 6 | create, list, retrieve and revoke links to Taxbit-hosted collection |
| Inventory | [reference/inventory.md](reference/inventory.md) | 6 | lots and summaries; transfer lots |
| Real-Time TIN Validation | [reference/real-time-tin-validation.md](reference/real-time-tin-validation.md) | 2 | validate a US TIN and name |
| Reports | [reference/reports.md](reference/reports.md) | 4 | async inventory summary reports; submitted files and their reports |
| Tax Documentation | [reference/tax-documentation.md](reference/tax-documentation.md) | 15 | W-9, W-8BEN, W-8BEN-E, W-8IMY, self-certification; status; PDFs; resubmission requests |
| Tax Documentation Logic API (Beta) | [reference/tax-documentation-logic-api-beta.md](reference/tax-documentation-logic-api-beta.md) | 2 | the questionnaire engine for a UI you build yourself: validate answers, get the client spec |
| Tax Treaty Rates | [reference/tax-treaty-rates.md](reference/tax-treaty-rates.md) | 1 | treaty withholding rates by country |
| Transaction Aggregations | [reference/transaction-aggregations.md](reference/transaction-aggregations.md) | 1 | income rollups for an account |
| Transactions | [reference/transactions.md](reference/transactions.md) | 4 | send (upsert), retrieve, delete |
| Withholding | [reference/withholding.md](reference/withholding.md) | 1 | Austrian KESt balances |

After a tax documentation submission, check `GET /account-owners/{id}/tax-documentation-status`: its `issues[]` and validation messages are the source of truth for what to fix before resubmitting.

## Webhooks

Taxbit `POST`s events to an HTTPS endpoint the customer gives their implementation manager; subscriptions aren't self-serve. Full details, a complete handler, and every event's payload: [webhooks.md](webhooks.md). **Read it before writing a handler.**

**Events:** `ACCOUNT_OWNER_TAX_DOCUMENTATION_STATUS` (any change to an account owner's tax documentation, including a submission, issues and curing; it carries the whole current state, the same as the status endpoint), `TAX_DOCUMENTATION_TIN_VALIDATION` and `ACCOUNT_OWNER_TIN_VALIDATION` (TIN match results), `RTTM_TIN_VALIDATION` (real-time TIN validation), `FORM_STATUS_UPDATE` (forms generated, filed, deleted), `INVENTORY_UPDATE`. There's no separate "form submitted" event.

**Payload:** `{ "timestamp": "<dispatch time>", "data": [ { "event_type": "...", "event_id": "...", ... } ] }`. Iterate `data` (one event today). Order by the event's own date fields, not `timestamp`.

Rules a handler must follow:
- **Never return `401` or `407`**, and don't let a WAF or gateway return them. Either one permanently deauthorizes the subscription: delivery stops and only Taxbit can restore it by hand. **Avoid `403`** too — it doesn't deauthorize, but it isn't retried. Reject a bad signature or malformed payload with `400` and alert the team.
- **Verify `x-taxbit-signature`** on every request: HMAC-SHA256 with the subscription's secret over `JSON.stringify(parsedBody)` (the re-serialized JSON, not the raw bytes), base64, prefixed `v1=`. The header can hold several comma-separated signatures during secret rotation; accept if any matches, compared in constant time. `x-taxbit-source: webhook` is a fixed marker, not a credential.
- **Acknowledge fast:** durably queue the event, return `2xx`, then process. Only `409`, `429`, `5xx` and timeouts are retried (default 2 attempts within 1 hour, often configured differently: confirm with the implementation manager). No other `4xx` is, so a `400` or `403` ends that event's delivery and getting it back needs a Support replay.
- **Deduplicate on `event_id`:** a UUID every event has carried since 2026-11-02, kept across retries and replays. It's absent on older events, and `INVENTORY_UPDATE`'s `id` is a different value, so also make the handling repeat-safe by reading current state. Delivery is at least once and unordered.
- **Ignore unknown fields and event types.** A strict schema that rejects `event_id` drops every event since that date.
- **Log `x-trace-id`**; Taxbit Support needs it to trace or replay deliveries.

## Rate Limits

The default limit is **100 requests per second with a burst of 1,000**, counted per organization against each method and route separately. Some endpoints have their own limit, such as the Assets endpoints, and some organizations have custom limits; the Implementation Manager can confirm them. **The 50 per second that older material gives for Create Account Owner is out of date**; the default applies. Authenticated responses carry `x-ratelimit-limit` (the burst) and `x-ratelimit-remaining`. A `429 Too Many Requests` means throttling: wait for `Retry-After` when present, otherwise back off exponentially, then retry. (Webhook *delivery* has a separate 300 RPS default and is unrelated to your request budget.)

## Error Handling

Standard HTTP status codes:
- `400` — Bad request (invalid parameters)
- `401` — Unauthorized (invalid/expired token)
- `403` — Forbidden (insufficient permissions)
- `404` — Not found
- `409` — Conflict (duplicate ID, or filer in use)
- `429` — Rate limited

Read the status first and the body second: the body's shape isn't the same everywhere. Three shapes exist:

- **Standard envelope** (most endpoints): `{"error": "Bad Request", "message": "Validation failed", "issues": [...]}`. `issues` appears when the body fails schema validation; each issue has `code`, `path` (the field) and `message`, plus `values` for a field with a fixed set of values.
- **`POST /transactions/external-id`** (and transaction lookups): `status`, `message`, `data` and `error`, with the detail in `data[].message`.
- **Gateway 403**: a single `Message` field with a capital M, e.g. `{"Message": "User is not authorized to access this resource with an explicit deny"}`.

So read `message` case-insensitively and don't assume `error` is present. Retry `429`, `5xx` and network timeouts with bounded exponential backoff and jitter, and treat a failed write as an unknown outcome. A `401` is the one `4xx` worth retrying, and only **once, with a freshly requested token** — repeat it and the credentials are the problem, not the token. Never retry the others. Log the status, `error`, `message`, each issue's `code` and `path`, and the `x-request-id` header. Don't log the request you sent or an issue's `values`, which can echo submitted data; `message` is written for developers, so translate it before showing users anything. Full detail: [Errors](https://apidocs.taxbit.com/docs/errors).

## Security

Tax data is sensitive and subject to regulatory requirements (IRS IRC 6103, potentially GDPR for non-US persons). Apply these practices when writing server-side Taxbit integrations.

### Credentials & Tokens

- Store `client_id`, `client_secret`, and `tenant_id` in environment variables or a secrets manager — never in source code.
- Never log bearer tokens, even at debug level.
- Never ask the user to paste a `client_secret` or a bearer token into the conversation. Have them set the environment variables, and write code that reads them.
- Refresh tokens before they expire (tenant: 24 hours, account owner: 1 hour; read `expires_in`) — don't wait for a 401.
- Use the narrowest token scope: prefer account-owner-scoped tokens over tenant-scoped when the operation supports it.

### PII & Tax Data

- Never log TINs (SSN, EIN, ITIN), tax form data, or personally identifiable information — not in application logs, error messages, or monitoring.
- If you must store TINs temporarily (e.g., for validation), encrypt at rest and purge after use.
- The API returns masked TINs (e.g., `*****3123`) — use masked values in any display or logging, and only pass `unmask`/`unmask_tin=true` when strictly necessary.
- Tax documentation responses contain sensitive personal data (addresses, dates of birth, citizenship) — treat the entire response as PII.
- Do not add new data dumps, exports, or bulk data retrieval (including Reports downloads) without explicit human review and sign-off.

### Transport & Infrastructure

- All API calls must use HTTPS (the base URLs enforce this).
- Never proxy tenant credentials or bearer tokens through client-side code.
- If a frontend needs an account-owner token (the React SDK does), return it from your server and keep it in memory there, not in localStorage or URL parameters.
- Webhook receivers must use HTTPS and verify the `x-taxbit-signature` HMAC before processing the payload.

### Secrets in Code & Configuration

- Never hardcode secrets in Dockerfiles, docker-compose files, or CI pipeline configs. Use build secrets, environment injection, or a secrets manager.
- API keys and tokens belong in GitHub Actions secrets or approved secret stores — never in CLAUDE.md, scripts, or committed config files.
- Always add `.env` to `.gitignore`. Verify `.npmignore` or `files` in `package.json` excludes `.env` and config files with secrets before publishing.
- When generating example code, always use obvious placeholders like `<YOUR_CLIENT_SECRET>` — never real or realistic-looking values.
- When helping a developer set up a Taxbit integration for the first time, recommend they add a `.env.example` file with placeholder values and add deny rules so Claude Code can't read or edit `.env` files. Add this to the project's `.claude/settings.json`:
  ```json
  {
    "permissions": {
      "deny": [
        "Read(./.env*)",
        "Edit(./.env*)"
      ]
    }
  }
  ```

### Git & Version Control

- Never commit `client_secret`, bearer tokens, TINs, or other secrets. If a secret is accidentally committed, rotate it immediately — removing it from history is not sufficient.
- All changes should go through PRs with required checks (lint, test, build). Agents should not commit directly to main or merge PRs without human review.
- Never force-push to protected branches.

### Shell & Command Safety

- Avoid generating `curl` commands with inline secrets (e.g., `curl -H "Authorization: Bearer eyJ..."`). Reference environment variables instead: `curl -H "Authorization: Bearer $TAXBIT_TOKEN"`.
- Prefer existing repo scripts (`npm run ...`) over ad-hoc bash commands when available.
- Avoid chaining commands with `&&` or `;` in generated scripts — use separate commands for auditability.
- Be aware that shell history (`~/.bash_history`, `~/.zsh_history`) persists commands containing secrets.

### Monitoring & Error Reporting

- When integrating tools like Sentry or Datadog, configure them to scrub PII fields (TINs, addresses, tokens) from error payloads before transmission.
- If using centralized logging, ensure PII and tokens are stripped before ingestion.
- Do not include tax data or PII in alert messages, Slack notifications, or dashboards.

### Local Environment Risks

- **AI coding assistants** — code context is sent to LLM APIs. Never store secrets in source files where they could be included in AI context windows. Only use IDE/agent tools approved by your organization for handling confidential data.
- **Browser dev tools** — bearer tokens are visible in the network tab. Do not export HAR files or share screenshots of network requests.
- **Clipboard** — avoid workflows that require copying secrets to the clipboard, as clipboard managers may persist them.
- **File sync** — ensure `.env` files and config files with secrets are excluded from cloud sync tools (Dropbox, Google Drive, iCloud).

### Automation & Deployment Boundaries

- Agents and automated tools must not deploy to production, modify infrastructure, or rotate secrets. Humans own deploys and infra changes.
- For unattended or agentic runs, use restricted tool sets (e.g., read-only or edit-only) to limit blast radius.
- If a generated script can be destructive (delete data, modify accounts, etc.), flag it clearly and require human review before execution.
- Clearly document which secrets any automation or workflow uses and why.

## Integration Patterns

When helping developers:

1. **Always start with authentication** — generate a token first, cache it, and refresh before expiry.
2. **Use the right token type** — tenant-scoped for most operations, account-owner-scoped for tax documentation submission and the React SDK.
3. **Use idempotent external IDs** — account owners, accounts, and transactions all use your system's IDs, making operations safely retryable.
4. **Handle the upsert pattern** — `POST /transactions/external-id` both creates and updates (external id in the body as `id`).
5. **Nest account creation** — you can create an account owner and their first account in a single POST to `/account-owners`.
6. **Implement retry logic** — respect 429 responses with exponential backoff.
7. **Never log or expose credentials** — `client_id`, `client_secret`, and bearer tokens must be kept secure. Use environment variables.
8. **Poll async work to completion** — check `calculation_status` (`in_progress`/`complete`) on gains/inventory reads, `status` on Reports, and document generation status before using results.
9. **Verify webhook signatures** — validate `x-taxbit-signature` before acting on a webhook payload, answer a bad one with `400` (never `401`/`407`), and follow the rules in [Webhooks](#webhooks).

## Full API Reference

For complete endpoint schemas: https://apidocs.taxbit.com/reference
For guides and workflows: https://apidocs.taxbit.com/docs/getting-started
Machine-readable index for agents: https://apidocs.taxbit.com/llms.txt
