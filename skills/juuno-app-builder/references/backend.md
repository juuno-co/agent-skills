## 5. App Backends

### Frontend calls (`fetchBackendJson`)

Use `fetchBackendJson<T>(ctx.backend, path, init)` from `@juuno-sdk/app` instead of hand-writing status checks and JSON parsing around `ctx.backend.fetch`. Always pass a relative path (never hardcode an origin or attach auth tokens: the host proxies relative paths, injects a short-lived user app token on settings forms, and sends unauthenticated calls from screens).

```ts
// src/api.ts
import {
  BackendHttpError,
  BackendUnavailableError,
  fetchBackendJson,
  type Backend,
} from '@juuno-sdk/app';

export interface BoardData {
  items: { id: string; title: string }[];
}

export async function loadBoard(
  backend: Backend,
  sceneId: string,
  signal?: AbortSignal,
): Promise<BoardData | null> {
  try {
    return await fetchBackendJson<BoardData>(
      backend,
      `/scenes/${encodeURIComponent(sceneId)}/board`,
      { signal },
    );
  } catch (error) {
    if (error instanceof BackendUnavailableError) {
      // Simulator or environment without a backend configured.
      return null;
    }
    if (error instanceof DOMException && error.name === 'AbortError') {
      return null;
    }
    if (error instanceof BackendHttpError) {
      if (error.status === 409 || error.status === 412) {
        // 409: scene not connected; 412: scene switched to another connection.
        return null;
      }
    }
    throw error;
  }
}
```

`fetchBackendJson` returns `undefined` on `204 No Content` or an empty 2xx body, extracts `{ error }` (or `{ message }`) on non-2xx into `BackendHttpError.message` with parsed JSON or raw text on `err.body`, and lets `BackendUnavailableError` and `AbortError` propagate unchanged.

### Cloudflare Worker backend (`@juuno-sdk/app-backend-sdk`)

```ts
// worker/src/index.ts
import {
  bearerToken,
  ConnectionChangedError,
  createAppBackend,
  createAuthorizer,
  createConnectionReader,
  HttpError,
  json,
  SceneNotConnectedError,
  type Migration,
  type PlatformEnv,
} from '@juuno-sdk/app-backend-sdk';

export interface Env extends PlatformEnv {
  DB: D1Database;
}

const SCRIPT = 'my-app';

const MIGRATIONS: readonly Migration[] = [
  {
    version: 1,
    statements: [
      'CREATE TABLE IF NOT EXISTS items (scene_idx TEXT NOT NULL, title TEXT NOT NULL)',
    ],
  },
];

const authorize = createAuthorizer({ script: SCRIPT, appType: 'my-app' });
const provider = createConnectionReader({
  script: SCRIPT,
  provider: 'my-provider',
});

export default createAppBackend<Env>({
  script: SCRIPT,
  migrations: MIGRATIONS,
  onSceneDeleted: async (event, env) => {
    await env.DB.prepare('DELETE FROM items WHERE scene_idx = ?')
      .bind(event.scene)
      .run();
  },
  route: async ({ request, path, url, env }) => {
    const match = /^\/scenes\/([^/]+)\/board$/.exec(path);
    if (!match) {
      return null;
    }
    const sceneIdx = decodeURIComponent(match[1]);

    if (request.method === 'GET') {
      const connectionId = url.searchParams.get('connectionId') ?? undefined;
      try {
        const data = await provider.read<{ items: unknown[] }>(
          env,
          sceneIdx,
          '/board',
          { maxAge: 300, staleWhileRevalidate: 300, connectionId },
        );
        return json(data);
      } catch (err) {
        if (
          err instanceof SceneNotConnectedError ||
          err instanceof ConnectionChangedError
        ) {
          throw err; // Propagates as 409 or 412 JSON via createAppBackend.
        }
        throw err;
      }
    }

    if (request.method === 'POST') {
      const caller = await authorize(env, sceneIdx, bearerToken(request));
      if (!caller.can_manage) {
        throw new HttpError(403, 'forbidden');
      }
      const body = (await request.json()) as { title?: string };
      if (!body.title) {
        throw new HttpError(400, 'title is required');
      }
      await env.DB.prepare('INSERT INTO items (scene_idx, title) VALUES (?, ?)')
        .bind(sceneIdx, body.title)
        .run();
      return json({ ok: true }, 201);
    }

    return null;
  },
});
```

- **`createAppBackend` handles platform plumbing:** `OPTIONS` CORS preflight, `GET /_health`, `POST /_migrate`, `POST /_internal/events` (when `onSceneDeleted` is set), leading `/{script}` path normalisation, and `HttpError` / `500` JSON responses.
- **Public reads, authorized writes:** Player calls carry no user token because screens run unattended. Always call `authorize(env, sceneIdx, bearerToken(request))` on every route that mutates state or returns private CMS-only data.
- **Never store provider secrets:** Read and write third-party APIs via `createConnectionReader`. Pass `connectionId` when saved data depends on a specific account so account swaps throw `ConnectionChangedError` (`412`).
- **Deploy backends through Juuno:** Always run `npx juuno-cli deploy-backend`, never `wrangler deploy`, so Juuno provisions D1/KV bindings, injects platform secrets, and runs `/_migrate`.

---

# @juuno-sdk/app-backend-sdk

The platform contract that every Juuno **app backend** implements on Cloudflare Workers for Platforms. It is the backend counterpart to `@juuno-sdk/app` (App SDK v6 for external apps; legacy 5.x apps use `@juuno-sdk/app-sdk`).

Everything in this package implements a contract defined by Juuno's platform: the `_migrations` table, atomic batch-per-migration runs, the `X-Juuno-Migrate-Token` header, platform bindings, scene authorization, provider connections, media ingest, readiness reporting, and platform events.

The package has no Juuno-internal runtime dependencies and no app-specific logic. Its only type dependency is `@cloudflare/workers-types` alongside the Cloudflare Workers runtime.

## Installation

```bash
npm install @juuno-sdk/app-backend-sdk
npm install --save-dev @cloudflare/workers-types
```

Inside the Juuno monorepo, depend on `"@juuno-sdk/app-backend-sdk": "workspace:*"`.

Because the declarations reference Workers runtime types such as `D1Database`, include `@cloudflare/workers-types` in your `tsconfig.json` `types` array.

## Quick start

```ts
import {
  createAppBackend,
  json,
  type PlatformEnv,
} from '@juuno-sdk/app-backend-sdk';

import { MIGRATIONS } from './migrations';

export interface Env extends PlatformEnv {
  DB: D1Database; // narrow to required when the app uses D1
  MY_API_KEY?: string;
}

export default createAppBackend<Env>({
  script: 'my-app',
  migrations: MIGRATIONS,
  onSceneDeleted: async (event, env) => {
    await env.DB.prepare('DELETE FROM items WHERE scene_idx = ?')
      .bind(event.scene)
      .run();
  },
  route: async ({ request, path, env }) => {
    if (request.method === 'GET' && path === '/items') {
      return json({ items: [] });
    }

    // Returning null or undefined responds with 404 Not Found.
    return null;
  },
});
```

`createAppBackend` handles `OPTIONS` CORS preflight, `GET /_health`, `POST /_migrate`, `POST /_internal/events` (when `onSceneDeleted` is set), `/{script}` path normalisation, and `HttpError` / `500` JSON responses.

## Exports

| Export                                                                   | Purpose                                                                                                                              |
| ------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `createAppBackend`, `AppBackendOptions`, `AppBackendRequest`             | Worker `fetch` shell with CORS preflight, `/_health`, `/_migrate`, `/_internal/events`, path normalisation, and error handling       |
| `createPlatformRoutes`                                                   | Low-level `GET /_health` and `POST /_migrate` handler for custom Worker shells                                                       |
| `createAuthorizer`, `bearerToken`                                        | Ask Juuno whether a user may manage a scene                                                                                          |
| `verifyAppToken`, `AppTokenClaims`                                       | Verify an app token locally against Juuno's JWKS                                                                                     |
| `createConnectionReader`                                                 | Read or write a provider through a scene's Connection with shared caching                                                            |
| `createCredentialVendor`, `SceneNotConnectedError`                       | Vend a provider token for a scene (for providers not yet on Connection proxy)                                                        |
| `createReadinessReporter`, `SceneNotFoundError`                          | Report whether a scene has content ready to play                                                                                     |
| `createMediaIngest`, `MediaIngestAsset`, `MediaIngestCurrentAsset`       | Push app-generated files into Juuno's media library and read the current asset by scene                                              |
| `createEventRoute`, `SceneDeletedEvent`                                  | Low-level `POST /_internal/events` handler for custom Worker shells (wired automatically by `createAppBackend` via `onSceneDeleted`) |
| `applyMigrations`, `currentSchemaVersion`, `Migration`                   | Forward-only D1 migration runner                                                                                                     |
| `PlatformEnv`                                                            | Platform bindings (`DB`, `JUUNO_API_URL`, `JUUNO_CONNECTIONS_URL`, `JUUNO_PLATFORM_SECRET`, `JUUNO_MIGRATE_TOKEN`, `JUUNO_APP_IDX`)  |
| `json`, `CORS`, `HttpError`, `normalisePath`, `secretEquals`, `safeText` | HTTP and path helpers                                                                                                                |

## Authorizing a write

Reads on an app backend are public because the scene `idx` is the capability. Writes ask Juuno first:

```ts
const authorize = createAuthorizer({
  script: 'my-app',
  appType: 'my-app-type',
});

const caller = await authorize(env, sceneIdx, bearerToken(request));
// caller.user_idx: record this against whatever the write changes
```

`authorize` throws `HttpError` on refusal so routes can let it propagate:

- `401`: missing or rejected user token
- `403`: caller cannot manage this scene, or the scene belongs to another app
- `404`: no such scene
- `429`: rate limited by Juuno
- `502`: Juuno unreachable or unexpected response
- `503`: `JUUNO_PLATFORM_SECRET` is not bound

Keep the `appType` option set to your app's registered type. Juuno enforces the same ownership check server-side, and `createAuthorizer` asserts it client-side as well.

## Checking an app token

A v6 app's settings form requests a short-lived ES256 app token from Juuno and sends it as a bearer token. When a route only needs to know that a signed-in user of this app is calling, verify the token locally against Juuno's JWKS (`/.well-known/jwks.json` at the origin of `JUUNO_API_URL`):

```ts
const caller = await verifyAppToken(env, bearerToken(request));
// caller.user_idx, caller.company_idx
```

`verifyAppToken` checks the ES256 signature, `nbf`/`exp` lifetime, and `aud === env.JUUNO_APP_IDX`. It throws `HttpError` (`401` invalid or missing token, `502` JWKS fetch failed, `503` `JUUNO_APP_IDX` not bound). `JUUNO_APP_IDX` is optional on `PlatformEnv` because not all deployments bind it yet; until it is bound for your script, use `createAuthorizer`. Writes that mutate a scene still require `createAuthorizer`.

## Reading a provider

An app backend that displays a customer's third-party data never stores the customer's credential and never calls the provider directly. It reads through the Connection attached to the scene, stating freshness per read:

```ts
const roller = createConnectionReader({ script: 'my-app', provider: 'roller' });

const venue = await roller.read<Venue>(env, sceneIdx, '/venues/me', {
  maxAge: 24 * 60 * 60,
});

const board = await roller.read<Availability>(
  env,
  sceneIdx,
  `/product-availability?Date=${date}`,
  { maxAge: 300, staleWhileRevalidate: 300, invalidateOn: ['booking'] },
);
```

The path and query are forwarded verbatim and the response body is returned as JSON for the app to parse. Declare `JUUNO_CONNECTIONS_URL` as a worker variable alongside `JUUNO_API_URL`.

When a provider requires its own account ID in subsequent paths, or when your app's grant allows writes (`POST`, `PUT`, `DELETE`, never cached), use `request`:

```ts
const ugc = createConnectionReader({ script: 'my-app', provider: 'ugc' });

const { providerAccountId } = await ugc.request<Me>(env, sceneIdx, '/v1.2/me', {
  maxAge: 60 * 60,
});

const pages = await ugc.read<Page[]>(
  env,
  sceneIdx,
  `/v1.2/connections/${providerAccountId}/facebook-pages`,
);

await ugc.request(env, sceneIdx, '/v1.2/feeds', {
  method: 'POST',
  body: new URLSearchParams({ name }),
});
```

`providerAccountId` is `null` when the Connection represents a whole account. A write that returns an empty body (such as `204`) resolves with `data: null`.

`read` and `request` throw `HttpError`: `404` no such scene, `409` `SceneNotConnectedError` (actionable by the customer), `403` missing grant or undeclared method, `429` provider rate limit, `502` provider failure or wiring error, `503` missing platform secret or `JUUNO_CONNECTIONS_URL`.

## Reporting readiness

An app backend registered to report readiness controls when its scenes become playable (`setup_required` until reported otherwise). Unregistered backends receive `403`.

```ts
const reportReadiness = createReadinessReporter({
  script: 'my-app',
});

try {
  await reportReadiness(env, sceneIdx, { status: 'available' });
} catch (err) {
  if (err instanceof SceneNotFoundError) {
    // Juuno confirmed this scene no longer exists; safe to delete app data for it.
  }
  throw err;
}
```

Only Juuno's explicit `"Scene not found"` 404 becomes `SceneNotFoundError`. Any other 404 (for example a wrong `JUUNO_API_URL` or an undeployed endpoint) collapses to `502` so callers never wipe data on wiring errors. `403`, `422`, and `429` pass through with their status codes.

## Putting a file into the media library

An app backend that produces a file for a scene hands Juuno a download URL keyed by an app-owned key (at most 128 characters). One key in one workspace maps to one asset, so subsequent files for the same key replace the asset's media while the old file keeps playing until the new one finishes processing:

```ts
const media = createMediaIngest({ script: 'my-app' });

// Read the current asset attached to a scene or zone scene for this app:
const current = await media.current(env, sceneIdx);
// current?.key, current?.conversion_status, current?.export_failure_reason

// In the request handler that starts the work, capture the authorized user.
const caller = await authorize(env, sceneIdx, bearerToken(request));

// Later, for example in a Durable Object alarm:
await media.exporting(env, sceneIdx, { key, user_idx: caller.user_idx });
await media.finished(env, sceneIdx, {
  key,
  user_idx: caller.user_idx,
  url: exportUrl,
  name: 'Summer sale',
});
// Or if export failed:
await media.failed(env, sceneIdx, {
  key,
  user_idx: caller.user_idx,
  reason: 'Could not export the design.',
});
```

`current` resolves to `{ idx, key, conversion_status, export_failure_reason, published_generation }` or `null` when no asset for this app is attached to the placement (`scene_...` or `zone_scene_...`). Each write method resolves to `{ idx, conversion_status, published_generation }` or `null` when the key has no asset yet. `exporting` and `failed` update only keys that already have an asset. `finished` queues Juuno's download and attaches the asset to the scene on first publish.

Calls throw `HttpError`: `403` scene belongs to another app or user cannot manage it, `404` `SceneNotFoundError`, `422` rejected payload, `429` rate limited, `502` Juuno unreachable, `503` missing platform secret.

## Events from Juuno

Juuno delivers lifecycle events via a Cloudflare Queue to `POST /_internal/events`. Pass `onSceneDeleted` to `createAppBackend` (or mount `createEventRoute` directly in a custom Worker shell) to subscribe; no registration step is needed, because scripts without the route answer `404`, which acknowledges no interest:

```ts
export default createAppBackend<Env>({
  script: 'my-app',
  onSceneDeleted: async (event, env) => {
    await env.DB.prepare('DELETE FROM items WHERE scene_idx = ?')
      .bind(event.scene)
      .run();
  },
  route: ({ request, path, env }) => handleAppRoutes(request, path, env),
});
```

- `scene.deleted` carries `script`, `scene` (the public playlist or zone scene `idx`), and `occurredAt` (ISO 8601 timestamp). Playlist scene deletes arrive after the five-minute CMS undo window; zone scene deletes arrive immediately.
- Returning cleanly responds `204`. Throwing causes the queue to retry (do not throw a `404` `HttpError` from a handler, because `404` is treated as "no event route" and drops the event). Unknown event types respond `204` without invoking a handler.
- Delivery is **at least once** and **unordered**. Make handlers idempotent (deleting rows that are already gone must succeed).

## Long work

Background work that outlives a request runs in a SQLite-backed Durable Object alarm in your worker script. Declare top-level `migrations` and per-environment `durable_objects` bindings in `wrangler.jsonc`:

```jsonc
"migrations": [{ "tag": "v1", "new_sqlite_classes": ["ExportJob"] }],
"env": {
  "stage": {
    "durable_objects": {
      "bindings": [{ "name": "EXPORT_JOBS", "class_name": "ExportJob" }]
    }
  }
}
```

Keep every migration step in `wrangler.jsonc` in order. The platform rejects `new_classes` (legacy KV storage) and bindings with `script_name` or `environment`. Cloudflare retries alarms that throw, so each alarm step must be idempotent.

When stage and prod dispatch namespaces share one Cloudflare account, Cloudflare scopes Durable Object namespace names (`<script>_<class>`) across the whole account and rejects a prod deploy with error `10065` if both environments use the same class name. Export a distinct subclass for prod (for example `export class ExportJobProd extends ExportJob {}`) and override both `durable_objects` and `migrations` inside `env.prod` with that class name.

## Migrations

`applyMigrations` runs each pending migration as a single D1 `batch()` combining its SQL statements and the `_migrations` version insert. If any statement fails, the whole batch rolls back and leaves the stored version unchanged so failed deploys are safe to retry. Migration versions must be unique positive safe integers and are forward-only: append new migrations instead of editing shipped ones.

## Security

- Always use `secretEquals` for constant-time credential comparison instead of `===`.
- A Cloudflare Worker has no private network behind it (Cloudflare blocks fetches to `169.254.169.254`, private IP ranges, and `localhost` with HTTP 403 / error code 1003), so custom URL blocklists on user-supplied fetch URLs are unnecessary.
