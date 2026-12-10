---
name: juuno-app-builder
description: Build, preview, verify, and publish Juuno digital signage apps using App SDK v6 (contract 6.0). Use when a user asks to create, edit, test, debug, or deploy a Juuno external app or overlay.
---

# Juuno App Builder (App SDK v6)

Build Juuno digital signage apps on contract `6.0` with zero repository cloning.

Always follow the two-phase workflow: finish **Phase A (local build and live preview)** and wait for explicit user visual sign-off before running **Phase B (register and publish)**.

## Phase A: Local build and live preview (default)

1. **Scaffold locally** (Node 22+ and npm, no Juuno login):
   ```bash
   npx @juuno-sdk/cli init <slug> --name "<Name>" --template vue --yes
   ```
   Add `--template vanilla` for plain TypeScript, `--overlay` for an overlay surface, or `--with-backend` for a Cloudflare Worker backend.
2. **Read only the references you need** (progressive disclosure):
   - [references/mental-model.md](references/mental-model.md): runtime surfaces, Vite entry paths, package boundaries, browser targets.
   - [references/manifest.md](references/manifest.md): `src/manifest.json` contract `6.0` rules and built-in `$ref` schemas.
   - [references/player.md](references/player.md): player and overlay lifecycles, `usePlayback`, media, bundled fonts.
   - [references/settings.md](references/settings.md): settings forms, composables, `useCanSave`, connections, i18n.
   - [references/ui-components.md](references/ui-components.md): `@juuno-sdk/ui` form controls, slideshow, RichText, tokens.
   - [references/vite-plugin.md](references/vite-plugin.md): `@juuno-sdk/vite-plugin` build contract and settings typegen.
   - [references/backend.md](references/backend.md): Cloudflare Workers-for-Platforms backend SDK, D1 migrations, auth.
   - [references/deploy.md](references/deploy.md): `juuno-sim`, `verify`, registration, deploy, and developer preview screen.
   When `juuno-docs` MCP (`https://app.juuno.co/mcp/docs`, no auth) is connected, you can also call `developer_sdk_guide` and `developer_sdk_docs` for live versions and docs.
3. **Implement the app**: never use 5.x APIs (`@juuno-sdk/app-sdk`, `config`, `defaultMeta`, `translations`, `icons`, `overlay.config`). Edit `src/manifest.json`, run `npm run generate:settings`, then implement `src/player/index.ts` and optional surfaces.
4. **Verify deterministically**: run `npx @juuno-sdk/cli verify --json` (pass `--skip-build` if `juuno-sim` is already watching `dist/`).
5. **Launch the simulator and visually verify**: run `npm run dev` (`http://localhost:5004`). In headless browser checks, wait for `load` (not `networkidle`, because `/@reload` keeps an SSE stream open) and check both Player and Config tabs with zero console errors. Pause here for user visual sign-off before Phase B.

## Phase B: Publish (only after user sign-off)

Confirm the target environment (`production` at `https://app.juuno.co/mcp` or `stage` at `https://app.stage.juuno.co/mcp`), then:
1. Run a final `npx @juuno-sdk/cli verify --json` (or `--skip-build` against a fresh simulator build).
2. Register once via MCP `developer_app_register` or `npx @juuno-sdk/cli register <slug> --name "<Name>"`.
3. Deploy via `npx @juuno-sdk/cli deploy` (or MCP `developer_app_release_claim`, ZIP upload, `developer_app_release_finalize`, poll `developer_app_release_status` until `LIVE`).
4. Push to the developer preview screen via MCP `developer_screen_preview_push` or `npx @juuno-sdk/cli preview <app_idx> --version <version> --contract 6.0 --workspace <workspace_idx>`. To add a newly registered Private app to a normal playlist (`scene_add`), first enable it for the account in Juuno Settings -> Apps.

## Current App SDK v6 packages

| Package | Version |
| :--- | :--- |
| `@juuno-sdk/app` | `6.1.0` |
| `@juuno-sdk/vue` | `6.0.0` |
| `@juuno-sdk/ui` | `6.1.0` |
| `@juuno-sdk/vite-plugin` | `2.2.0` |
| `@juuno-sdk/simulator` | `3.1.0` |
| `@juuno-sdk/cli` | `4.8.0` |
| `@juuno-sdk/app-backend-sdk` | `0.6.0` |
