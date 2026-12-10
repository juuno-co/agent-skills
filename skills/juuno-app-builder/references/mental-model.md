## 1. Mental Model and Package Boundaries

An App SDK v6 app exposes up to **3 runtime surfaces** (`player`, `overlay`, `settings`) through up to **4 Vite entry paths** under `src/`:

| Entry path                                | Surface    | Required                   | Where the host mounts it                                                                    |
| ----------------------------------------- | ---------- | -------------------------- | ------------------------------------------------------------------------------------------- |
| `src/player/index.{ts,js}`                | `player`   | Yes                        | Screens (`view: 'screen'`), CMS editor (`view: 'preview'`), CMS tiles (`view: 'thumbnail'`) |
| `src/settings-form/index.{ts,js}`         | `settings` | No                         | CMS scene editor (omit to use the host's default form)                                      |
| `src/overlay/index.{ts,js}`               | `overlay`  | With `overlay` in manifest | Screens and CMS overlay previews                                                            |
| `src/overlay-settings-form/index.{ts,js}` | `settings` | With `overlay` in manifest | CMS overlay editor                                                                          |

- **Single player entry for all views:** Never create `src/preview/index.ts`, `src/thumbnail/index.ts`, or `src/settings/index.ts`. `@juuno-sdk/vite-plugin` fails the build on all three. Branch on `ctx.view` (`'screen' | 'preview' | 'thumbnail'`) inside `player`, and place the scene settings form at `src/settings-form/index.ts`.
- **Package boundaries:**
  - `@juuno-sdk/app` — framework-free contract (types, `definePlayer`, `defineOverlay`, `defineSettings`, `fetchBackendJson`, `BackendHttpError`, `BackendUnavailableError`, `ConflictError`, `JUUNO_COLORS`, `juunoColorVar`). **Host-shared via import map** (never bundled).
  - `@juuno-sdk/vue` — Vue 3 adapter (`defineVuePlayer`, `defineVueOverlay`, `defineVueSettings`, composables, `createAppI18n`). **Host-shared via import map** alongside `vue` (never bundled).
  - `@juuno-sdk/ui` — UI form controls, slideshow primitives, `RichText`, typography and Tailwind bridge CSS. **Bundled directly into your app** (not in the host import map).
  - `@juuno-sdk/vite-plugin` — `juunoApp()` Vite plugin and `juuno-generate-settings-type` CLI.
  - `@juuno-sdk/simulator` — `juuno-sim` local preview harness.
  - `@juuno-sdk/cli` — `juuno-cli` login, registration, and deployment tool.
  - `@juuno-sdk/app-backend-sdk` — Cloudflare Workers-for-Platforms backend contract.
- **Browser targets:** `juunoApp()` compiles JS to `chrome99` (signage screen floor) and CSS to `['chrome99', 'edge99', 'firefox114', 'safari16.4', 'ios16.4']` (screens plus CMS Safari). Leave `build.rolldownOptions.external` unset so `juunoApp()` keeps `vue`, `@juuno-sdk/app`, and `@juuno-sdk/vue` external; bundling Vue creates a second Vue instance and breaks composable injection.

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import { juunoApp } from '@juuno-sdk/vite-plugin';

export default defineConfig({
  plugins: [juunoApp()],
});
```

Pass `juunoApp({ vue: false })` if you supply your own `@vitejs/plugin-vue` options or build a framework-free v6 app without Vue.
