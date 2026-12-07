---
name: cloudflare-development
description: Cloudflare Workers, Static Assets, KV, D1, R2, Durable Objects, and Pages development best practices using the cf CLI. Use when building, configuring, testing, or deploying Cloudflare edge applications.
metadata:
  maintainer: Mindrally
  source: https://github.com/Mindrally/skills
---

# Cloudflare Development Best Practices

## Overview

This skill provides guidelines for developing applications on Cloudflare's edge platform, starting with Cloudflare Workers (APIs, static sites, and full-stack apps) using the [`cf` CLI](https://developers.cloudflare.com/cf/) and [`cloudflare.config.ts`](https://developers.cloudflare.com/cf/projects/cloudflare-config/), alongside KV storage, D1 databases, R2 object storage, Durable Objects, and Cloudflare Pages.

## Core Principles

- Default to **Cloudflare Workers** (with [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) and `@cloudflare/vite-plugin`) for new APIs, static sites, SPAs, and full-stack applications
- Use the [`cf` CLI](https://developers.cloudflare.com/cf/) and automatic configuration (`cf init` / `cf init .`) for new and unconfigured projects; keep Wrangler for existing projects that already have `wrangler.jsonc` or `wrangler.toml` until migrated with `cf migrate`
- Write lightweight, fast code optimized for edge execution and minimal cold start times
- Use appropriate storage solutions for each use case (KV, D1, R2, Durable Objects)
- Follow security best practices for edge computing

## Cloudflare Workers Guidelines

### Getting Started with the cf CLI

Install `cf` globally (`npm install --global cf`, Node.js 22.18+) or run it with `npx cf`. Start with automatic configuration instead of writing config files by hand:

```bash
# Scaffold a new Worker with cloudflare.config.ts, @cloudflare/vite-plugin, and tests
cf init my-worker

# Auto-configure an existing framework or static project (generates cloudflare.config.ts)
cf init .

# Develop locally and deploy
cf dev
cf deploy
```

- **Static site builders and prebuilt output**: Build first (for example, `npm run build`), then run `cf init .` and `cf deploy`, or deploy a built static directory directly with `cf deploy ./dist` (or `./public`, `./site`).
- **Git-connected CI/CD**: Connect your repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/), which also auto-configures repositories without a config file.
- **Next.js on Workers**: Use [vinext](https://vinext.dev/) ([Next.js on Cloudflare Workers](https://developers.cloudflare.com/workers/framework-guides/web-apps/nextjs/)) — run `cf init .` (Next.js 16+), or `npx vinext init` and `npx @vinext/cloudflare deploy` (or `cf deploy ./out` for static exports).
- **Command discovery**: Use `cf cli search "<describe task>"` and `cf schema <command>` instead of guessing API flags.

### Basic Worker Structure
```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    try {
      const url = new URL(request.url);

      // Route handling
      if (url.pathname === '/api/data') {
        return handleApiRequest(request, env);
      }

      return new Response('Not Found', { status: 404 });
    } catch (error) {
      console.error('Worker error:', error);
      return new Response('Internal Server Error', { status: 500 });
    }
  },
} satisfies ExportedHandler<Env>;
```

### Environment Types
`@cloudflare/vite-plugin` (during `cf dev` / `cf build`) and `cf workers types` generate `.cloudflare/types/index.d.ts` automatically from `cloudflare.config.ts`, providing a typed global `Env`:

```typescript
// Generated in .cloudflare/types/index.d.ts from cloudflare.config.ts bindings
interface Env {
  MY_KV: KVNamespace;
  MY_DB: D1Database;
  MY_BUCKET: R2Bucket;
  MY_DURABLE_OBJECT: DurableObjectNamespace;
  API_KEY: string;
}
```

### Best Practices
- Use TypeScript for type safety and include `".cloudflare/types"` in `tsconfig.json`
- Handle errors at the edge appropriately
- Implement proper request validation
- Use `ctx.waitUntil()` for background tasks
- Minimize external API calls when possible

## Project Configuration (cloudflare.config.ts)

`cf init` and `cf init .` generate `cloudflare.config.ts` automatically. Set `"type": "module"` in `package.json` and install `cf` as a `devDependency` when importing from `cf/config`. Add `.cloudflare/` to `.gitignore`.

### Customizing Bindings, Exports, and Static Assets
```typescript
import { bindings, defineConfig, exports } from 'cf/config';
import * as entrypoint from './src/index.ts' with { type: 'cf-worker' };

export default defineConfig({
  worker: {
    name: 'my-worker',
    entrypoint,
    compatibilityDate: '2026-11-27',
    observability: { enabled: true },
    assets: {
      notFoundHandling: 'single-page-application', // or '404-page' for static sites
      runWorkerFirst: ['/api/*'],
    },
    env: {
      ENVIRONMENT: bindings.text('production'),
      MY_KV: bindings.kv({ id: '<KV_NAMESPACE_ID>' }),
      MY_DB: bindings.d1({ name: 'my-database', id: '<DATABASE_ID>' }),
      MY_BUCKET: bindings.r2({ name: 'my-bucket' }),
      MY_DURABLE_OBJECT: bindings.durableObject({
        worker: 'my-worker',
        exportName: 'MyDurableObject',
      }),
      API_KEY: bindings.secret(),
    },
    exports: {
      MyDurableObject: exports.durableObject({ storage: 'sqlite' }),
    },
  },
});
```

- `cloudflare.config.ts` does not have an `assets.directory` field; static assets come from Vite's client build (`@cloudflare/vite-plugin`), `cf init .`, or positional `cf deploy ./dist`.
- For multiple environments, pass a function to `defineConfig(({ mode }) => ({ ... }))` and select modes with `--mode <name>`.
- For existing Wrangler projects (`wrangler.jsonc` / `wrangler.toml` without `cloudflare.config.ts`), continue using Wrangler or migrate first with `cf migrate --dry-run` and `cf migrate` ([migration guide](https://developers.cloudflare.com/cf/wrangler/migrate/)).

## KV Storage Guidelines

### Usage Patterns
```typescript
// Writing to KV
await env.MY_KV.put('key', JSON.stringify(data), {
  expirationTtl: 3600, // 1 hour
  metadata: { version: '1.0' },
});

// Reading from KV
const value = await env.MY_KV.get('key', { type: 'json' });

// Listing keys
const list = await env.MY_KV.list({ prefix: 'user:' });
```

### Best Practices
- Use KV for read-heavy workloads with eventual consistency
- Set appropriate TTLs for cached data
- Use metadata for additional key information
- Implement cache invalidation strategies
- Be aware of KV's eventual consistency model

## D1 Database Guidelines

### Query Patterns
```typescript
// Parameterized queries (prevent SQL injection)
const results = await env.MY_DB
  .prepare('SELECT * FROM users WHERE id = ?')
  .bind(userId)
  .all();

// Batch operations
const batch = await env.MY_DB.batch([
  env.MY_DB.prepare('INSERT INTO logs (message) VALUES (?)').bind('log1'),
  env.MY_DB.prepare('INSERT INTO logs (message) VALUES (?)').bind('log2'),
]);

// First result only
const user = await env.MY_DB
  .prepare('SELECT * FROM users WHERE email = ?')
  .bind(email)
  .first();
```

### Schema Management
```sql
-- migrations/0001_initial.sql
CREATE TABLE users (
  id INTEGER PRIMARY KEY AUTOINCREMENT,
  email TEXT UNIQUE NOT NULL,
  name TEXT NOT NULL,
  created_at DATETIME DEFAULT CURRENT_TIMESTAMP
);

CREATE INDEX idx_users_email ON users(email);
```

### Best Practices
- Always use parameterized queries
- Create appropriate indexes
- Use batch operations for multiple writes
- Keep queries simple and efficient
- Use migrations for schema changes

## R2 Object Storage Guidelines

### Usage Patterns
```typescript
// Upload object
await env.MY_BUCKET.put('uploads/file.pdf', fileData, {
  httpMetadata: {
    contentType: 'application/pdf',
  },
  customMetadata: {
    uploadedBy: userId,
  },
});

// Download object
const object = await env.MY_BUCKET.get('uploads/file.pdf');
if (object) {
  return new Response(object.body, {
    headers: {
      'Content-Type': object.httpMetadata?.contentType || 'application/octet-stream',
    },
  });
}

// List objects
const list = await env.MY_BUCKET.list({ prefix: 'uploads/' });

// Delete object
await env.MY_BUCKET.delete('uploads/file.pdf');
```

### Best Practices
- Set appropriate content types
- Use multipart uploads for large files
- Implement proper access controls
- Use presigned URLs for direct client uploads
- Organize objects with logical prefixes

## Durable Objects Guidelines

### Implementation
```typescript
export class ChatRoom implements DurableObject {
  private state: DurableObjectState;
  private sessions: Map<WebSocket, { id: string }>;

  constructor(state: DurableObjectState, env: Env) {
    this.state = state;
    this.sessions = new Map();
  }

  async fetch(request: Request): Promise<Response> {
    const url = new URL(request.url);

    if (url.pathname === '/websocket') {
      const pair = new WebSocketPair();
      await this.handleSession(pair[1]);
      return new Response(null, { status: 101, webSocket: pair[0] });
    }

    return new Response('Not Found', { status: 404 });
  }

  async handleSession(webSocket: WebSocket) {
    webSocket.accept();

    webSocket.addEventListener('message', async (event) => {
      // Handle messages
    });

    webSocket.addEventListener('close', () => {
      this.sessions.delete(webSocket);
    });
  }
}
```

### Best Practices
- Use for coordination and stateful logic
- Implement proper WebSocket handling
- Use storage API for persistence
- Handle hibernation for cost optimization
- Design for single-point-of-coordination patterns

## Cloudflare Pages Guidelines

Use these patterns when maintaining an existing Cloudflare Pages project. For new static sites and full-stack applications, start with Cloudflare Workers and [Workers Static Assets](https://developers.cloudflare.com/workers/static-assets/) above.

### Project Structure
```
my-pages-project/
├── public/           # Static assets
├── functions/        # Pages Functions
│   ├── api/
│   │   └── [endpoint].ts
│   └── _middleware.ts
├── src/              # Application source
└── wrangler.toml     # Configuration
```

### Pages Functions
```typescript
// functions/api/users.ts
export const onRequestGet: PagesFunction<Env> = async (context) => {
  const users = await context.env.MY_DB
    .prepare('SELECT * FROM users')
    .all();

  return Response.json(users.results);
};

export const onRequestPost: PagesFunction<Env> = async (context) => {
  const body = await context.request.json();
  // Handle POST
  return Response.json({ success: true });
};
```

## Edge Security Best Practices

### Request Validation
```typescript
function validateRequest(request: Request): boolean {
  // Check content type
  const contentType = request.headers.get('Content-Type');
  if (request.method === 'POST' && !contentType?.includes('application/json')) {
    return false;
  }

  // Check origin (CORS)
  const origin = request.headers.get('Origin');
  if (origin && !ALLOWED_ORIGINS.includes(origin)) {
    return false;
  }

  return true;
}
```

### Authentication
```typescript
async function verifyAuth(request: Request, env: Env): Promise<boolean> {
  const authHeader = request.headers.get('Authorization');
  if (!authHeader?.startsWith('Bearer ')) {
    return false;
  }

  const token = authHeader.slice(7);
  // Verify JWT or API key
  return await verifyToken(token, env);
}
```

### Rate Limiting
```typescript
async function checkRateLimit(ip: string, env: Env): Promise<boolean> {
  const key = `ratelimit:${ip}`;
  const current = await env.MY_KV.get(key, { type: 'json' }) as number || 0;

  if (current >= 100) { // 100 requests per window
    return false;
  }

  await env.MY_KV.put(key, JSON.stringify(current + 1), {
    expirationTtl: 60, // 1 minute window
  });

  return true;
}
```

## Performance Optimization

### Caching Strategies
```typescript
// Cache API usage
const cache = caches.default;

async function handleRequest(request: Request): Promise<Response> {
  // Check cache
  const cached = await cache.match(request);
  if (cached) {
    return cached;
  }

  // Generate response
  const response = await generateResponse(request);

  // Cache response
  const cacheResponse = new Response(response.body, response);
  cacheResponse.headers.set('Cache-Control', 'public, max-age=3600');
  ctx.waitUntil(cache.put(request, cacheResponse.clone()));

  return cacheResponse;
}
```

### Background Processing
```typescript
export default {
  async fetch(request: Request, env: Env, ctx: ExecutionContext): Promise<Response> {
    // Respond immediately
    const response = Response.json({ status: 'accepted' });

    // Process in background
    ctx.waitUntil(processInBackground(request, env));

    return response;
  },
};
```

## Testing

### Local Development
```bash
# Start local development server (open /cdn-cgi/local/explorer to inspect local bindings and logs)
cf dev

# Pass server options such as a custom port
cf dev --port 8788

# Run with a specific mode (evaluates defineConfig(({ mode }) => ...))
cf dev --mode staging

# Regenerate TypeScript binding and runtime types in .cloudflare/types/index.d.ts
cf workers types

# Run supported resource commands against local state (.cloudflare/state/v3)
cf d1 migrations apply <DATABASE_ID> --local
cf kv keys list --namespace-id <NAMESPACE_ID> --local
```

### Unit Testing
Test Workers in the Workers runtime with `@cloudflare/vitest-plugin` (scaffolded by `cf init`):

```typescript
import { SELF } from 'cloudflare:test';
import { describe, expect, it } from 'vitest';

describe('Worker', () => {
  it('returns 200 for valid request', async () => {
    const response = await SELF.fetch('https://example.com/api/health');
    expect(response.status).toBe(200);
  });
});
```

## Deployment

### Production Deployment
```bash
# Build, validate, and deploy
cf deploy

# Deploy a prebuilt static output directory directly
cf deploy ./dist

# Deploy a named mode or a branch Preview
cf deploy --mode staging
cf previews deploy

# Validate build output without credentials or uploading
cf deploy --dry-run

# Upload secrets with a deploy or update a single secret
cf deploy --secrets-file .env.prod
cf workers secrets update API_KEY --worker my-worker --type secret_text --text "$API_KEY"
```

### CI/CD Integration
Connect your Git repository to [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) for automatic builds and previews, or deploy from GitHub Actions with [`cf` in CI](https://developers.cloudflare.com/cf/ci/):

```yaml
# .github/workflows/deploy.yml
name: Deploy Worker

on:
  pull_request:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: 24
          cache: npm
      - run: npm ci
      - run: npx cf build
      - run: npx cf deploy --prebuilt --mode production --dry-run
      - if: github.event_name == 'push'
        run: npx cf deploy --prebuilt --mode production
        env:
          CLOUDFLARE_API_TOKEN: ${{ secrets.CLOUDFLARE_API_TOKEN }}
          CLOUDFLARE_ACCOUNT_ID: ${{ secrets.CLOUDFLARE_ACCOUNT_ID }}
```

## Common Pitfalls to Avoid

1. Not handling errors at the edge properly
2. Making too many external API calls
3. Ignoring Worker CPU and memory limits
4. Not using appropriate storage for use case
5. Forgetting eventual consistency in KV
6. Not implementing proper rate limiting
7. Hardcoding secrets in code
8. Ignoring cold start optimization
9. Running `cf init .` or `cf deploy` in an unmigrated Wrangler project (run `cf migrate` first, or keep using Wrangler)
10. Running `cf init .` on a Vite config without a `plugins: []` array (add `plugins: []` in `vite.config.ts` so `cf` can inject `@cloudflare/vite-plugin`)
