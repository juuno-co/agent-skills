## 4. Settings Forms

Export `defineVueSettings<Settings>(SettingsForm)` from `src/settings-form/index.ts` (and `src/overlay-settings-form/index.ts` for overlays).

```ts
// src/settings-form/index.ts
import { computed, defineComponent, h } from 'vue';
import type { MediaRef } from '@juuno-sdk/app';
import {
  createAppI18n,
  defineVueSettings,
  useCanSave,
  useConnections,
  useDurationMs,
  useFonts,
  useSettingsContext,
  useSettingsForm,
  useSizing,
} from '@juuno-sdk/vue';
import {
  Field,
  InputMedia,
  InputText,
  Select,
  SelectFont,
  type SelectOption,
} from '@juuno-sdk/ui';

interface Settings {
  headline: string;
  fontFamily: string;
  theme: 'light' | 'dark';
  heroImage?: MediaRef;
  connectionId?: string;
}

const i18n = createAppI18n({
  en: {
    headlineLabel: 'Headline',
    headlineRequired: 'Enter a headline before saving.',
    greeting: 'Connected as {label}',
  },
  de: {
    headlineLabel: 'Ueberschrift',
    headlineRequired: 'Bitte eine Ueberschrift eingeben.',
  },
});

const THEME_OPTIONS: readonly SelectOption<Settings['theme']>[] = [
  { value: 'light', label: 'Light' },
  { value: 'dark', label: 'Dark' },
];

const SettingsForm = defineComponent({
  name: 'MyAppSettingsForm',
  setup() {
    const ctx = useSettingsContext<Settings>();
    const { settings, field, patch } = useSettingsForm<Settings>();
    const fonts = useFonts();
    const durationMs = useDurationMs();
    const sizing = useSizing();
    const { current: connections, requestPick: pickConnection } =
      useConnections();
    const { t } = i18n.useI18n();

    const headline = field('headline');
    const fontFamily = field('fontFamily');
    const theme = field('theme');

    const isValid = computed(() => settings.value.headline.trim().length > 0);
    useCanSave(isValid, () =>
      isValid.value ? undefined : t('headlineRequired'),
    );

    async function pickHeroImage(): Promise<MediaRef | null> {
      const picked = await ctx.media.requestPick({ kind: 'image' });
      const asset = picked?.[0] ?? null;
      if (asset) {
        await patch({ heroImage: asset });
        await ctx.placement.setMediaAssets([asset]);
      }
      return asset;
    }

    async function connectAccount(): Promise<void> {
      const picked = await pickConnection({ provider: 'my-provider' });
      if (picked) {
        await patch({ connectionId: picked.id });
      }
    }

    async function setWholeSecondDuration(seconds: number): Promise<void> {
      if (durationMs.value === null) {
        return;
      }
      await ctx.placement.setDurationMs(Math.round(seconds) * 1000);
    }

    return () =>
      h('div', { class: 'flex flex-col gap-4' }, [
        h(
          Field,
          { label: t('headlineLabel'), required: true },
          {
            default: () =>
              h(InputText, {
                modelValue: headline.value,
                'onUpdate:modelValue': (v: string) => {
                  headline.value = v;
                },
              }),
          },
        ),
        h(Select, {
          options: THEME_OPTIONS,
          modelValue: theme.value,
          'onUpdate:modelValue': (v: string | number | undefined) => {
            if (v === 'light' || v === 'dark') {
              theme.value = v;
            }
          },
        }),
        h(SelectFont, {
          fonts: fonts.value,
          modelValue: fontFamily.value,
          'onUpdate:modelValue': (v: string) => {
            fontFamily.value = v;
          },
        }),
        h(InputMedia, {
          modelValue: settings.value.heroImage ?? null,
          pick: pickHeroImage,
        }),
        connections.value[0]
          ? h(
              'p',
              t('greeting', {
                label:
                  connections.value[0].label ?? connections.value[0].provider,
              }),
            )
          : h(
              'button',
              { type: 'button', onClick: () => void connectAccount() },
              'Connect account',
            ),
        // Demonstrate reading sizing and duration helpers.
        h('span', {
          'data-sizing': 'fit' in sizing.value ? 'fit' : 'box',
          onClick: () => void setWholeSecondDuration(15),
        }),
      ]);
  },
});

export default defineVueSettings<Settings>(SettingsForm);
```

- **Always prefer `useSettingsForm<Settings>()`:** Destructure `{ settings, field, patch }` directly. It shares one `placement.settings` subscription across the whole form, `field('key')` swallows `ConflictError` automatically, and `patch({ a, b })` updates coupled or nested fields atomically (resolving `false` on `ConflictError`, after which the host pushes the saved draft).
- **Save gating:** `useCanSave(isValid, reason)` composes with logical AND across multiple calls and cleans up automatically on unmount.
- **Duration and sizing constraints:** `ctx.placement.setDurationMs(ms)` rejects unless `ms` is an integer multiple of `1000` (whole seconds), and is a no-op when `durationMs.value === null` (overlays and zones). `ctx.placement.setSizing(sizing)` applies only to overlays and must match `overlay.fit` / `overlay.box`.
- **Media picker return shape:** `ctx.media.requestPick({ kind, multiple })` omits `kind` to allow all media kinds, defaults `multiple` to `false`, and always resolves to `Extract<MediaRef, { kind: K }>[] | null`. Unwrap `picked?.[0] ?? null` for `InputMedia`; `null` means the user cancelled.
- **Scene Connections (`useConnections`):** A connection pick writes immediately outside the settings draft, so cancelling the settings form does not undo it. Store `picked.id` if your backend verifies `connectionId`.
- **Localization:** Bundle translations inside the app with `createAppI18n({ en, ... })`. It normalizes locale tags, falls back from regional tags (`pt-BR`) to base tags (`pt`) to `en`, and interpolates `{name}` placeholders.
- **UI controls and theme tokens:** Import `@juuno-sdk/ui/style.css` for form controls (`Field`, `Heading`, `Button`, `InputText`, `InputSwitch`, `Select`, `InputDuration`, `InputOpacity`, `ColorPickerInput`, `SelectFont`, `DropdownFitSize`, `InputMedia`, `InputMediaList`, `SlidePicker`). Style custom markup exclusively with host `--juuno-color-*` tokens (`JUUNO_COLORS`, `juunoColorVar`, or `@juuno-sdk/ui/tailwind.css` `juuno-*` classes) so light, dark, and white-label themes work.
- **CSS `@scope ([data-app-root='<id>'])` rule:** When using Tailwind v4 in a settings form, scope utilities so they never leak into the CMS:

```css
/* src/settings-form/style.css */
@import '@juuno-sdk/ui/style.css';
@import '@juuno-sdk/ui/tailwind.css';

@scope ([data-app-root='my-app']) {
  @tailwind utilities source(none);
}
```

CSS `@scope ([data-app-root='<id>'])` matches **descendants** of `[data-app-root='<id>']`, not the `[data-app-root]` element itself for non-`:scope` rules. The CMS and simulator set `data-app-root="<id>"` on the host wrapper around settings forms, so your form's root element is already a descendant. Player and overlay hosts do **not** set `data-app-root`; if you use `@scope` on a player or overlay stylesheet, wrap that component's template in a bare `<div data-app-root="<id>">` with no utility classes on that outer wrapper `<div>`.
