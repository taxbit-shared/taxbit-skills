# Changelog

All notable changes to this project will be documented in this file.

## [Unreleased]

### Added
- **API:** the Tax Documentation Logic API (Beta): `POST /tax-documentation/validations`, the questionnaire engine for a UI you build yourself, and `GET /tax-documentation/client-spec`, the contract a client is built and checked against. The area notes carry the response shape, which the spec leaves undocumented, the request cycle, and `POST /tax-documentation/submissions`, which stores the signed document and is in no spec: its token, its body and the receipt it returns.
- **API:** Hosted Collection Links: create, batch create, list, retrieve, revoke and revoke all.
- **API:** `cost_basis_requirement` on filers, the `royalties-foreign` income subtype, `1098`, `1098_VLI`, `1099_A` and `W_2G` tax document types, and Kosovo in the nonreporting IGA country list.
- **API:** Request New Tax Documentation and Revoke Tax Documentation Request, the resubmission-request endpoints that set `needs_resubmission` on a questionnaire while the current documentation stays valid.
- **API:** the skill tells agents never to ask for a client secret or token in the conversation, and to read them from the environment instead.
- `LICENSE.md`: the skills are proprietary and licensed for use with the Taxbit platform. The install copies them into your own repository, you may modify that copy internally, and code an agent writes from them is yours.

- **React SDK:** `reference/upgrading-to-7.md`, the 6.3 → 7.0 prop mapping and every behavior change, and `reference/use-taxbit.md`, the hook's return table with the status shape and the TIN and VAT enums.
- **React SDK:** 6.3.1 and 6.3.2 in `reference/upgrading-to-6.md`: the load retries and the error that names the status, content type, URL and attempt count, the one-part-name warning, and review dates in `dateFormat` order.
- **React SDK:** `reference/rules.md`, the whole of `config.rules`: `required` (place of birth, business registration, securities, postal code, state or province, foreign TIN), `errors` (`foreignTinFormat`, `fullName`), the country-rule shape they share, and the throw a country the rule can't apply to raises at mount.
- **React SDK:** `reference/remediation.md`, resubmission assistance: the six `RemediationIssueCode` values, which two route without a callout, and `dryRun: { remediation }` and `dryRun: { openAt }` for previewing it without a token.
- **React SDK:** `reference/document-download.md`, the `TaxbitDocumentDownload` widget and how it differs from `config.documentDownload` and `generateDocumentUrl`.
- **React SDK:** `config.display.granularity` and what it does to `onProgress`'s page and step fields.

### Changed
- **API:** validations is labelled as taking an account-owner token, not the tenant token its spec implies. Both Logic API operations declare the same bearer scheme, so the generator now carries a per-operation override.
- **API:** `tenant_id` is optional on both account-owner token requests. It selects the tenant only for consolidated credentials; every other client's tenant comes from the client credentials.
- **API:** `is_tax_exempt` is deprecated on account owners. Tax treatment comes from `us_tax_classification` and `self_certification_classification`.
- **API:** `w_form_questionnaire.type` on the tax documentation status endpoints includes `W-8IMY`.
- **React SDK:** documents 7.0.0. Every setting moves into a grouped `config` object (`wForm`, `rules`, `locale`, `display`, `connection`, plus `prepopulateWithSavedData`, `documentDownload` and `telemetry`), `demoMode` is `dryRun`, `loadingComponent` is `config.display.screens.loading`, `onProgress`, `onSubmit` and `onError` take a second argument, `questionnaire` loses `'RESIDENCIES'`, and React 16 and 17 and the UMD build are gone. New: `config.documentDownload`, the `loading` / `error` / `finished` screens, `config.rules.minimumAge`, and the `usTinIsValid` and `giinIsValid` confirmations.
- **React SDK:** a fresh `bearerToken` is read on the next request, so the skill no longer tells hosts to remount with `key` after a 401 — that throws the session away.
- **React SDK:** the curing widget takes `config` and `dryRun`, and its reasonable-explanation step is asked only of individual W-8BEN filers.
- **React SDK:** styling documents the 18th custom property, `--taxbit-color-field`, the `a.taxbit-button` download link, the `taxbit-callout` classes, and `TaxbitTaxResidencies`'s renamed form class, `taxbit-form-account-holder-tax-residences-section`.
- **React SDK:** documents 7.3.0, three releases on from 7.0.0. `dryRun` is `boolean | { remediation, openAt }`, `TaxbitDocumentDownload` joins the exports, and the account-owner token request no longer sends `tenant_id` unless the credentials are consolidated.

### Fixed
- **API:** which webhook responses are retried. Only `409`, `429`, `5xx` and timeouts are; the skill said every non-`2xx` was. A `400` or a `403` ends that event's delivery, so a handler that rejects events needs Taxbit Support to replay them.
- **API:** which webhook responses deauthorize a subscription. Only `401` and `407` do. `403` doesn't, but it isn't retried either; the skill grouped all three together.
- **API:** webhook deduplication. Every event has carried an `event_id` since 2026-11-02 and that is the field to deduplicate on, so the skill no longer says to ask Taxbit Support which field to use. It's absent on older events and their replays, a strict schema that rejects it drops every event since that date, and `INVENTORY_UPDATE`'s `id` is a separate value the skill's sample mislabelled as the event id.
- **API:** the Create Account Owner rate limit of 50 per second, which is out of date. The default 100 per second applies; the Assets endpoints are the example of endpoints with their own limit.
- **React SDK:** a W-8 is reliable until the end of the third calendar year after the signature date. The skill said three years from submission.
- **React SDK:** `SignedClientTaxDocumentation` is exported by name. The skill said it was not, and told readers to build it from `ClientTaxDocumentation` instead.

## [0.6.8] - 2026-10-16

### Added
- **React SDK:** documents 6.3.0: the `eDeliveryConsent` prop and the submission's `hasEDeliveryConsent`, phone numbers in E.164 form, failed submissions that keep the answers, the `taxbit-required` row class, and the W-8 physical address warning.
- **React SDK:** the curing reference lists `collectSignatureName`.
- **API:** response tables list a field the request also has when the response describes it differently, such as the masked `tin` on account owners, the `disposition_method` an account gets when the request leaves it out, and `signature` on tax documentation.

### Fixed
- **React SDK:** the token example sends a JSON body with `id`, your own ID for the account owner. It sent a form-encoded body with the deprecated `account_owner_id`.

## [0.6.7] - 2026-10-16

### Changed
- **API:** Update an Account documents `disposition_method` in the request body. Setting it replaces the account's disposition method and recalculates its full transaction history.

## [0.6.6] - 2026-10-14

### Security
- **API, React SDK:** the `.env` deny rule the skills recommend now works: `Read(./.env*)` and `Edit(./.env*)`. The previous `Read(path:.env*)` isn't a Claude Code rule form and didn't block anything.
- **API:** error handling says to log the status, `error`, `message`, each issue's `code` and `path`, and `x-request-id`, and not the request or an issue's `values`, which can echo submitted data. It said to log the full body.
- **React SDK:** the `onError` examples log `error.message`, not the whole error object.
- **React SDK:** the adaptive mode example uses a `<TIN>` placeholder instead of a realistic-looking SSN.
- **API:** the webhook handler example answers `400` when `data` isn't an array.
- **React SDK:** the reference files no longer start with hidden HTML comments (maintainer notes), and the styling tables drop their column padding.

### Fixed
- **API, React SDK:** token storage guidance says to fetch the account-owner token from your server and keep it in memory. It offered an httpOnly cookie, which the SDK can't read because it takes the token as a prop.

## [0.6.5] - 2026-10-14

### Security
- **API, React SDK:** `allowed-tools` lists only Read, Grep and Glob. It listed Bash, Write, Edit and WebFetch too, which let shell commands, file edits and web fetches run without asking the user while a skill was active. They still work, through the normal permission prompts.

## [0.6.4] - 2026-10-14

### Fixed
- **API:** webhook signatures are computed over the re-serialized JSON payload (`JSON.stringify` of the parsed body), as the rewritten Webhooks guide says. The skill said to hash the raw request body, which can fail to match.

### Added
- **API:** `webhooks.md`, covering the rewritten Webhooks guide: setup and delivery settings (defaults are often changed per subscription), headers, the optional basic auth layer and its rotation, a complete handler with constant-time signature checks, what to return when, delivery guarantees (at least once, unordered, replay after retries run out), every event's payload, testing and troubleshooting.
- **API:** the `SKILL.md` Webhooks section now lists the rules a handler must follow: never return `401`, `403` or `407` (an auth-class response can permanently disable the subscription; reject a bad signature with `400`), acknowledge fast and process afterwards, be idempotent and order-independent, ignore unknown fields, and log `x-trace-id`. It also says which event a tax documentation submission sends (`ACCOUNT_OWNER_TAX_DOCUMENTATION_STATUS`; there's no separate submission event).

## [0.6.3] - 2026-10-12

### Changed
- **API:** endpoint reference regenerated from the spec (`35bb94d88aec`): the two new Reports endpoints, `GET /reports/submitted-files` and `GET /reports/submitted-files/{fileId}` (67 operations, up from 65); the Filer nexus fields (`nexus_country_code`, `nexus_type`), `exchange_url` and `non_resident_cnpj`; `409 Conflict` on the tax documentation submit endpoints; and smaller description fixes.

### Fixed
- **API:** error handling documents all three error shapes from the Errors page (the standard envelope with `issues`, the `POST /transactions/external-id` shape, and the gateway 403's capital-M `Message`), with retry and logging guidance. The skill showed only the envelope.
- **API:** the rate limit is 100 requests per second with a burst of 1,000, per tenant and route, with the rate-limit headers and `Retry-After`. The skill said 50, which is Create Account Owner's own limit.
- **API:** removed the staging base URL. Customers have sandbox and production tenants, and a sandbox tenant uses the production base URLs with its own credentials.

## [0.6.2] - 2026-10-12

### Changed
- **React SDK:** documented version bumped `6.0.0` → `6.2.0`. Checked against the 6.2.0 package (`CHANGELOG.md`, `README.md`, the `.d.ts` files and the bundle), not only the SDK changelog.

### Added
- **React SDK:** the `telemetry` prop on `TaxbitQuestionnaire` (6.2.0, default `true`): what the usage events carry and never carry, how to opt out, and that a proxy that forwards only listed paths needs `telemetry/events`. Covered in the props table, the proxy, CSP and security sections, and `reference/upgrading-to-6.md`.
- **React SDK:** a "Later 6.x releases" section in `reference/upgrading-to-6.md`: 6.2.0 (telemetry, VIES failures no longer block DPS submission, alphanumeric CNPJ) and 6.1.0 (22 more jurisdictions in the country pickers).
- **React SDK:** the VAT status section says a failed VIES check no longer blocks submission on 6.2.0+.

## [0.6.1] - 2026-10-01

### Fixed
- **API, React SDK:** account-owner-scoped tokens last **1 hour** (`expires_in: 3600`), not 24 hours; only tenant-scoped tokens last 24 hours. Both skills said both tokens last 24 hours, following *Accessing the API*'s general "Tokens last 24 hours". The account-owner token reference says 1 hour, confirmed against staging tokens. Refresh guidance now reads `expires_in`.
- **React SDK:** documented the `staging` prop on `TaxbitQuestionnaire` and `useTaxbit` (present since at least 5.0.0). Without it the SDK calls production, so a staging token fails with `401`.
- **React SDK:** demo mode allows only `onSubmit` and `onProgress`; the skill said callbacks "still fire", but the types make `onSuccess`, `onError`, `onSettled`, and `loadingComponent` `never` there.
- **React SDK:** `onProgress`'s `percentComplete` is documented as an integer from 0 to 100 (`Math.round(stepIndex / (steps.length - 1) * 100)`), not left ambiguous between 0–1 and 0–100.

## [0.6.0] - 2026-09-30

### Added
- **React SDK:** `reference/upgrading-to-6.md`, covering the `@taxbit/react-sdk` 6.0.0 breaking changes (stylesheets, DOM and test selectors, per-language ES build files, host-page accessibility duties) and the non-breaking additions (screen-reader support, focus on step change, server rendering, on-demand languages).

### Changed
- **React SDK:** documented version bumped `5.0.0` → `6.0.0`. The styling reference now covers the 17 `--taxbit-color-*` custom properties and their AA-contrast defaults (theme with them on 6.0.0+; class overrides still work), the primary-before-Back DOM order and `row-reverse`, `<h4>` section titles, group labels as `<div class="taxbit-label">`, the new `taxbit-required-marker` and `taxbit-section-header-title-group` classes, and `aria-disabled` on the primary action. Verified against the 6.0.0 bundles and SDK source, not only the SDK changelog.
- **React SDK:** `SKILL.md` is now core usage plus pointers (328 lines / 20 KB, down from 692 / 45 KB), within Anthropic's under-500-lines guidance and the 5,000 tokens a skill keeps after compaction. Styling and the class reference, curing, adaptive mode, `onProgress`, `TaxbitTaxResidencies`, supported languages, the 5.0.0 upgrade notes, and the full security checklist moved verbatim to `skills/react-sdk/reference/`. Each pointer keeps the key facts (for example, how to theme, and the breaking changes).

### Fixed
- **React SDK:** removed "there are no CSS custom properties", which is false for 6.0.0.
- **React SDK:** `taxbit-error-message-<field>` is an element `id` used for `aria-describedby`, not a class (true in 5.0.0 too). Per-field error styling is `.taxbit-question-<field> .taxbit-error-message`.
- **React SDK:** the `taxbit-address-*` subfield classes are documented as nonexistent (no longer "declared but unused").

## [0.5.0] - 2026-09-30

### Added
- **API:** a complete endpoint reference in `skills/api/reference/`, generated from Taxbit's OpenAPI spec: all 65 operations, one file per endpoint, with every parameter and body field (type, required, allowed values), examples, and responses. Agents open only the files a task needs.
- **API:** the six **Assets** endpoints (configure, list, look up, get, update, delete), which the skill had never covered.
- **API:** format notes for the treaty claim fields (`treaty_claim_article_paragraph`, `treaty_claim_rate_of_withholding`, `treaty_claim_has_additional_conditions`), merged into those fields wherever they appear. The docs' sample article reference ("Article 12, Paragraph 1") is rejected by the API.
- `scripts/generate-api-reference.mjs` with `--check` and tests (`node --test scripts/`).

### Changed
- **API:** `SKILL.md` is now guidance plus an index of the reference (15 KB, down from 48 KB), so each use loads far less context. Per-area behavior notes moved to `src/api-notes/` and appear at the top of each area's reference file.
- **CLAUDE.md:** the API regeneration recipe now runs the generator for the endpoint reference and reads only the guides for the guidance, instead of fetching 60+ endpoint pages.

### Fixed
- **API:** the skill's frontmatter began with four spaces, so agents didn't recognize `SKILL.md` as a skill and `taxbit:api` wasn't offered.
- **API:** self-certification `signature_capacity` values are `OFFICER`, `EXECUTOR`, `OTHER_CAPACITY` (the skill listed six values the API doesn't accept).

## [0.4.0] - 2026-09-15

### Added
- Cross-agent support via Vercel Skills CLI (`npx skills add taxbit-shared/taxbit-skills`) — works with 42 agents including Cursor, GitHub Copilot, Windsurf, and more
- Install method comparison table in README
- **React SDK:** expanded "CSS / Styling & Customization" section — full `taxbit-*` class reference (authoritative SDK class map grouped by DOM nesting: root/page chrome, sections, field rows, form controls, address composite, buttons, status/messages/badges, state modifiers), the dynamic class families (`taxbit-form-*`/`taxbit-question-*`/`taxbit-error-message-*`) documented as a kebab-case naming rule with the aria-`id` caveat, the "no CSS variables, override the classes" contract, the four bundled stylesheets (incl. the previously-undocumented `index.css`), default design tokens, a specificity note, and override examples. Emphasizes that the shipped CSS is minimal/unopinionated and meant to be replaced.
- **CLAUDE.md:** regeneration recipe for the styling section, sourced from both the package's bundled `style/*.css` (styled classes + defaults) and the SDK component source (authoritative overridable class map, incl. structural-only and dynamic classes)
- Marketplace manifest `description`, so the marketplace listing explains what it offers
- **API:** new **Withholding** section covering `GET /withholding/austria` — Austrian KESt balances, the `transaction_id` polling pattern, the nullable `transaction` completion signal, and the note that the 27.5% rate is already applied
- **API:** the **W-8IMY submission endpoint** `POST /account-owners/{id}/tax-documentation-data/w-8imy`, including `ein_type`, its distinct 26-value `fatca_classification`, and the `box_14`–`box_42` checkbox range
- **API:** the seven `gain_type` values, five of which are Austrian inventory pools
- **React SDK:** a "What Changed in 5.0.0" section covering the four breaking changes, plus the new `fatca` and `typesOfIncome` props and the `RESIDENCIES` questionnaire type
- **CLAUDE.md:** regeneration guidance that the SDK's own changelog misattributes CSS breaking changes, that `llms.txt` no longer lists changelogs, and that the utilities `.d.ts` surface is wider than the runtime exports

### Changed
- **React SDK:** documented version bumped `4.0.0` → `5.0.0`
- **API:** transaction read and write `type` vocabularies documented as separate lists, since responses return UPPERCASE values that cannot be resubmitted
- **API:** `account_type` corrected to its full 13 values, adding `US_EMPLOYER_PLAN`, `US_ANNUITY_INSURANCE`, and `US_TRUMP_ACCOUNT`
- **API:** disposition method lists split by endpoint — the history endpoints take four values, the account endpoints also take `AUSTRIA`, and `SPECID` is per-transaction only
- Renamed the plugin marketplace from `taxbit-plugins` to `taxbit-skills` for consistency with the repo name. The Claude Code install command is now `/plugin install taxbit@taxbit-skills`. Any existing users who added the marketplace under the old name must remove and re-add it: `/plugin marketplace remove taxbit-plugins` then `/plugin marketplace add git@github.com:taxbit-shared/taxbit-skills.git`.

### Removed
- **The `taxbit:utilities` skill has been removed.** `@taxbit/utilities` is an internal dependency of the React SDK rather than a supported public surface, so this package no longer documents its lookups, validators, or types. The React SDK skill now presents `ClientTaxDocumentation` and `ClientTaxResidency` as imports from `@taxbit/react-sdk`. Users who invoked `/taxbit:utilities` will no longer find it.

### Fixed
- **API:** removed the false statement that no W-8IMY submission endpoint exists. It does, at a non-standard documentation slug, which is how the error went unnoticed.
- **API:** corrected the transaction single-item paths from `/transactions/{id}` to `/transactions/external-id/{id}`
- **API:** form item aggregates accept `1099_DA` as well as `1099_B`
- **API:** documented the shape of the batch upsert's `failures[]` items, which carry `form_item` and a string `error` and no positional index
- **React SDK:** the class reference now matches the shipped bundle exactly. Removed `taxbit-progress-status`, `taxbit-input-status-footer`, and `taxbit-textarea`, which appear nowhere in the package. The four `taxbit-address-*` subfield classes are now marked as declared in SDK source but unused, so absent from every bundle through 5.0.0; address subfields are generated at runtime from the field key instead.

## [0.3.0] - 2026-07-08

### Added
- **New `taxbit:utilities` skill** covering `@taxbit/utilities` v7.1.0 — lookups (dropdown option lists), format validators, error-message helpers, tax-documentation type guards/types, treaty helpers, and camel/snake case converters (the internal `ValidationReport` builders are intentionally omitted — see CLAUDE.md)
- **React SDK:** documented the `TaxbitTaxResidencies` widget and the SDK's re-exported types (`Region`, `Locale`, `Progress`, `ClientTaxDocumentation`, `ClientTaxResidency`, `ClientTaxDocumentationStatus`), which were missing from v4 coverage

## [0.2.0] - 2026-07-08

Regenerated both skills against the current Taxbit API and React SDK v4.

### Added
- **React SDK:** `TaxbitCuringDocumentation` component and W-8 issue curing flow (curable issue types, reasonable-explanation flow, demo/region/proxy modes)
- **React SDK:** new props `prepopulateWithSavedData`, `region`, `proxyDomain`, `proxyHeaders`; new `useTaxbit` return fields (`needsCuringDocumentation`, `isLoading`, `refresh`, `refreshStatus`, `refreshSubmission`); token-expiration remount pattern
- **API:** Reports section (async `POST /reports/inventory-summary` + status/download endpoint)
- **API:** Webhooks section (event types, `x-taxbit-signature` HMAC-SHA256 verification, retries)
- **API:** full Filers CRUD (`GET`/`PATCH`/`DELETE /filers/{id}`) with Chapter 3/4 status enums; account-owner-token-scoped tax-documentation endpoint variants; expanded account-owner, account, and transaction fields/enums

### Changed
- **React SDK:** documented version bumped from `3.5.0-beta.0` to `4.0.0`; W-8IMY added to W-FORM types; expanded TIN/VAT status and locale (50+) enums
- **API:** corrected form-level enums (W-9 `tax_classification`/`tin_type`, W-8BEN-E classification & limitation-on-benefits, self-certification classification), TIN validation statuses (added `VALID_SSN_EIN_MATCH`), and transaction `type`/`subtype` enums; added EU base URL

### Removed
- **API:** Payers endpoints (removed from the Taxbit API; superseded by Filers)

## [0.1.0] - 2026-03-11

### Added
- Comprehensive API skill with full endpoint documentation for all Taxbit API resources (auth, account owners, accounts, transactions, tax documentation, gains, inventory, form items, documents, TIN validation, payers)
- React SDK skill covering TaxbitQuestionnaire, useTaxbit hook, adaptive mode, and styling
- README with installation instructions and skill overview
- CLAUDE.md with regeneration instructions and design decisions
- Marketplace manifest (`.claude-plugin/marketplace.json`) for plugin distribution
- CHANGELOG.md
