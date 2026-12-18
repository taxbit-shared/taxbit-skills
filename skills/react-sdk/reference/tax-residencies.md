# TaxbitTaxResidencies

A standalone widget that collects just a list of tax residencies (country + TIN), independent of the full questionnaire — useful when you only need to gather or update residency data. It is `TaxbitQuestionnaire` collecting only the residence rows of a Self-Certification, so nothing is stored and it needs no token.

**Its props stayed flat in 7.0** — it takes no `config` object, unlike the questionnaire and curing widgets.

```tsx
import { TaxbitTaxResidencies } from '@taxbit/react-sdk';
import type { ClientTaxResidency } from '@taxbit/react-sdk';

<TaxbitTaxResidencies
  data={existingResidencies}                 // optional ClientTaxResidency[]
  language="en-us"                            // optional
  poweredByTaxbit={true}                      // optional
  onSubmit={(residencies: ClientTaxResidency[]) => save(residencies)}
/>
```

| Prop              | Type                                   | Required | Description                                    |
| ----------------- | -------------------------------------- | -------- | ---------------------------------------------- |
| `onSubmit`        | `(data: ClientTaxResidency[]) => void` | Yes      | Called with the collected tax residencies      |
| `data`            | `ClientTaxResidency[]`                 | No       | Pre-fill existing residencies. A first country passed in can't be changed |
| `language`        | string (locale)                        | No       | Pre-select form language                       |
| `poweredByTaxbit` | boolean                                | No       | Show "Powered by Taxbit" footer                |

This widget submits to your `onSubmit` handler rather than posting to Taxbit itself — you own persistence.

## What 7.0 changed

- The form element's class is **`taxbit-form-account-holder-tax-residences-section`**, in place of 6.3's `taxbit-form-standalone-residencies`. A stylesheet or test selecting the old class needs updating; it is the one DOM change in 7.0.
- **Submit stays enabled** before a residence is entered, and says one is needed when pressed. 6.3 kept it unavailable.
- Everything else — the props, the `ClientTaxResidency[]` handed back, and the rest of the page — matches 6.3.
