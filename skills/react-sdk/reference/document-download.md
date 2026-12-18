# Offering the Signed Document for Download

There are three ways to put the signed PDF in front of the user. Pick by when you want to offer it.

| Want | Use |
| --- | --- |
| A download page at the end of the questionnaire | `config.documentDownload: true` |
| A download page on its own, later | `TaxbitDocumentDownload` |
| Your own button, your own layout | `useTaxbit().generateDocumentUrl` |

None of them work for DPS, which has no document to download.

## config.documentDownload

```tsx
<TaxbitQuestionnaire bearerToken={token} questionnaire="W-FORM" config={{ documentDownload: true }} />
```

Once the questionnaire is stored, a page laid out like the questionnaire's own pages appears, with a button that downloads the PDF the user just signed.

**It throws for DPS.** `config.documentDownload: true` with `questionnaire="DPS"` throws `config.documentDownload is not available for DPS, which has no document to download` as the widget mounts — it is not ignored, so don't set it from a variable that can hold DPS.

A dry run stores nothing, so there is no document and the page doesn't show.

## TaxbitDocumentDownload

Added in 7.1. The same download page on its own, for offering a document stored in an earlier session — an account page, say, rather than the end of a form.

```tsx
import { TaxbitDocumentDownload } from '@taxbit/react-sdk';

<TaxbitDocumentDownload
  bearerToken={token}
  questionnaire="W-FORM"
  onError={(error) => reportToMonitoring(error)}
/>;
```

| Prop | Type | Required | Description |
| --- | --- | --- | --- |
| `bearerToken` | string | Yes | Account-owner-scoped token. **There is no dry run** — nothing is stored to download |
| `questionnaire` | `'W-FORM' \| 'SELF-CERT'` | Yes | Whose stored document to offer. DPS is not a value the type accepts |
| `config` | `DocumentDownloadConfig` | No | The curing widget's groups: `locale`, `display`, `connection`. No `wForm` and no `rules` |
| `onError` | `(error: Error) => void` | No | The status read or the document failed, or the widget failed to draw. It takes no `data` argument |

It reads Taxbit's status as it opens. **With no stored document it draws nothing** — not an empty state, not a message — so gate it yourself if the user should see something either way:

```tsx
const { statusData, isLoading } = useTaxbit({ bearerToken, questionnaire: 'W-FORM' });
if (isLoading) return <Spinner />;
if (statusData?.wFormQuestionnaire?.dataCollectionStatus !== 'COMPLETE') {
  return <p>No tax document on file yet.</p>;
}
return <TaxbitDocumentDownload bearerToken={bearerToken} questionnaire="W-FORM" />;
```

Like the other widgets, every prop is read when it mounts except `bearerToken`, which the next request always takes. A setting `config` doesn't take is ignored and named once in a console warning as the widget mounts.

## generateDocumentUrl

For your own button: `useTaxbit` returns `canGetDocumentUrl`, `generateDocumentUrl` and `documentUrl`. See [use-taxbit.md](use-taxbit.md).
