# Upgrading to 7.0.0

7.0.0 moves every setting into one grouped `config` object and drops React 16/17 and the UMD build. **The rendered markup is otherwise the same as 6.3** — the same elements, class names and attributes — so stylesheets and DOM tests carry over. The one exception is `TaxbitTaxResidencies`'s form class, renamed from `taxbit-form-standalone-residencies` to `taxbit-form-account-holder-tax-residences-section`. What breaks is the props you pass, how you load the package, and a handful of behaviors.

## Breaking changes

### React 18 or 19

React 16 and 17 are no longer supported.

### Props move into `config`

`bearerToken`, `questionnaire`, `data`, `dryRun` and the callbacks stay at the top level. Everything else moves:

| 6.3 prop | 7.0 |
| --- | --- |
| `fatca`, `treatyClaims`, `typesOfIncome`, `eDeliveryConsent`, `realTimeTinValidation` | `config.wForm.<setting>` |
| `adaptiveMode` | `config.rules.adaptiveMode` |
| `language`, `dateFormat` | `config.locale.<setting>` |
| `prepopulateWithSavedData`, `telemetry` | `config.<setting>` |
| `poweredByTaxbit` | `config.display.poweredByTaxbit` |
| `loadingComponent` | `config.display.screens.loading` |
| `region`, `proxyDomain`, `proxyHeaders`, `staging` | `config.connection.<setting>` |
| `demoMode` | `dryRun` (top level) |

A 6.3 prop left at the top level is ignored, and so is a setting `config` doesn't take. The console names each one once as the questionnaire mounts, with where it goes, so a half-migrated integration tells you what it missed instead of failing silently.

```tsx
// 6.3
<TaxbitQuestionnaire
  bearerToken={token}
  questionnaire="W-FORM"
  adaptiveMode="skipLock"
  treatyClaims
  typesOfIncome="ROYALTIES_OTHER"
  language="en-us"
  staging
/>

// 7.0
<TaxbitQuestionnaire
  bearerToken={token}
  questionnaire="W-FORM"
  config={{
    rules: { adaptiveMode: 'skipLock' },
    wForm: { treatyClaims: true, typesOfIncome: 'ROYALTIES_OTHER' },
    locale: { language: 'en-us' },
    connection: { staging: true },
  }}
/>
```

`useTaxbit` and `TaxbitTaxResidencies` keep their flat options — only the two widgets take `config`.

### `demoMode` is `dryRun`

Without a `bearerToken` the IRS checks are simulated, as `demoMode` did. **With** a token, a dry run checks against Taxbit and stores nothing — that combination is new. 6.3's rule that `onSuccess`, `onError`, `onSettled`, `loadingComponent`, `bearerToken`, `region`, `staging` and the proxy props were typed `never` in demo mode is gone: every callback works in a dry run.

### `questionnaire` loses `'RESIDENCIES'`

`QuestionnaireProp` is `'W-FORM' | 'DPS' | 'SELF-CERT'`. Collect residences with `TaxbitTaxResidencies`.

### Callbacks take a second argument

- `onProgress(progress, data)` — the answers so far. `Progress` keeps 6.3's step fields and adds the page's (`level`, `pageKey`, `pageIndex`, `pageCount`, `title`). `stepTitle` is now the step's heading **as the page shows it**, which differs from 6.3's on steps whose heading follows the answers, such as the certifications.
- `onSubmit(data, files)` — the signed document and any uploaded files, before anything is stored. It is **awaited, and a rejection stops the submit**.
- `onError(error, data?)` — the answers, where there are any. It is also called when a component fails to draw.

### `loadingComponent` becomes a screen

`config.display.screens.loading` takes a component given the screen's words (`{ screenKey, text: { label, sublabel } }`) in place of a node. To change only the words, pass `config.display.text.loading`.

### The UMD build is removed

`import` gets the ES build and `require` gets a CommonJS build, and both load each language's copy only when it is shown, from files beside the entry. A page that loaded `taxbit-react-sdk.umd.cjs` through a `<script>` tag or a direct path needs a bundler, or `import`/`require` of `@taxbit/react-sdk`.

### `TaxbitCuringDocumentation`

It takes `config` in the questionnaire's groups: `language` is `config.locale.language`, `poweredByTaxbit` is `config.display.poweredByTaxbit`, `loadingComponent` is `config.display.screens.loading`, and `region`, `staging`, `proxyDomain` and `proxyHeaders` are in `config.connection`. `demoIssueTypes` is `dryRun: { issueTypes }`, and `dryRun: { accountOwnerType }` picks which W-8 a dry run cures. `onSubmit` is called in every session, with the curing documentation and the file, before anything is stored; a rejection stops the submit. `onError` also receives the curing documentation once there is some. The curing widget sends no telemetry.

### `TaxbitTaxResidencies`'s form class

`taxbit-form-account-holder-tax-residences-section` in place of `taxbit-form-standalone-residencies`. Its props and its `ClientTaxResidency[]` are unchanged, and its page matches 6.3's except for that class and Submit, which stays enabled before a residence is entered and says one is needed when pressed.

## What's new

- **`config.documentDownload: true`** shows a page once the questionnaire is stored, laid out like the questionnaire's pages, with a button that downloads the PDF of the document the user signed. It throws for DPS, which has no document, and a dry run, which stores nothing, doesn't show it.
- **Custom screens.** `config.display.screens.error` replaces the screen shown when the questionnaire can't load or a component fails to draw, and `.finished` the line shown once the document is stored when there's no `onSuccess`. `config.display.text.error` (`{ label, sublabel }`) changes only the error screen's words. One component can draw every screen: its `screenKey` names the one drawn.
- **`config.rules.minimumAge`** refuses a date of birth under that age ("Must be 21 or older") on the account holder, a regarded owner and each controlling person, and limits the birth years the picker offers. A date of birth in `data` whose year the picker doesn't offer — under the minimum age, or in the future — opens with the year blank for the user to pick.
- **Confirmed TIN and GIIN.** The document carries `usTinIsValid` and `giinIsValid` on the account holder or regarded owner, `true` when the user confirmed a U.S. TIN or GIIN the IRS check couldn't match. Passing it back as `data` keeps the confirmation.
- **A new `bearerToken` mid-session** is used from the next request, and the user's answers stay. Clearing the token shows "Bearer Token is required" again, and the next token starts the questionnaire over. **Stop remounting with `key` to refresh a token.**

## Behavior changes to check

- A Passive NFFE's answer to "Does this Passive NFFE have substantial U.S. owners?" is in the submission as `passiveNffeUsSubstantialOwner` on the account holder, or on the regarded owner when that is the Passive NFFE. It was left out before, and only the `substantialUsOwners` list showed the answer.
- On a Self-Certification, city and country of birth are both answered or both left blank. Answering one makes the other required, including when it comes from `data`.
- Under `config.rules.adaptiveMode` `skipEdit` or `skipLock`, a disregarded entity (a W-9 single-member LLC without the election, or a disregarded entity on a W-9 or W-8) is asked every question, as under `full`. A DPS entity's business registration from `data` is skipped and shown on the review, like the other answers `data` covers; 6.3 asked it on the form.
- Under `skipLock`, a W-8 or Self-Certification shows the permanent address on file read-only beside the mailing address question when Edit brings that question back. An answer `skipLock` holds also shows read-only beside a question in its group that comes back: the name beside the DBA name, or a U.S. TIN on file beside a missing foreign TIN.
- A W-9 or W-8 individual's name is refused when it starts with a title (Mr, Mrs, Ms or Miss). A sole proprietor's or entity's name isn't checked.
- A date of birth, or a FATCA classification's date, that isn't a date in `data` shows its format error once the user moves on, in place of an empty field.
- On the review, Edit beside a controlling person's role or ownership opens the tax information page, where they're asked. 6.3 opened the controlling person's details.
- A US ZIP and a Canadian postal code are formatted as they're typed (`62701-1234`, `K1A 0B1`) and submitted without the dash or space (`627011234`, `K1A0B1`), as a TIN already is. A TIN, ZIP+4 or postal code in `data` with its dash or space is submitted without it too.
- On the curing form, the reasonable explanation for a U.S.-indicia issue, and the signature name that goes with it, are asked only of individual W-8BEN filers. W-8BEN-E and W-8IMY filers cure the issue with documentary evidence alone.
- A tax residence's TIN is checked against updated formats for some EU countries. One that doesn't match shows the country's TIN hint.
- **The U.S. person questions read "U.S. person", "U.S. citizen" and "U.S. permanent resident" in lowercase**, where 6.3 capitalised them. A test or script matching on the English label or option text needs updating.
- Saved documents reopen with more of their answers filled in: a W-8BEN-E's FATCA category, a Passive NFFE's substantial U.S. owners question, a treaty claim at the 30% rate, and a self-certification's individual and classification questions. A saved self-certification or DPS that says neither reopens as an individual when it carries a date of birth.
- A mailing address in `data` without `mailingAddressIsDifferent` opens as a different mailing address instead of being dropped.
- An entity or intermediary prefilled from its account record starts with its account type answered.

## Styling

`basic.css`, `inline.css` and `minimal.css` change only to draw the download link (`a.taxbit-button`) as the primary button, and they add an 18th custom property, `--taxbit-color-field` (`#ffffff`), so an input or select's placeholder keeps its contrast. The download page adds `.taxbit-form-document-download`, and `.taxbit-callout` / `.taxbit-callout-sub-label` style its callout. Styles written against 6.3 keep working; `TaxbitTaxResidencies`'s form class is the exception, noted above.

## Coming from 6.2 or earlier

6.3 added e-delivery consent, E.164 phone numbers, the `taxbit-required` class, the W-8 physical-address warning and the retry behavior, none of them breaking. Read [upgrading-to-6.md](upgrading-to-6.md#later-6x-releases) for those before this page.
