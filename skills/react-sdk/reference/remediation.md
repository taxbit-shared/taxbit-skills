# Resubmission Assistance

When Taxbit's status says a stored document needs resubmitting, the questionnaire helps the user fix it instead of making them find the problem: the session opens on the earliest page where an open issue applies, and a callout on that page names each issue with a reason and an action.

Nothing turns this on. The SDK reads `needs_resubmission` and the open issue codes from the status endpoint as it loads, for the questionnaire it is rendering, and shows what it finds. A session with no open issues opens on the first page as usual.

## Issue codes

`RemediationIssueCode` is exported from `@taxbit/react-sdk`:

| Code | What the user is asked to fix | Callout |
| --- | --- | --- |
| `US_PERMANENT_ADDRESS` | A W-8 permanent address in the United States. Re-selecting US on the country field is refused | Yes |
| `GIIN_APPLIED_FOR_EXPIRED` | A GIIN recorded as "applied for" that has run out of time | Yes |
| `EXPIRED_FORM` | A W-8 past its expiration. The reason names the date in the active locale's long form | Yes |
| `CHANGE_IN_CIRCUMSTANCES` | Something on file no longer matches the account holder | Yes |
| `PO_BOX_PERMANENT_ADDRESS` | A permanent address that reads as a P.O. box | No — routing only |
| `CARE_OF_PERMANENT_ADDRESS` | A permanent address that reads as care-of | No — routing only |

The last two carry no callout. They land the user on the contact information step, where the regular-flow "This address is correct" checkbox already handles a non-physical address: a user whose registered address really is a P.O. box ticks it and moves on, and the tick arrives in the submission as `addressIsCorrect` on the account holder or regarded owner. The tick clears on any street or country edit, so an edit after confirming has to be re-confirmed.

## Previewing it in a dry run

A dry run has no status endpoint to read, so seed the picture with `dryRun.remediation`:

```tsx
<TaxbitQuestionnaire
  questionnaire="W-FORM"
  dryRun={{
    remediation: {
      issueTypes: ['EXPIRED_FORM', 'US_PERMANENT_ADDRESS'],
      expirationDate: '2026-12-31T00:00:00.000Z',
    },
  }}
/>
```

| Field | Type | Description |
| --- | --- | --- |
| `issueTypes` | `RemediationIssueCode[]` | The open issues to seed, in place of Taxbit's status |
| `needsResubmission` | boolean | The `needs_resubmission` flag. Defaults to `true` when any code is listed |
| `expirationDate` | string | The stored W-Form's expiration, an ISO 8601 timestamp — the shape `new Date(...).toISOString()` returns. `EXPIRED_FORM`'s reason formats it in the active locale's long form |

`remediation` is read only in a dry run. In 7.0 it was a top-level `config.remediation`; from 7.1 it lives under `dryRun`.

## Opening at a part of the form

`dryRun.openAt` opens a dry run at a named part instead of its first page, which is how you reach a late page without answering your way to it:

```tsx
<TaxbitQuestionnaire questionnaire="W-FORM" dryRun={{ openAt: 'treatyClaims' }} />
```

`OpenAt` is one of:

`'classification'`, `'contactInformation'`, `'additionalInformation'`, `'taxInformation'`, `'controllingPersons'`, `'controllingPerson1'` … `'controllingPerson5'`, `'substantialUsOwners'`, `'regardedOwner'`, `'exemptions'`, `'treatyClaims'`, `'certifications'`, `'review'`.

`'controllingPersons'` opens at the list; `'controllingPerson1'` through `'controllingPerson5'` open on that person's own page (added in 7.3). A part this session doesn't ask opens where the session would have opened without it.

It opens on an **earlier** page if that page has an error, with its errors showing, so a part that can't be reached with the answers given isn't skipped past silently. Back reaches the pages before the opening one. The value is recorded in the signed document's `config`.
