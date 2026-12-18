# Adaptive Mode

Adaptive mode pre-fills form data and skips questions the user doesn't need to answer. Enable it with `config.rules.adaptiveMode` and pass known data via `data`. In 6.3 and earlier it was a top-level `adaptiveMode` prop; 7.0 ignores that and names it in a console warning.

```tsx
<TaxbitQuestionnaire
  bearerToken={token}
  questionnaire="W-FORM"
  config={{ rules: { adaptiveMode: 'skipLock' } }}
  data={{
    accountHolder: {
      isUsPerson: true,
      usAccountType: "INDIVIDUAL",
      name: "Jane Doe",
      tin: "<TIN>",
      address: {
        firstLine: "123 Main St",
        city: "Seattle",
        stateOrProvince: "WA",
        postalCode: "98101",
        country: "US"
      }
    }
  }}
/>
```

**Modes:**
- `"full"` — supplied data pre-fills but all questions remain visible (default)
- `"skipLock"` — valid pre-filled fields are skipped and locked on the review screen
- `"skipEdit"` — valid pre-filled fields are skipped but remain editable on review

**Data rules:**
- Valid, complete field → question is skipped
- Empty string `""` → signals "user was asked and declined" (skips optional fields without locking)
- Field omitted → optional fields skipped, required fields still shown
- Invalid data → question is shown so the user can correct it

## What 7.0 changed

- A **disregarded entity** — a W-9 single-member LLC without the election, or a disregarded entity on a W-9 or W-8 — is asked every question under `skipEdit` and `skipLock`, as it is under `full`.
- A **DPS entity's business registration** from `data` is skipped and shown on the review, like the other answers `data` covers. 6.3 asked it on the form.
- Under `skipLock`, an answer the mode holds is shown **read-only beside a question in its group that comes back**: the permanent address beside the mailing address question when Edit reopens it, the name beside the DBA name, or a U.S. TIN on file beside a missing foreign TIN.
- On the review, **Edit beside a controlling person's role or ownership** opens the tax information page, where they're asked. 6.3 opened the controlling person's details.
- A date of birth, or a FATCA classification's date, that **isn't a date** shows its format error once the user moves on, rather than leaving an empty field. One whose year the picker doesn't offer — under `config.rules.minimumAge`, or in the future — opens with the year blank for the user to pick.
- A **mailing address without `mailingAddressIsDifferent`** opens as a different mailing address instead of being dropped.
- A **TIN, ZIP+4 or postal code** carrying its dash or space is submitted without it (`627011234`, `K1A0B1`).
- Saved documents reopen with more answers filled in: a W-8BEN-E's FATCA category, a Passive NFFE's substantial U.S. owners question, a treaty claim at the 30% rate, and a self-certification's individual and classification questions.
