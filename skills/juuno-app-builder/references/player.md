## 3. Player and Overlay Surfaces

Export `defineVuePlayer<Settings>(Player)` as the default export of `src/player/index.ts` and `defineVueOverlay<OverlaySettings>(Overlay)` for `src/overlay/index.ts`. (For framework-free apps, export `definePlayer<Settings>({ mount(el, ctx) { ... return () => cleanup(); } })` or `defineOverlay` from `@juuno-sdk/app`.)

```ts
// src/player/index.ts
import { defineComponent, computed, watch, h } from 'vue';
import type { FileMediaRef, ImageMediaRef, MediaRef } from '@juuno-sdk/app';
import {
  defineVueOverlay,
  defineVuePlayer,
  useMedia,
  useMediaAssets,
  useOverlayContext,
  usePlayback,
  usePlayerContext,
  useScreen,
  useSettings,
  useSizing,
} from '@juuno-sdk/vue';
import { computeMediaRequestWidth, type RichTextDocument } from '@juuno-sdk/ui';

interface Settings {
  headline: string;
  accentColor: string;
  heroImage?: MediaRef;
  body?: RichTextDocument;
}

interface OverlaySettings {
  opacity: number;
}

const Player = defineComponent({
  name: 'MyAppPlayer',
  setup() {
    const ctx = usePlayerContext<Settings>();
    const settings = useSettings<Settings>();
    const mediaAssets = useMediaAssets();
    const sizing = useSizing();
    const screen = useScreen();
    const media = useMedia();
    const { phase, durationMs, muted, elapsedMs } = usePlayback();

    const firstImage = computed<ImageMediaRef | null>(() => {
      const candidate = settings.value.heroImage ?? mediaAssets.value[0];
      if (!candidate) {
        return null;
      }
      if (candidate.kind === 'image') {
        return candidate;
      }
      if (candidate.kind === 'file') {
        const first = (candidate as FileMediaRef).renditions?.[0];
        return first?.kind === 'image' ? first : null;
      }
      return null;
    });

    const imageSrc = computed(() => {
      const img = firstImage.value;
      if (!img) {
        return null;
      }
      const box =
        'fit' in sizing.value
          ? { width: screen.value.width, height: screen.value.height }
          : sizing.value;
      const width = computeMediaRequestWidth(img, {
        width: box.width,
        height: box.height,
        fit: 'cover',
      });
      return media.sizedUrl(img.url, width);
    });

    watch(
      [phase, () => settings.value.headline, imageSrc],
      ([currentPhase, headline, src]) => {
        if (ctx.view === 'thumbnail') {
          return;
        }
        if (!headline && !src) {
          void ctx.readiness.reportUnplayable(
            'No headline or media configured',
          );
          return;
        }
        if (currentPhase === 'active') {
          // Start timers, animations, or video playback here; inspect muted.value
          // and elapsedMs() / durationMs.value as needed.
          void elapsedMs();
          void durationMs.value;
          void muted.value;
        }
        if (src) {
          void media.prefetch([src]);
        }
      },
      { immediate: true },
    );

    return () =>
      h('div', { style: { color: settings.value.accentColor } }, [
        settings.value.headline,
      ]);
  },
});

const Overlay = defineComponent({
  name: 'MyAppOverlay',
  setup() {
    const ctx = useOverlayContext<OverlaySettings>();
    const settings = useSettings<OverlaySettings>();
    const sizing = useSizing();

    return () =>
      h(
        'div',
        {
          style: {
            opacity: settings.value.opacity / 100,
            width:
              'fit' in sizing.value ? 'fit-content' : `${sizing.value.width}px`,
          },
        },
        ctx.app.id,
      );
  },
});

export default defineVuePlayer<Settings>(Player);
export const overlaySurface = defineVueOverlay<OverlaySettings>(Overlay);
```

- **Playback lifecycle:** Wait for `phase.value === 'active'` before starting timers, animations, or media playback. Pause or reset on `'on-deck'` and `'leaving'`. Always respect `muted.value`.
- **Views:** Check `ctx.view` (`'screen' | 'preview' | 'thumbnail'`). Keep `'thumbnail'` lightweight and static (skip polling loops and heavy animations).
- **Readiness:** Call `ctx.readiness.reportUnplayable(reason)` on `player` surfaces when there is nothing playable so the screen skips the slide instead of showing a blank frame. Overlays have no `playback` and no `readiness`.
- **Media and files:** Never embed a PDF viewer for `FileMediaRef`; render its pre-rendered `renditions` (`readonly (ImageMediaRef | VideoMediaRef)[]`). Always size images through `media.sizedUrl(url, width)` and warm offline screen cache with `media.prefetch(urls)`.
- **Bundled fonts:** Import specific `@fontsource` subsets from JS/TS (for example `import '@fontsource/inter/latin-400.css'`), never via CSS `@import` (which bypasses `@juuno-sdk/vite-plugin`'s `?no-inline` font rewrite and triggers a `data:font/` build error).
