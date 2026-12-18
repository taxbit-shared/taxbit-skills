# config.rules — Making Collection Stricter

`config.rules` holds the settings that change which questions are asked and which answers are refused. Every setting is optional.

| Setting | Type | Added | Description |
| --- | --- | --- | --- |
| `adaptiveMode` | `'full' \| 'skipLock' \| 'skipEdit'` | 7.0 | What the session skips and locks, given `data`. See [adaptive-mode.md](adaptive-mode.md) |
| `minimumAge` | number | 7.0 | Refuse a date of birth under this age, and limit the years the picker offers |
| `required` | object | 7.1 | Optional questions the host makes required |
| `errors` | object | 7.1 | Taxbit warnings the host raises to blocking errors |

## config.rules.required

Each setting makes an otherwise-optional question required **wherever it is asked** — on the account holder, a regarded owner, each controlling person and each substantial U.S. owner alike.

| Setting | Type | Asked on | Makes required |
| --- | --- | --- | --- |
| `placeOfBirth` | boolean | SELF-CERT | City and country of birth |
| `businessRegistration` | boolean | DPS | Business registration country and number |
| `securities` | boolean | SELF-CERT | Securities market and related corporation |
| `postalCode` | `true \| string[]` | every form | The postal code, on addresses whose country leaves it optional |
| `stateOrProvince` | `true \| string[]` | every form | The state or region, on addresses whose country leaves it optional |
| `foreignTin` | `CountryRule` | W-FORM, SELF-CERT | The foreign TIN and each tax residence TIN, removing "I don't have a TIN" |

`postalCode` and `stateOrProvince` take `true` for every country whose own rule leaves the answer optional, or a list of country codes to limit it to.

## config.rules.errors

Taxbit shows some checks as warnings: the user sees them while typing but can move on. Listing one here raises it to an error that blocks Next until it clears. The message and its timing don't change.

| Setting | Type | Raises |
| --- | --- | --- |
| `foreignTinFormat` | `CountryRule` | A foreign or tax residence TIN that doesn't match its country's format |
| `fullName` | boolean | An individual's name that is incomplete, such as a single word, or that holds numbers or symbols |

## The country rule shape

`required.foreignTin` and `errors.foreignTinFormat` both take the same shape, because both apply per country and per kind of account holder:

```typescript
type CountryRule =
  | true                                        // every country the rule can apply to
  | string[]                                    // only these countries
  | { entity?: true | string[];                 // entities and individuals apart
      individual?: true | string[] };
```

```tsx
config={{
  rules: {
    required: { foreignTin: { entity: true, individual: ['DE', 'FR'] } },
    errors: { foreignTinFormat: true, fullName: true },
  },
}}
```

**A list naming a country the rule can't apply to throws as the widget mounts.** Only a list is checked — `true` never throws, because it means "every country this rule can apply to" and resolves to nothing for the rest.

| Setting | Throws when the list names |
| --- | --- |
| `required.postalCode` | a country without postal codes |
| `required.stateOrProvince` | a country without states or regions |
| `required.foreignTin` | a country that doesn't issue TINs |
| `errors.foreignTinFormat` | a country that doesn't issue TINs |

The message names the setting and the offending codes: `required.postalCode names countries without postal codes: AE, HK.` With the `{ entity, individual }` form each side is checked on its own against that holder type's TIN rules, so the message names `required.foreignTin.entity` or `required.foreignTin.individual`.

Validate a list against the countries you actually collect before shipping it: passing every country a host holds, rather than the ones the rule can apply to, is what trips this.

## Where this sits beside adaptiveMode

`adaptiveMode` subtracts questions the host's `data` already answers; `required` and `errors` add to what is asked of the questions that remain. They compose: a question `skipLock` hides is not asked, so making it required changes nothing for a user whose `data` covers it, and is asked and required for one whose `data` doesn't.
