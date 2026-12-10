# @juuno-sdk/vite-plugin

The Vite plugin that builds a Juuno external app. With it, the whole Vite config of an app is one line, and `vite build` writes the release that `juuno-cli deploy` uploads.

## Installation

For App SDK v6 (Vue app):

```bash
npm install @juuno-sdk/app @juuno-sdk/vue @juuno-sdk/ui
npm install --save-dev vite @juuno-sdk/vite-plugin
```

Omit `@juuno-sdk/vue` and `@juuno-sdk/ui` for a framework-free v6 app.

For legacy App SDK 5.x apps:

```bash
npm install @juuno-sdk/app-sdk
npm install --save-dev vite @juuno-sdk/vite-plugin
```

`vite` (`^8.0.0`) is a peer dependency. The plugin reads its build contract from the installed `@juuno-sdk/app` (for `sdk_version` 6.x) or `@juuno-sdk/app-sdk` (4.48 or later, for 5.x).

## Usage

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import { juunoApp } from '@juuno-sdk/vite-plugin';

export default defineConfig({
  plugins: [juunoApp()],
});
```

`juunoApp()` adds `@vitejs/plugin-vue` by default. To pass your own Vue plugin options, turn that off:

```ts
import vue from '@vitejs/plugin-vue';

export default defineConfig({
  plugins: [vue({ features: { optionsAPI: false } }), juunoApp({ vue: false })],
});
```

On App SDK v6, you can also pass `juunoApp({ vue: false })` with no Vue plugin to build a framework-free app.

The plugin sets the `build` options listed in [What the build writes](#what-the-build-writes). A value that your config sets for one of those keys wins, so overriding them can stop a screen from loading the build.

## Source layout

```text
my-app/
├── src/
│   ├── manifest.json                   # The app manifest.
│   ├── icon.svg                        # The file that "icon" names.
│   ├── settings.generated.ts           # Optional. Written by generateSettingsType or juuno-generate-settings-type.
│   ├── player/index.ts                 # Required. Mounted on screens and in CMS preview/thumbnail.
│   ├── settings-form/index.ts          # Optional. The settings form in the scene editor.
│   ├── overlay/index.ts                # With "overlay". The overlay on a screen and in the CMS.
│   └── overlay-settings-form/index.ts  # With "overlay". The overlay's settings form.
└── vite.config.ts
```

Each entry can be `index.ts` or `index.js`. On App SDK v6, the CMS mounts `player` with `view: 'preview'` and `view: 'thumbnail'`, so there is no separate `preview` or `thumbnail` entry. An app with no `settings-form` entry gets the host's default form. The two overlay entries go together, and only in an app whose manifest declares `overlay`.

Legacy 5.x apps also support optional `src/preview/index.{ts,js}`, `src/thumbnail/index.{ts,js}`, and `i18n/<code>.json` translation files.

## The app manifest

```json
{
  "$schema": "./node_modules/@juuno-sdk/vite-plugin/manifest.schema.json",
  "id": "my-app",
  "name": "My App",
  "version": "1.0.0",
  "sdk_version": "6.0",
  "icon": "icon.svg",
  "settings": {
    "text": { "type": "string", "default": "Hello", "required": true }
  }
}
```

- Add `"$schema": "./node_modules/@juuno-sdk/vite-plugin/manifest.schema.json"` to `src/manifest.json` for instant editor autocomplete and validation of SDK 6.x manifest rules in VS Code, JetBrains IDEs, and other JSON Schema Draft-07 editors. The plugin omits `$schema` from `dist/manifest.json` without warning.
- `id`, `name`, `version`, and `sdk_version` are required.
- `sdk_version` is the `major.minor` of the SDK that the app is built against (`"6.0"` for `@juuno-sdk/app`, or the installed `major.minor` of `@juuno-sdk/app-sdk` for 5.x).
- Optional metadata fields copied into `dist/manifest.json`: `short_name`, `description`, `author`, `homepage`, and `help_url`.
- Any other unknown top-level key triggers a build warning and is not copied into `dist/manifest.json`.
- `icon` is a file beside the manifest: `.svg`, `.png`, `.webp`, `.jpg`, or `.jpeg`.
- `settings` (6.x) lists the fields of the app's settings with their defaults. The build writes the full JSON Schema from it. Mark required fields with `"required": true` on the field itself.
  - A rich text field is `{ "$ref": "https://api.juuno.co/schemas/rich-text.json" }`.
  - A media reference field is `{ "$ref": "https://api.juuno.co/schemas/media-ref.json" }`.
  - Beside `$ref`, only `description` and `deprecated` are allowed, and `$ref` fields cannot set `"required": true`.
- `overlay` declares an overlay beside the scene (`overlay.settings` on 6.x). Top-level `settings` stays the scene's settings.
- Legacy 5.x manifests use `config`, `overlay.config`, and `translations` (listing non-English locales in `i18n/`). On 6.x, bundle your own strings and read `ctx.locale`.

### Generating TypeScript settings types

To regenerate `src/settings.generated.ts` automatically on every `vite build` (and when `src/manifest.json` changes in watch mode / `juuno-sim`), enable `generateSettingsType` in `vite.config.ts`:

```ts
// vite.config.ts
import { defineConfig } from 'vite';
import { juunoApp } from '@juuno-sdk/vite-plugin';

export default defineConfig({
  plugins: [juunoApp({ generateSettingsType: true })],
});
```

Pass a relative path string to write to a custom location instead (parent directories are created automatically):

```ts
juunoApp({ generateSettingsType: 'src/types/settings.generated.ts' });
```

The option defaults to `false` and only writes to disk when the generated content changes, so watch mode does not trigger rebuild loops.

You can also run `juuno-generate-settings-type` on demand to generate `Settings` (and `OverlaySettings` when `overlay.settings` is declared) from a 6.x `src/manifest.json`:

```bash
npx juuno-generate-settings-type
# Or specify custom paths:
npx juuno-generate-settings-type src/manifest.json src/settings.generated.ts
```

When the schema uses `$ref` fields, the generated file imports `MediaRef` from `@juuno-sdk/app` and `RichTextDocument` from `@juuno-sdk/ui`. You can also import `generateSettingsType(manifestPath)` directly from `@juuno-sdk/vite-plugin`.

### An overlay

```json
{
  "overlay": {
    "settings": {
      "opacity": { "type": "integer", "default": 100, "required": true }
    },
    "fit": true,
    "box": { "lockAspectRatio": false }
  }
}
```

- `overlay.settings` lists the overlay's own settings in the same format as top-level `settings` (5.x uses `overlay.config`). Write `"settings": {}` for an overlay with no settings.
- `overlay.fit` and `overlay.box` say how a placement of the overlay can be sized. Write one or both:
  - `"fit": true` means the overlay can size itself to what it renders, like CSS `fit-content`. Omit it when the overlay cannot.
  - `box` means the user can drag the overlay as a box. `lockAspectRatio` is required: `true` keeps proportions when dragging a handle, and `false` lets width and height change independently.
  - A new placement starts fitted when `fit` is on, and as the box when it is not. Include `width` and `height` in whole screen pixels on `box` only when `fit` is omitted.

Examples of the three sizing combinations:

```json
{ "settings": {}, "fit": true }
{ "settings": {}, "box": { "width": 400, "height": 300, "lockAspectRatio": true } }
{ "settings": {}, "fit": true, "box": { "lockAspectRatio": false } }
```

## What the build writes

`vite build` writes `dist/`:

- Each entry as an ES module with hashed filenames, split CSS, and a source map.
- Bundled font files (`.woff2`, `.woff`, `.ttf`, `.otf`) as separate files beside the bundle with relative URLs (`base: './'`), rather than base64 data URIs inside CSS.
- The icon file (and any 5.x `<code>.json` translation files).
- `manifest.json`: the release manifest containing metadata, entry files in `resources`, built `settings` (or 5.x `config`) and `overlay` schemas, `icons`, and `build_info`.

The build reads its contract from the installed SDK (`@juuno-sdk/app` for 6.x, `@juuno-sdk/app-sdk` for 5.x):

- The modules that the host serves through its import map stay external (`vue`, `@juuno-sdk/app`, and `@juuno-sdk/vue` on 6.x; `vue` and `@juuno-sdk/app-sdk/*` sub-paths on 5.x). `@juuno-sdk/ui` is bundled into the app.
- `build.target` comes from the SDK's `screenTarget` (screens' oldest supported browser).
- `build.cssTarget` defaults to `['chrome99', 'edge99', 'firefox114', 'safari16.4', 'ios16.4']` so stylesheets work on both screens and CMS Safari 16.4+.

## Checks

The build stops with an error that names the file and the fix when:

- `src/player/index.ts` or `src/player/index.js` does not exist.
- A 6.x app contains `src/preview/`, `src/thumbnail/`, or `src/settings/` (use `src/settings-form/`).
- The manifest has no `id`, `name`, or `version`, or `sdk_version` is not `major.minor` such as `"6.0"`.
- A 6.x manifest declares `config`, `overlay.config`, `defaultMeta`, or `translations`, or a 5.x manifest declares `settings`, `overlay.settings`, or both `config` and `defaultMeta`.
- `overlay` has no `settings` (6.x) or `config` (5.x), has neither `fit` nor `box`, has unknown keys, or has invalid `fit`/`box` sizing.
- The manifest declares `overlay` without both `src/overlay/` and `src/overlay-settings-form/`, or either entry exists without `overlay` in the manifest.
- A `$ref` field points to an unsupported schema, has keywords other than `description` and `deprecated`, or sets `"required": true`.
- An emitted CSS file still contains an inlined `data:font/` URI.
- The manifest declares `icons` by hand, or the icon (or 5.x translation) file does not exist.
- `sdk_version` is above the installed SDK's `major.minor` or below its `screenTargetSince`.
- More than one Vue plugin applies to an environment on 6.x (or not exactly one on 5.x).
- `generateSettingsType` is enabled with a 5.x manifest, a 6.x manifest that declares no `settings`, or an empty path string.

Unknown top-level keys in `src/manifest.json` (other than `$schema`) emit a build warning naming each ignored key without failing the build.
