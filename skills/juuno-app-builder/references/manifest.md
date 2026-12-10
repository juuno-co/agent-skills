## 2. `src/manifest.json` Schema Rules

```json
{
  "id": "my-app",
  "name": "My App",
  "version": "1.0.0",
  "sdk_version": "6.0",
  "icon": "icon.svg",
  "settings": {
    "headline": { "type": "string", "default": "Welcome", "required": true },
    "accentColor": { "type": "string", "default": "#2563eb", "required": true },
    "theme": {
      "type": "string",
      "enum": ["light", "dark"],
      "default": "dark",
      "required": true
    },
    "items": {
      "type": "array",
      "default": [],
      "required": true,
      "items": {
        "type": "object",
        "properties": {
          "title": { "type": "string", "required": true },
          "featured": { "type": "boolean", "default": false, "required": true }
        }
      }
    },
    "heroImage": { "$ref": "https://api.juuno.co/schemas/media-ref.json" },
    "body": { "$ref": "https://api.juuno.co/schemas/rich-text.json" }
  },
  "overlay": {
    "settings": {
      "opacity": { "type": "integer", "default": 100, "required": true }
    },
    "fit": true,
    "box": { "lockAspectRatio": false }
  }
}
```

- **Required top-level keys:** `id`, `name`, `version`, `sdk_version` (`"6.0"`), `icon` (`.svg`, `.png`, `.webp`, `.jpg`, or `.jpeg` beside the manifest), and `settings`. Optional copied metadata keys: `short_name`, `description`, `author`, `homepage`, `help_url`. `$schema` is accepted for editors and stripped silently; any other unknown top-level key logs a build warning and is dropped from `dist/manifest.json`.
- **Forbidden 5.x keys:** `config`, `overlay.config`, `defaultMeta`, `translations`, and hand-written `icons` all fail the build and `juuno-cli deploy`.
- **Per-property `"required": true` only:** Mark required fields with `"required": true` directly on each property (including inside nested `items.properties` of arrays/objects). Top-level required properties must also declare `"default"`. Never write a JSON Schema `"required": ["headline"]` array or `"additionalProperties"` on an object; `@juuno-sdk/vite-plugin` generates both and throws if you write them.
- **Allowed `$ref` targets:** Only `https://api.juuno.co/schemas/media-ref.json` and `https://api.juuno.co/schemas/rich-text.json`. Neither may set `"required": true` (no default exists), and only `description` and `deprecated` may appear beside `$ref`. Always handle absent `$ref` values in your app.
- **Overlay rules:** Declaring `overlay` requires both `src/overlay/index.{ts,js}` and `src/overlay-settings-form/index.{ts,js}`, `overlay.settings` (use `{}` if empty), and at least one sizing mode:
  - Fitted only: `{ "settings": {}, "fit": true }`
  - Draggable box only (requires integer `width` and `height` start pixels): `{ "settings": {}, "box": { "width": 400, "height": 300, "lockAspectRatio": true } }`
  - Both (starts fitted, so omit `width` and `height`): `{ "settings": {}, "fit": true, "box": { "lockAspectRatio": false } }`
- **Type generation:** Run `npx juuno-generate-settings-type` after every `src/manifest.json` edit to regenerate `src/settings.generated.ts` (`Settings` and `OverlaySettings`). Never hand-edit the generated file.
- **Immutable releases and schema evolution:** `id` is permanently bound to the registered Juuno app record. Every deploy requires a higher semver `version`; rollbacks republish older code under a higher version. Never remove a `required: true` field, change a field's type, or narrow an enum; the backend rejects breaking schema changes and backfills new required fields on existing scenes during deploy (`filling`).
