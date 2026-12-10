# @juuno-sdk/ui

UI components, slideshow primitives, signage typography CSS, and helpers for Juuno App SDK v6 apps.

Apps bundle this package directly; it has peer dependencies only on `vue` and `@juuno-sdk/app` (type-only at runtime) and is styled exclusively with the host `--juuno-color-*` tokens with standalone fallbacks.

## Stylesheets

- `@juuno-sdk/ui/style.css` — component styles for form controls, loaders, rich text, and slideshow primitives.
- `@juuno-sdk/ui/tailwind.css` — Tailwind v4 `@theme inline` bridge mapping `--juuno-color-*` host tokens to `juuno-*` colour utilities.
- `@juuno-sdk/ui/typography.css` — pure-CSS container-query box-decided signage typography (`.juuno-text-box`, `.juuno-text-box-sized`, `.juuno-box-decided-size`, `.juuno-box-decided-text`, `--juuno-legibility-floor`). A box reserves room for its sibling elements with `--juuno-box-chrome`; the first-party `_mixins.scss` called it `--box-chrome`, so a ported app renames it.

## Host Colour Tokens (`@juuno-sdk/app`)

Style custom settings-form markup with `juunoColorVar(name)` from `@juuno-sdk/app` (returns `var(--juuno-color-<name>)`) or the `@juuno-sdk/ui/tailwind.css` bridge.

Valid `JUUNO_COLORS` token names:
`background`, `foreground`, `muted`, `muted-foreground`, `card`, `card-foreground`, `popover`, `popover-foreground`, `border`, `ring`, `link`, `link-hover`, `destructive`, `destructive-foreground`, `destructive-subtle`, `destructive-subtle-foreground`, `success`, `success-foreground`, `success-subtle`, `success-subtle-foreground`, `warning`, `warning-foreground`, `warning-subtle`, `warning-subtle-foreground`, `brand`.

Example: `{ border: '1px solid ' + juunoColorVar('border'), background: juunoColorVar('card'), color: juunoColorVar('card-foreground') }`.

## Exports

### Settings Form Controls

- `Alert` — inline status banner (`variant?: 'info' | 'warning' | 'destructive' | 'success'`, optional `title`, default slot for message content; uses `role="status"` for `info`/`success` and `role="alert"` for `warning`/`destructive`).
- `Field`: `label`, optional `description`, `error?: string | null`, `required`, `disabled`, `inline` layout, and automatic `for`/id and ARIA wiring via `provide`/`inject` (plus slot props for native inputs).
- `Heading`: section heading (`level?: 2 | 3 | 4`).
- `Button`: defaults to `type="button"` with label in the default slot; `variant?: 'primary' | 'secondary' | 'ghost' | 'danger'`, `size?: 'sm' | 'md'`, `type?: 'button' | 'submit' | 'reset'`, `disabled`, `loading`, `fullWidth`.
- `InputText`: `v-model: string`, `type?: 'text' | 'url' | 'email' | 'number' | 'search'`, `placeholder`, `disabled`, `readonly`, `min`, `max`, `step`.
- `InputTextarea`: multi-line text input (`v-model: string`, `placeholder`, `rows`, `maxlength`, `disabled`, `readonly`, `invalid`).
- `InputRange`: generic numeric range slider (`v-model: number`, `min`, `max`, `step`, `unit`, `formatValue`, `showValue`, `disabled`).
- `InputSwitch`: accessible `role="switch"` toggle (`v-model: boolean`, optional `label?: string`, `disabled`).
- `RadioGroup` — accessible single-choice radio group (`v-model: string`, `options: readonly RadioGroupOption[]`, `orientation?: 'vertical' | 'horizontal'`, `name`, `ariaLabel`, `disabled`).
- `Tabs` — accessible segmented tablist control (`v-model: string`, `tabs: readonly TabOption[]`, `ariaLabel`, `disabled`) with `ArrowLeft`/`ArrowRight`/`Home`/`End` keyboard navigation.
- `Select` — typed native `<select>` (`v-model: T` where `T extends string | number`, `options: readonly SelectOption<T>[]`, `placeholder`, `disabled`). Supports both string and numeric enum values directly.
- `InputDuration` — numeric duration in seconds (`v-model: number`, `min`, `max`, `step`, `unit`).
- `InputOpacity` — range slider + percentage readout bound to a percentage from `0` (transparent) to `100` (opaque), as the overlay settings of the Juuno apps store it.
- `ColorPickerInput` — colour swatch + text input (`v-model: string`, optional `presets`, `allowEmpty`, `placeholder`, and `alpha` for an opacity slider that writes `rgba(...)`). Accepts `#rgb`, `#rrggbb`, `rgb(r, g, b)`, `rgba(r, g, b, a)`, and `''` (transparent / none when `allowEmpty` is `true`, the default). Typing preserves the entered format; picking from the native swatch preserves an existing `rgb`/`rgba` format (including its alpha channel) and emits `#rrggbb` for hex or empty values. Companion helpers: `parseColor`, `formatColor`, `normalizeColor`, `normalizeHexColor`.
- `SelectFont` — font picker accepting `fonts: readonly FontRef[]` and `v-model: string`.
- `DropdownFitSize` — `'cover' | 'contain'` fit selector.
- `InputMedia` — single-media picker with thumbnail preview and Pick / Replace / Clear actions wired through a required `pick: () => Promise<MediaRef | null>` prop.
- `InputMediaList` — multi-media picker and reorderable list bound to `v-model: readonly MediaRef[]` with thumbnail previews, Add (a required `pick: () => Promise<readonly MediaRef[] | null>` prop), keyboard Move up / Move down and drag-and-drop reordering, Remove, and optional `maxItems`.
- `SlidePicker` — previous / next stepper through `options: { label, value }[]`, bound to `v-model: string`. Like `Select` and `SelectFont`, it shows no selection for a model value that is not in its options.

### Slideshow & Media Primitives

- `useSlideshow`, `SLIDESHOW_THEMES`, `fillSlots`, `getSlideshowSlotCount`, `isVideoMedia`, `computeMediaRequestWidth`
- `SlideshowImage` — renders a `MediaRef` with optional `sizedUrl`, `cover`/`contain` fit, and decode fade-in.
- `SlideshowVideo` — muted, autoplay signage video renderer with an optional `loop`, a cover thumbnail and `rewind()`.
- `SlideshowGrid` — responsive 1-up / 2-up / 3-up / 4-up CSS container-query grid; its default scoped slot gets `{ item, index }` for each cell.

### Player Display, Lifecycle & Utilities

- `LoadingSpinner`, `AppLoading`
- `RichText` — pure-Vue, zero-dependency renderer for Juuno's ProseMirror `RichTextDocument` JSON (headings `h1`–`h6`, paragraphs, bold/italic/underline/strike/code marks, scheme-validated `http`/`https`/`mailto` links, bullet/ordered lists, blockquotes, code blocks, horizontal rules, hard breaks, and whitelisted `textAlign` — zero `v-html`). Companion helper: `isSafeRichTextHref`.
- `calculateFitFontSize(element, options)` — binary-search height-, line-count-, and width-bounded font-size fitting utility (plus `getAvailableTextWidth`, `getAvailableTextHeight`). It returns `null` while the element has no box to fit into, and throws on an option that is not a positive number.
- `useIframeLifecycle(options)` — Vue 3 composable for signage iframe apps managing `active`/`on-deck` phase transitions (`juuno:ready` / `juuno:lifecycle` postMessage), load deadlines, and exponential-backoff retries with automatic `onScopeDispose` cleanup.
- `useRefreshInterval(options)` — reactive periodic refresh timer composable with overlap protection and automatic `onScopeDispose` cleanup.
- `fuzzyDate(input, locale?, now?)` — zero-dependency relative time formatter built on `Intl.RelativeTimeFormat`. Returns `null` for an invalid date.
- `debounce`, `createLogger`, `setLogLevel`, `resetLogLevel`. (Host colour tokens `JUUNO_COLORS` and `juunoColorVar` live in `@juuno-sdk/app`.)
