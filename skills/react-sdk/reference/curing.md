# Curing W-8 Issues (TaxbitCuringDocumentation)

Curing is a focused remediation flow for clearing specific W-8 validation issues **without re-submitting the entire form**. Gate it on `useTaxbit().needsCuringDocumentation`.

```tsx
import { useTaxbit, TaxbitCuringDocumentation } from '@taxbit/react-sdk';

function CuringPage({ bearerToken }) {
  const { needsCuringDocumentation, isLoading, refresh } = useTaxbit({
    bearerToken,
    questionnaire: 'W-FORM',
  });

  if (isLoading) return <Spinner />;           // always check isLoading first
  if (!needsCuringDocumentation) return null;

  return (
    <TaxbitCuringDocumentation
      bearerToken={bearerToken}
      config={{ connection: { region: 'US' }, locale: { language: 'en-us' } }}
      onSuccess={async () => { await refresh(); }}
      onError={(err) => reportToMonitoring(err)}
    />
  );
}
```

**When curing applies:** the user has a `COMPLETE` W-8 submission with ≥1 issue whose `status` is `OPEN` and whose `issueType` is curable. If the issue isn't curable (e.g. address-shape issues on an individual W-8BEN), route the user back through `TaxbitQuestionnaire` with `config.rules.adaptiveMode: 'skipEdit'` instead.

**Curable issue types** (`CurableIssueType`): `US_INDICIA`, `TREATY_COUNTRY_MISMATCH`, `CARE_OF_PERMANENT_ADDRESS`, `PO_BOX_PERMANENT_ADDRESS`. Availability varies by form: `US_INDICIA` applies to W-8BEN, W-8BEN-E, and W-8IMY; `TREATY_COUNTRY_MISMATCH` to W-8BEN and W-8BEN-E; the address issues to W-8BEN-E and W-8IMY.

## Props (7.0)

| Prop | Type | Description |
| --- | --- | --- |
| `bearerToken` | string | Required unless `dryRun`. Read on every request, not only at mount |
| `dryRun` | `true \| { issueTypes?, accountOwnerType? }` | Read no status and store nothing. Replaces 6.3's `demoIssueTypes` |
| `collectSignatureName` | boolean | Ask the user for the signature name instead of using the stored W-8's. Default `false` |
| `config` | `CuringDocumentationConfig` | `locale.language`; `display.poweredByTaxbit`, `display.screens` (`loading`, `error`) and `display.text`; `connection` (`region` / `staging`, or `proxyDomain` + `proxyHeaders`) |
| `onSubmit` | `(submission: ClientCuringSubmission, file?: File) => void \| Promise<void>` | The user finished, before anything is stored. Called in **every** session, dry run included. Awaited; a rejection stops the submit |
| `onSuccess` | `(submission: ClientCuringSubmission) => void` | Stored; a dry run stores nothing |
| `onError` | `(error: Error, submission?: ClientCuringSubmission) => void` | The status read or the store failed, `onSubmit` rejected, or the widget failed to draw |
| `onSettled` | `(submission: ClientCuringSubmission) => void` | After `onSuccess` or `onError`, or after a dry run's `onSubmit` |

`dryRun.issueTypes` is the `CurableIssueType[]` to cure (none by default). `dryRun.accountOwnerType` picks the form: `'ENTITY'` (W-8BEN-E, the default), `'INDIVIDUAL'` (W-8BEN, which exercises the reasonable-explanation flow) or `'INTERMEDIARY'` (W-8IMY).

In 6.3 these were flat props (`demoIssueTypes`, `language`, `poweredByTaxbit`, `loadingComponent`, `region`, `staging`, `proxyDomain`, `proxyHeaders`). 7.0 ignores them at the top level and names each in a console warning as the widget mounts. `collectSignatureName` is the one that stayed.

The widget takes the signature name from the previously submitted W-Form; `collectSignatureName` shows an editable signature-name field on the review screen instead, for users with no earlier W-Form or when you'd rather collect the name at curing time.

**Reasonable-explanation flow:** open `US_INDICIA` issues prompt the user to pick a `ReasonableExplanationType` — `STUDENT`, `TEACHER_OR_TRAINEE`, `DIPLOMAT`, `SPOUSE_OR_CHILD`, `DO_NOT_MEET_SUBSTANTIAL_PRESENCE_TEST` (reveals day-count fields), or `CLOSER_CONNECTION_EXCEPTION` (reveals country + reason fields). **From 7.0 this step, and the signature name that goes with it, are asked only of individual W-8BEN filers**; W-8BEN-E and W-8IMY filers cure the issue with documentary evidence alone.

**Important behavior:**
- `onSuccess` fires when the server accepts the upload — **not** when re-review completes. A cured `OPEN` issue moves to `IN_REVIEW`; while `IN_REVIEW` the widget renders `null` and the user cannot resubmit. Call `useTaxbit().refresh()` in `onSuccess` before reading derived state.
- No `onProgress` callback and no PDF download for curing submissions. The curing widget sends no telemetry.
- W-9 forms never surface curable issues.

## Issue types

```ts
type QuestionnaireIssue = {
  issueType: IssueType;
  status: 'OPEN' | 'IN_REVIEW' | 'RESOLVED';
  createdAt: string;
  details: { field: string; description: string }[];
};
```

**IssueType values:** `CARE_OF_PERMANENT_ADDRESS`, `PO_BOX_PERMANENT_ADDRESS`, `US_PERMANENT_ADDRESS`, `TREATY_COUNTRY_MISMATCH`, `US_INDICIA`, `WITHHOLDING_DOCUMENTATION`, `CHANGE_IN_CIRCUMSTANCES`, `INCOMPLETE_DATA`, `INCONSISTENT_DATA`, `INCOMPLETE_ADDRESS`, `INCOMPLETE_CLASSIFICATION`, `INCOMPLETE_US_TIN`, `INCOMPLETE_TREATY_CLAIM`, `CBI_RBI_CONFIRMATION`, `INCOMPLETE_GIIN`
