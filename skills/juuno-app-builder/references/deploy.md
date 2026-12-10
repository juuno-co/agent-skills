## 6. Local Testing and Deploying

Always split work into **Phase A (local build and visual preview)** and **Phase B (publish only after user sign-off)** so you iterate locally without burning immutable release versions.

### Phase A: Scaffold, verify, and preview locally (`juuno-sim`)

1. Scaffold a new project with the CLI (no Juuno repo clone needed):

```bash
npx @juuno-sdk/cli init my-app --name "My App" --template vue --yes
```

2. After editing `src/manifest.json`, regenerate settings types:

```bash
npm run generate:settings
```

3. Run deterministic local verification:

```bash
npx @juuno-sdk/cli verify --json
```

`verify` checks `src/manifest.json`, runs `type-check` and `build`, validates `dist/manifest.json` on contract `6.0`, checks declared bundle files and source maps, and rejects inlined `data:font/` URLs.

4. Start the local simulator:

```bash
npx juuno-sim
# With a local or stage Worker backend:
npx juuno-sim --backend-url http://localhost:8787 --scene-idx my-scene-1
```

`juuno-sim` runs `vite build --watch` and serves the real `dist/` bundle at `http://localhost:5004`. It includes:

- View switcher (`screen`, `preview`, `thumbnail`) and locale switcher in the toolbar.
- Player tab and Config tab (for the settings form) with live `canSave` state and reason banner.
- Built-in mock media picker (sample image, video, and multi-page document fixtures) and simulated connection picker.
- Offline schema default materialization from `dist/manifest.json` (pass `--api-url` only when testing against a specific API).

**Simulator tips for agents:**

- Because `juuno-sim` keeps a live-reload SSE stream open on `/@reload`, headless browser checks should wait for the `load` event (not `networkidle`).
- The settings form renders on the **Config** tab while the player renders on the **Player** tab.
- While `juuno-sim` is running (`vite build --watch`), pass `--skip-build` to `verify` (`npx @juuno-sdk/cli verify --skip-build --json`) so it validates the simulator's built `dist/` without colliding on the Vite build.
- Pause after verifying in `juuno-sim` and let the user inspect `http://localhost:5004` before registering or deploying.

### Phase B: Register, deploy, and preview on a real screen

Only run Phase B after the user approves the preview and confirms the target environment (`production` or `stage`).

1. Run a clean final verification (with `juuno-sim` stopped, or with `--skip-build` on a fresh simulator build):

```bash
npx @juuno-sdk/cli verify --json
```

2. Register the Private app once (if new):

```bash
npx @juuno-sdk/cli register my-app --name "My App"
```

3. Bump `version` in `src/manifest.json` for subsequent releases, rebuild, and deploy:

```bash
npm run build
npx @juuno-sdk/cli deploy
npx @juuno-sdk/cli info my-app
```

4. Push the `LIVE` release to your developer preview screen (works immediately for Private apps without adding to a playlist):

```bash
npx @juuno-sdk/cli preview <app_idx> --version <version> --contract 6.0 --workspace <workspace_idx>
```

To add a newly registered Private app as a normal playlist scene (`scene_add`), first enable it for the account in Juuno Settings -> Apps.

If the app has a Worker backend, deploy it with `npx juuno-cli deploy-backend` from the worker directory.
