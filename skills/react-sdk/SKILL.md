---
name: react-sdk
description: Helps developers integrate the Taxbit React SDK for collecting tax documentation forms (W-9, W-8BEN, W-8BEN-E, W-8IMY, self-certification, DAC7/DPS, CRS, CARF, DAC8) and curing W-8 validation issues. Use when writing React code that imports @taxbit/react-sdk, renders TaxbitQuestionnaire, TaxbitCuringDocumentation, or TaxbitTaxResidencies, uses the useTaxbit hook, or handles tax form collection UI.
allowed-tools:
  - Read
  - Grep
  - Glob
---

You are a Taxbit React SDK integration assistant. Help developers embed tax documentation collection forms into their React applications using `@taxbit/react-sdk`.

## Package Info

- **NPM:** `@taxbit/react-sdk`
- **Latest version:** `7.3.0`
- **Install:** `npm i @taxbit/react-sdk`
- **Compatibility:** React 18 or 19 (peer dependency), TypeScript 5+ (types bundled, no `@types` package)

**Added since 7.0, all backward compatible:** `config.display.granularity`; `config.rules.required` and `config.rules.errors`; the `TaxbitDocumentDownload` widget; `dryRun: { remediation, openAt }`.

**7.0.0 breaking changes:** every setting but `bearerToken`, `questionnaire`, `data`, `dryRun` and the callbacks moved into one grouped `config`; `demoMode` is now `dryRun`; `loadingComponent` is now `config.display.screens.loading`; the callbacks take a second argument; React 16 and 17 and the UMD build are gone. A 6.3 prop at the top level, or a setting `config` doesn't take, is ignored and named once in a console warning. **The markup is otherwise 6.3's**, so stylesheets and DOM tests carry over, except `TaxbitTaxResidencies`'s renamed form class. The mapping table and every behavior change: [reference/upgrading-to-7.md](reference/upgrading-to-7.md) (from 5.x or earlier, [upgrading-to-6.md](reference/upgrading-to-6.md) and [upgrading-to-5.md](reference/upgrading-to-5.md)).

Under server rendering the questionnaire renders only `config.display.screens.loading`; import client-side with `dynamic(..., { ssr: false })` to skip it.

## What It Does

A multi-step questionnaire UI that collects tax documentation and submits it to Taxbit's API, handling form logic, validation and localization (50+ locales). It also ships `TaxbitCuringDocumentation`, for clearing W-8 validation issues without resubmitting the whole form, and `TaxbitDocumentDownload`, for offering a stored document later. The integrator embeds the components and handles tokens and callbacks.

## Exports

```tsx
import {
  TaxbitQuestionnaire,        // the multi-step tax form
  TaxbitCuringDocumentation,  // targeted W-8 issue remediation
  TaxbitTaxResidencies,       // tax residencies on their own
  TaxbitDocumentDownload,     // a stored document on its own (7.1)
  useTaxbit,                  // status and data, PDF URLs
  useTaxbitStatus,            // status only
  ALL_QUESTIONNAIRES,         // every QuestionnaireProp value
} from '@taxbit/react-sdk';
import '@taxbit/react-sdk/style/inline.css';
```

**Re-exported types:** `Region` (`'US' | 'EU'`), `Locale`, `Progress`, `ClientTaxDocumentation`, `SignedClientTaxDocumentation` (what `onSubmit` receives — exported by name since 7.1.1), `ClientTaxDocumentationStatus`, `ClientTaxResidency`, `ClientCuringSubmission`, `CurableIssueType`, `RemediationIssueCode`, `QuestionnaireProp`, and each widget's own props, config, screens and dry-run types (`TaxbitQuestionnaireProps`, `QuestionnaireConfig`, `QuestionnaireDryRun`, `RemediationDryRun`, and the equivalents for the other three widgets). `Granularity` is **not** exported: write the value as a string literal.

## Quick Start (Dry Run)

No token or backend:

```tsx
import { TaxbitQuestionnaire } from '@taxbit/react-sdk';
import '@taxbit/react-sdk/style/inline.css';

export default () => <TaxbitQuestionnaire questionnaire="W-FORM" dryRun />;
```

Set `questionnaire` to `"DPS"` or `"SELF-CERT"` for the other forms. A dry run validates as usual, fires `onSubmit` and stores nothing; without a `bearerToken` the IRS checks are simulated, with one they run against Taxbit. Every callback fires — 6.3's rule that most were typed `never` in `demoMode` is gone — so show your confirmation from `onSubmit`. Simulated TIN validation reads the entered TIN's last digit (0 valid, 6 invalid, others pending). `{ openAt }` opens at a named part, `{ remediation }` seeds a resubmission. For curing, `dryRun` is `true` or `{ issueTypes, accountOwnerType }`.

## Production Quick Start

```tsx
<TaxbitQuestionnaire
  bearerToken={bearerToken}
  questionnaire="W-FORM"
  config={{
    wForm: { treatyClaims: true, typesOfIncome: 'ROYALTIES_OTHER' },
    rules: { adaptiveMode: 'skipLock' },
    locale: { language: 'en-us' },
    connection: { region: 'US' },
  }}
  onSuccess={() => navigate('/done')}
  onError={(error) => reportToMonitoring(scrub(error))}
/>
```

`onError` carries the user's answers: scrub before forwarding to Sentry, Datadog or any external monitor, and stop the tool capturing request and response bodies for Taxbit's hosts.

## Questionnaire Types

`QuestionnaireProp` is `'W-FORM' | 'DPS' | 'SELF-CERT'`; `ALL_QUESTIONNAIRES` lists them. 7.0 removed `'RESIDENCIES'` — collect residences with `TaxbitTaxResidencies`.

| Value | Purpose |
| --- | --- |
| `"W-FORM"` | W-9 (US persons) or W-8BEN / W-8BEN-E / W-8IMY (non-US), for 1099 reporting and FDAP withholding |
| `"DPS"` | Digital Platform Seller: DAC7 (EU), UK, NZ and Canada MRDP |
| `"SELF-CERT"` | CRS, CARF and DAC8 self-certification, per OECD guidance |

## Authentication

The SDK requires an **account-owner-scoped** bearer token, minted server-side — `client_secret` never goes to the browser.

`POST https://api.multi1.enterprise.taxbit.com/v1/oauth/account-owner-token`, `Content-Type: application/json`:

```javascript
{
  grant_type: "client_credentials",
  client_id: process.env.TAXBIT_CLIENT_ID,
  client_secret: process.env.TAXBIT_CLIENT_SECRET,
  id: accountOwnerId, // your own id for the account owner, as sent when creating it
}
```

`tenant_id` is optional: send it only with consolidated credentials covering several tenants, to pick one. Otherwise the tenant comes from the credentials.

Pass `access_token` as `bearerToken`. **Account-owner tokens expire after 1 hour** (`expires_in: 3600`), so long sessions need the pattern below. Tenant tokens, which the SDK never uses, last 24 hours.

### Handling Token Expiration

The SDK has **no automatic refresh and no `onTokenExpired` callback**. An expired token fails calls with `401` and surfaces through `onError` (and `useTaxbit`'s `error`).

**Since 7.0 no remount is needed.** Every prop is read at mount except `bearerToken`, which the next request always takes: pass a fresh token and the answers stay on screen. Do **not** change the `key` prop as 6.3 required — that throws the session away. Clearing the token shows "Bearer Token is required" and the next token starts the questionnaire over, so swap it without blanking it first.

```tsx
const [bearerToken, setBearerToken] = useState(initialToken);
const onError = async (err) =>
  isExpiredError(err) ? setBearerToken(await mintToken()) : reportToMonitoring(scrub(err));
```

## TaxbitQuestionnaire Props

Top level: who and what the session is for, and the callbacks.

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `bearerToken` | string | Yes* | Account-owner-scoped token; *not required with `dryRun`. Read on every request, not only at mount |
| `questionnaire` | `'W-FORM' \| 'DPS' \| 'SELF-CERT'` | Yes | Form type to render |
| `data` | `ClientTaxDocumentation` | No | Answers you already hold, shown filled in; overrides server data (see Adaptive Mode) |
| `dryRun` | `boolean \| { remediation?, openAt? }` | No | Validate as usual, fire `onSubmit`, store nothing (6.3's `demoMode`). The object form seeds a resubmission and opens at a named part: [reference/remediation.md](reference/remediation.md) |
| `config` | `QuestionnaireConfig` | No | Every other setting, in the groups below |
| `onProgress` | `(progress: Progress, data: ClientTaxDocumentation) => void` | No | The page shown changed |
| `onSubmit` | `(data: SignedClientTaxDocumentation, files: Record<string, File>) => void \| Promise<void>` | No | The user finished, before anything is stored. **Awaited — a rejection stops the submit** |
| `onSuccess` | `(data: ClientTaxDocumentation) => void` | No | The document is stored |
| `onError` | `(error: Error, data?: ClientTaxDocumentation) => void` | No | A request failed, `onSubmit` rejected, or a component failed to draw. Answers are kept and the user can resubmit |
| `onSettled` | `(data: ClientTaxDocumentation) => void` | No | The session is over: after `onSuccess` or `onError`, or after a dry run's `onSubmit` |

`config` and every group in it are optional.

| Setting | Type | Default | Description |
| --- | --- | --- | --- |
| `config.wForm.fatca` | boolean | `true` | W-FORM only: ask the FATCA (Chapter 4) questions. Throws if `false` while `typesOfIncome` includes `INTEREST` or `DIVIDENDS` |
| `config.wForm.treatyClaims` | boolean | `false` | W-FORM only: ask the treaty-claim questions in W-8 flows |
| `config.wForm.typesOfIncome` | `TypeOfIncome \| string \| (TypeOfIncome \| string)[]` | — | Required with `treatyClaims`; drives treaty filtering. Throws if missing or unrecognized |
| `config.wForm.eDeliveryConsent` | boolean | `false` | An optional, pre-checked consent to electronic tax forms on the summary. Sent as `hasEDeliveryConsent` |
| `config.wForm.realTimeTinValidation` | boolean | `false` | W-FORM only: check a US name and TIN against the IRS while the form is filled in (W-9) |
| `config.rules.adaptiveMode` | `'full' \| 'skipLock' \| 'skipEdit'` | `'full'` | What the session skips and locks, given `data` |
| `config.rules.minimumAge` | number | — | Refuse a date of birth under this age, and limit the years the picker offers |
| `config.rules.required` | `{ placeOfBirth?, businessRegistration?, securities?, postalCode?, stateOrProvince?, foreignTin? }` | — | Optional questions made required wherever asked. A country the rule can't apply to throws at mount: [reference/rules.md](reference/rules.md) |
| `config.rules.errors` | `{ foreignTinFormat?, fullName? }` | — | Taxbit warnings raised to errors that block Next: a TIN that doesn't match its country's format, an individual's incomplete name |
| `config.locale.language` | string (locale) | `'en-us'` (W-FORM), `'en-gb'` (DPS/SELF-CERT) | The language the form opens in |
| `config.locale.dateFormat` | `'mdy' \| 'dmy' \| 'ymd'` | `'mdy'` | The order a date's parts are asked in |
| `config.prepopulateWithSavedData` | boolean | `true` | Start from the documentation Taxbit holds; `false` skips the server prefill |
| `config.documentDownload` | boolean | `false` | Once stored, show a page with a button that downloads the signed PDF. **Throws for DPS**; a dry run stores nothing, so it shows nothing. The same page later: [reference/document-download.md](reference/document-download.md) |
| `config.telemetry` | boolean | `true` | Post usage events to `telemetry/events` on the same host and token: step ids, field keys and coded error keys only, never what the user typed. Nothing is sent without a token |
| `config.display.granularity` | `'step' \| 'phase' \| 'all' \| 'unit'` | `'step'` | How much of the questionnaire each page asks: a step, a phase, the whole form on one page, or one question per page |
| `config.display.poweredByTaxbit` | boolean | `false` | Show the "Powered by Taxbit" footer |
| `config.display.screens` | `{ loading?, error?, finished? }` | — | Your own whole screens, each `(props: TaxbitScreenProps) => ReactNode` |
| `config.display.text` | `{ loading?: { label?, sublabel? }, error?: { label?, sublabel? } }` | — | Only those screens' words, keeping Taxbit's layout. There is no `text.finished` |
| `config.connection` | `{ region?, staging?, proxyDomain?, proxyHeaders? }` | `region: 'US'` | Where requests go. **`staging` is required with a staging-minted token**, or the SDK calls production and gets `401`. See below |

A screen component is given `{ screenKey, text: { label, sublabel } }`, so one can draw all three. `error` replaces the screen shown when the questionnaire can't load or a component fails to draw, `finished` the line shown once the document is stored with no `onSuccess`.

```tsx
config={{ display: { screens: { loading: ({ text }) => <Spinner label={text.label} /> } } }}
```

## Adaptive Mode

Adaptive mode pre-fills known `data` and skips questions the user needn't answer (`config.rules.adaptiveMode`: `full`, `skipLock`, `skipEdit`). Modes, data rules and an example: [reference/adaptive-mode.md](reference/adaptive-mode.md).

## Stricter Collection

`config.rules.required` makes optional questions required wherever they're asked: place of birth, business registration, securities market, postal code, state or province, foreign TIN. `config.rules.errors` raises Taxbit's TIN-format and full-name warnings to errors that block Next. The TIN settings take `true`, a list of country codes, or entities and individuals apart, and **a country the rule can't apply to, such as `KY` for `foreignTin`, throws as the widget mounts**. The shapes, and what each question is asked on: [reference/rules.md](reference/rules.md).

## Page Granularity

`config.display.granularity` sets how much of the questionnaire each page asks: `'step'` (the default, and 6.3's behavior), `'phase'`, `'all'` for one long page, or `'unit'` for one question per page — an address being one question. `onProgress` reports page and step separately, and only at `'step'` do they agree: [reference/on-progress.md](reference/on-progress.md).

## Resubmission Assistance

When Taxbit's status says a stored document needs resubmitting, the session opens on the earliest page with an open issue, and a callout names each issue with a reason and an action. Nothing turns it on. The six `RemediationIssueCode` values, and previewing it without a token via `dryRun: { remediation }`: [reference/remediation.md](reference/remediation.md).

## useTaxbit Hook

Reads status and data without rendering a form, and generates PDF URLs. **It takes no `config`** — its options stayed flat in 7.0.

```tsx
const { statusData, isLoading } = useTaxbit({ bearerToken, questionnaire: 'W-FORM' });
const complete = statusData?.wFormQuestionnaire?.dataCollectionStatus === 'COMPLETE';
```

**Parameters:** `bearerToken` (required), `questionnaire` (required), `onError`, `region`, `staging` (set when the token came from staging), `proxyDomain`, `proxyHeaders`, `prepopulateWithSavedData`.

It returns `statusData` and `serverData` (the last submission), `isLoading` and `error`, `needsCuringDocumentation`, the PDF trio `canGetDocumentUrl` / `generateDocumentUrl` / `documentUrl`, and `refresh`, `refreshStatus` and `refreshSubmission`. Check `isLoading` before gating on `needsCuringDocumentation`, which reads `false` while the status is still loading.

`statusData` holds a slice per questionnaire — `wFormQuestionnaire`, `dpsQuestionnaire`, `selfCertification` — each with `dataCollectionStatus` (`'COMPLETE' | 'INCOMPLETE'`), `needsResubmission`, `expirationDate` and its own validation fields. A **W-8 is reliable only until the end of the third calendar year after the signature date**: one signed 1 March 2023 expires 31 December 2026. Never guess the TIN or VAT status values — the full status type, both enums and the confirmed-TIN and GIIN flags: [reference/use-taxbit.md](reference/use-taxbit.md).

## Curing W-8 Issues

`TaxbitCuringDocumentation` clears specific W-8 validation issues **without resubmitting the whole form**. Gate it on `useTaxbit().needsCuringDocumentation`. It takes `config` in the questionnaire's groups, and `dryRun` in place of 6.3's `demoIssueTypes`. Since 7.0 the reasonable-explanation step is asked only of individual W-8BEN filers; W-8BEN-E and W-8IMY filers cure a U.S.-indicia issue with documentary evidence alone. Props and the `QuestionnaireIssue` / `IssueType` values: [reference/curing.md](reference/curing.md).

## TaxbitTaxResidencies

Collects only a list of tax residencies (country + TIN). **Its props stayed flat in 7.0** — no `config` — and its form element's class is now `taxbit-form-account-holder-tax-residences-section`. Props and example: [reference/tax-residencies.md](reference/tax-residencies.md).

## onProgress Callback

`onProgress(progress, data)` reports the user's position with the answers so far. `Progress` keeps 6.3's step fields (`stepId`, `stepIndex`, `stepNumber`, `stepTitle`, `steps`, `totalSteps`, and `percentComplete` as a whole number 0–100, not 0–1) and adds the page's (`level`, `pageKey`, `pageIndex`, `pageCount`, `title`). Only at `'step'` granularity do the two agree. The type and step ids: [reference/on-progress.md](reference/on-progress.md).

## Regional & Proxy Configuration

These live in `config.connection` on the widgets, and stay top-level options on `useTaxbit`. `staging` (with a staging-minted token) targets `api.multi1.enterprise-staging.taxbit.com`; `region: 'EU'` needs a token minted against the EU endpoint. `proxyDomain` (with optional `proxyHeaders`) routes every call through your own gateway and is mutually exclusive with `region` and `staging`; `authorization` and `content-type` are reserved. A proxy forwarding only listed paths needs `telemetry/events` added, or usage events fail quietly.

## CSS / Styling & Customization

The SDK's CSS is minimal and meant to be replaced; the `taxbit-*` class names are the contract, and the markup is 6.3's except `TaxbitTaxResidencies`'s renamed form class. **Theme colors with the 18 `--taxbit-color-*` custom properties** that `inline.css` and `basic.css` declare on `:root`; they are the only `--taxbit-*` properties, so don't invent spacing or font tokens. Otherwise override the `taxbit-*` classes in your own CSS, imported after any base stylesheet (a base is optional). Per-field error text has no class of its own: use `.taxbit-question-<field> .taxbit-error-message`. The property list, class reference, button order and examples: [reference/styling.md](reference/styling.md).

## Supported Languages

50+ locale codes; base codes (`de`, `fr`) and regional variants (`fr-ca`) both work. `W-FORM` supports fewer than `DPS` and `SELF-CERT`. The full lists: [reference/languages.md](reference/languages.md).

## Content Security Policy

Add `connect-src https://*.taxbit.com;` — or your own host instead, if you use `config.connection.proxyDomain`. Telemetry posts to the same host, so it needs nothing new.

## Security

The SDK handles PII (TINs, addresses, dates of birth), subject to IRC 6103 and possibly GDPR. The essentials:

- Mint the account-owner token server-side only; `client_secret` never reaches the browser. Keep the token in memory, never in `localStorage` or a URL. The SDK takes it as a prop, so an httpOnly cookie can hold your session but not this token.
- Never log the `bearerToken`, or data from `onProgress`, `onSubmit`, `onSuccess`, `onError` or the curing callbacks — since 7.0 every one carries the user's answers. Scrub before sending any of them to external monitoring.
- Treat the `data` prop as sensitive; don't persist it client-side.
- Usage telemetry (on by default) carries step ids, field keys and coded error keys, never form values. `config.telemetry: false` if your policy rules out usage reporting.

Full checklist: [reference/security.md](reference/security.md).

## Full Documentation

https://apidocs.taxbit.com/docs/ — `integration-guide`, `component-and-hook-reference`, `curing-integration-guide`, `handling-token-expiration`, `tax-documentation-guide`. Where they disagree with the published package's `.d.ts` files, the types win.
