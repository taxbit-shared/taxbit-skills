# onProgress Callback

Fires when the page on screen changes, with the user's position and the answers so far:

```typescript
onProgress?: (progress: Progress, data: ClientTaxDocumentation) => void;

type Progress = {
  language: string;        // the session's locale
  stepId?: string;         // the step on screen
  stepIndex: number;       // 0-based, in `steps`
  stepNumber: number;      // 1-based
  stepTitle: string;       // the step's heading as the page shows it
  steps: string[];         // the steps the form shows, in order; can grow
  totalSteps: number;
  percentComplete: number; // integer 0-100 (not 0-1): 0 on the first page, 100 on the last
  level: 'all' | 'phase' | 'step' | 'unit'; // what a page is (the name isn't exported)
  pageKey: string;
  pageIndex: number;       // 0-based
  pageCount: number;       // follows the current payload; can grow
  title: string;           // the page's heading
};
```

The step fields are 6.3's, measured in steps whatever a page holds. The page fields (`level`, `pageKey`, `pageIndex`, `pageCount`, `title`) and the second `data` argument are new in 7.0.

`level` is the session's granularity, which from 7.1 the host chooses with `config.display.granularity`. It defaults to `'step'`, where a page is a step and the step fields read exactly as 6.3's did. At any other granularity a page is no longer a step, so the two sets of fields diverge:

| `config.display.granularity` | A page is | Page fields against step fields |
| --- | --- | --- |
| `'step'` (default) | one step | The same: `pageIndex` tracks `stepIndex`, `pageCount` tracks `totalSteps` |
| `'phase'` | one phase, several steps | Fewer pages than steps |
| `'all'` | the whole questionnaire | `pageCount` is 1; the step fields still count steps |
| `'unit'` | one question | Many more pages than steps. An address is one page, being one question |

Drive a progress bar from `percentComplete`, which moves by position at any granularity. Drive "Step N of M" from `stepNumber` and `totalSteps`, which stay in steps. Mixing the two, such as `pageIndex` against `totalSteps`, reads wrong at every granularity but `'step'`.

The `Granularity` type is not exported; write the value as a string literal.

`stepTitle` is the heading **as the page shows it**, which differs from 6.3's on steps whose heading follows the answers, such as the certifications. A test asserting 6.3's `stepTitle` on those steps needs updating.

`percentComplete` is a whole-number percentage that moves by position, not by how many questions each page holds. Use it directly, e.g. `width: ${progress.percentComplete}%`. The step and page lists are recomputed from the answers so far, so `totalSteps`, `pageCount` and the percentage can change as the user answers. For "Step N of M", use `stepNumber` and `totalSteps`.

`onProgress` may be a plain inline function: it fires once per event whatever the callback's identity, so storing progress in state doesn't need `useCallback`.

**Common step IDs:** `accountHolderClassification`, `accountHolderContactInformation`, `accountHolderTaxInformation`, `accountHolderTaxResidenciesConfirmation` (SELF-CERT), `accountHolderCertifications`, `accountHolderTreatyClaims`, `accountHolderUsTinValidation`, `accountHolderAdditionalInfo`, `exemptions`, `regardedOwnerClassification`, `regardedOwnerContactInformation`, `regardedOwnerTaxInformation`, `regardedOwnerCertifications`, `regardedOwnerTreatyClaims`, `regardedOwnerUsTinValidation`, `confirmation`, `summary`
