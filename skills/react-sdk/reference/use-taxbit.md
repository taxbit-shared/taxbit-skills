# useTaxbit

Reads documentation status and the last submission without rendering a form, and generates PDF download URLs. Its options stayed flat in 7.0 — the hook takes no `config` object.

**Parameters:** `bearerToken` (required), `questionnaire` (required), `onError`, `region`, `staging` (set when the token came from staging), `proxyDomain`, `proxyHeaders`, `prepopulateWithSavedData`. `useTaxbitStatus` is the status-only hook.

## Return values

| Return | Type | Description |
| --- | --- | --- |
| `statusData` | `ClientTaxDocumentationStatus \| undefined` | Documentation status for this account owner |
| `serverData` | `SignedClientTaxDocumentation \| undefined` | Last submitted data |
| `error` | `Error \| undefined` | Fetch or token error |
| `isLoading` | boolean | True while the status fetch is in flight |
| `needsCuringDocumentation` | boolean | True when the user has ≥1 `OPEN` curable W-Form issue. Derived from `statusData.wFormQuestionnaire`, so it works whichever `questionnaire` you pass |
| `canGetDocumentUrl` | boolean | True once W-Form or Self-Cert is `COMPLETE` (always false for DPS) |
| `generateDocumentUrl` | `() => void` | Triggers PDF URL generation |
| `isGeneratingDocumentUrl` | boolean | True while URL generation is in flight |
| `documentUrl` | `string \| undefined` | Temporary PDF URL; refreshed roughly every 4 minutes |
| `refresh` | `() => Promise<void>` | Re-fetch status + submission; resolves when both settle |
| `refreshStatus` | `() => Promise<void>` | Re-fetch status only |
| `refreshSubmission` | `() => Promise<void>` | Re-fetch submission only |

Check `isLoading` before gating UI on `needsCuringDocumentation`: it is `false` while `statusData` is undefined, so without the check the loading state reads as "no curing needed" and the page flashes.

## Status shape

```ts
type ClientTaxDocumentationStatus = {
  wFormQuestionnaire?: {
    dataCollectionStatus: 'COMPLETE' | 'INCOMPLETE';
    type: 'W-9' | 'W-8BEN' | 'W-8BEN-E' | 'W-8IMY';
    expirationDate?: string;
    issues?: QuestionnaireIssue[];
    needsResubmission?: boolean;
    tinStatus?: TinStatus;
    tinValidationDate?: string;
    treatyClaimStatus?: 'VALID' | 'INVALID';
  };
  dpsQuestionnaire?: {
    dataCollectionStatus: 'COMPLETE' | 'INCOMPLETE';
    expirationDate?: string;
    needsResubmission?: boolean;
    vatStatus?: VatStatus;
    vatValidationDate?: string;
  };
  selfCertification?: {
    dataCollectionStatus: 'COMPLETE' | 'INCOMPLETE';
    issues?: QuestionnaireIssue[];
    needsResubmission?: boolean;
  };
};
```

**TIN validation status (W-9):** `PENDING`, `VALID_SSN_MATCH`, `VALID_EIN_MATCH`, `VALID_SSN_EIN_MATCH`, `MISMATCH`, `TIN_NOT_ISSUED`, `INVALID_DATA`, `FOREIGN`, `ERROR`.

**VAT validation status (DPS):** `PENDING`, `VALID`, `INVALID`, `INSUFFICIENT_DATA`, `NOT_REQUIRED`, `NON_EU`. Since 6.2.0 an `INVALID` VAT doesn't block submission: an "Invalid" badge shows beside the VAT label and on the summary, and the user can resubmit without changing it.

## Confirmed TIN and GIIN (7.0.0+)

A U.S. TIN or GIIN the IRS check can't match doesn't block the form: the user confirms what they entered, and the submitted document carries `usTinIsValid` or `giinIsValid` as `true` on the account holder or regarded owner. Pass that back in `data` to keep the confirmation.

## Expiration

A **W-8 is reliable only until the end of the third calendar year after the signature date** — one signed 1 March 2023 expires 31 December 2026 — and `expirationDate` carries that date.

## Issues

`issues` lists what needs fixing, and `needsResubmission` says the whole form must be filled in again. An `OPEN` issue whose `issueType` is curable can be cleared with `TaxbitCuringDocumentation` instead; `needsCuringDocumentation` is true exactly then. The `QuestionnaireIssue` shape and every `IssueType` value: [curing.md](curing.md).
