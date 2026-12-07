# KiroStudio Admin UI Component Guidelines

> Purpose: Standardize the basic form controls in admin-ui, eliminate ugly native browser controls (native `<select>` arrows and `<input type=number>` spinner), and ensure consistent dark-theme styling, keyboard accessibility, and visual appearance.
> **This guideline is mandatory**: all new forms must use the wrapper components below instead of writing native `<select>` / `type="number"` directly.

## I. Dropdown selection = `Select` (`@/components/ui/select`)

A hand-written trigger button with an absolutely positioned popup, a dark theme, outside-click/Esc-to-close behavior, and arrow-key + Enter keyboard navigation.
**Do not use** the browser’s native `<select>`.

```tsx
import { Select } from '@/components/ui/select'

<Select
  value={ipFilter ?? ''}
  onChange={(v) => setIpFilter(v || null)}
  options={[
    { value: '', label: 'All IPs' },
    ...ipOptions.map((ip) => ({ value: ip, label: ip })),
  ]}
  className="w-36"
  aria-label="Filter by IP"
/>
```

Props:

| prop                             | Type                 | Description                                                                                   |
|----------------------------------|----------------------|-----------------------------------------------------------------------------------------------|
| `value`                          | `T` (string generic) | Current value. An empty string can serve as the “all/unselected” sentinel.                    |
| `onChange`                       | `(value: T) => void` | Selection callback.                                                                           |
| `options`                        | `SelectOption<T>[]`  | `{ value, label, hint?, disabled? }`. `hint` is displayed as secondary text below the option. |
| `className`                      | `string`             | Outer width class (such as `w-36`). The trigger button has a fixed width of `h-10`.           |
| `placeholder`                    | `string`             | Displayed when nothing is selected; defaults to “Please select”.                              |
| `disabled` / `id` / `aria-label` | —                    | Standard.                                                                                     |

Use for fixed option enumerations, such as IP filtering, region, and mode switching. Region selection has a separate `RegionSelect` with search support; see below.

## II. Numeric input = `NumberStepper` (`@/components/ui/number-stepper`)

A controlled input in the center with up/down arrows on the right (±step), supporting accelerated continuous stepping when held. **Do not use** `<input type="number">`.

```tsx
import { NumberStepper } from '@/components/ui/number-stepper'

// Numeric state (recommended)
<NumberStepper value={priorityValue} onChange={setPriorityValue} min={0} className="w-24" aria-label="Priority" />

// String state (common in aggregate form objects): bridge with Number()/String()
<NumberStepper
  value={Number(form.maxBodyBytes) || 0}
  onChange={(v) => set('maxBodyBytes', String(v))}
  min={0}
  step={1048576}
  className="w-40"
  aria-label="Request body limit (bytes)"
/>
```

Props:

| prop                      | Type                      | Description                                                                                                                  |
|---------------------------|---------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `value`                   | `number`                  | Current value (bridge string state with `Number(x) || 0`).                                                                   |
| `onChange`                | `(value: number) => void` | Submit callback (write back to string state with `String(v)`).                                                               |
| `min` / `max`             | `number`                  | Bounds; values outside them are clamped automatically. Use `min={0}` for non-negative quantities such as priority and bytes. |
| `step`                    | `number`                  | Step value. Defaults to 1; use `1048576` for byte-level values (1 MiB) and `10` for times per minute.                        |
| `className`               | `string`                  | Width class, defaulting to `w-16`. Use `w-full` in narrow popups.                                                            |
| `disabled` / `aria-label` | —                         | Standard.                                                                                                                    |

Behavior: The text box allows intermediate states (empty string or a minus sign) without immediately writing them back; `blur`/`Enter` submit and clamp the value; `↑`/`↓` perform stepping.

## III. Region selection = `RegionSelect` (`@/components/ui/region-select`)

A searchable region-specific dropdown for lists with many options that require filtering. Use it only for region fields; use `Select` for general enumerations.

## IV. Switches = `Switch`; checkboxes = `Checkbox`

Always use `@/components/ui/switch` for boolean switches, such as overage, enabled/disabled, and privacy settings.
Use `@/components/ui/checkbox` for multi-select checkboxes. Do not use native `checkbox`/`radio`.

---

## V. Existing replacement checklist (migration tracking)

All replacements were completed by the evening of 2026-07-08 (the following records are retained for reference and to prevent regressions):

| Location                                       | Original control      | Current                    | Status |
|------------------------------------------------|-----------------------|----------------------------|--------|
| `add-credential-dialog.tsx` priority           | `type=number`         | NumberStepper              | ✅     |
| `login-dialog.tsx` (priority in web/idc/eidp)  | `type=number`         | NumberStepper              | ✅     |
| `idc-login-dialog.tsx` priority                | `type=number`         | NumberStepper              | ✅     |
| `social-login-dialog.tsx` priority             | `type=number`         | NumberStepper              | ✅     |
| `settings-page.tsx` request-body limit (bytes) | `type=number`         | NumberStepper (step 1 MiB) | ✅     |
| `settings-page.tsx` ingress rate limit         | Already NumberStepper | NumberStepper              | ✅     |
| `credential-card.tsx` priority                 | Already NumberStepper | NumberStepper              | ✅     |
| `usage-page.tsx` IP filtering                  | Native `<select>`     | Select                     | ✅     |

### Deliberately retained exception

- `settings-page.tsx` storage cleanup “retention days” `keepDays`: retain the native `<Input>`.
  Reason: This field has **three states**: an empty string means “use the default retention period,” while a non-empty value specifies an exact number of days. NumberStepper always coerces the value to a number and cannot represent “empty = default.” Converting it would lose this semantic distinction (0 days ≠ default).
  Therefore, it is not replaced and is a valid exception to this guideline.

---

## VI. Conventions

1. Use `NumberStepper` for all new numeric inputs, `Select` for all fixed-enumeration dropdowns, and `RegionSelect` for regions.
2. Always pass `aria-label` (when there is no visible label) to ensure accessibility.
3. When form aggregate objects store strings, use `Number()/String()` as a bridge without changing the underlying state type, to avoid affecting submission logic.
4. Control width through `className`; use `w-full` for numeric steppers in narrow popups.
5. When three-state semantics such as “empty = default” are required and cannot be represented by NumberStepper, the native Input may be retained, but the reason must be recorded in the “Exceptions” section of this document.
