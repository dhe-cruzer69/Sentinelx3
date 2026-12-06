# Sentinelx3

**Arise GenOps Core — Cloudflare Workers prototype**

This repository contains an early TypeScript service built around a Cloudflare Durable Object. The package is named `arise-genops-core`.

## Current source capabilities

- Routes requests through a Durable Object instance selected by the `name` query parameter.
- Maintains a per-instance counter with `/increment`, `/decrement` and `/reset` paths.
- Exposes a `POST /chat` path that calls the Cloudflare Workers AI model `@cf/meta/llama-3.1-8b-instruct` and stores a conversation history in Durable Object storage.
- Exposes a `POST /image` path that calls `@cf/stabilityai/stable-diffusion-xl-base-1.0` and returns image bytes.
- Includes Wrangler configuration, TypeScript configuration, a Cloudflare Worker entry point and project control documents.

## Development

Requirements: a compatible Node.js runtime and the dependencies declared in `package.json`.

```bash
npm ci
npx wrangler dev
```

Generate Cloudflare binding types after changing the bindings in `wrangler.jsonc`:

```bash
npx wrangler types
```

## Current limitations

This is an early implementation, not a production-ready service. The current request handlers do not yet demonstrate comprehensive input validation, authentication, rate limiting, bounded conversation retention, or a full automated test suite. CORS is permissive in the current response helper. Review and harden these controls before exposing the service publicly.

The repository includes CodeQL and deployment workflow files. A workflow file or deployment configuration is not evidence that a deployment is live or that the service has passed production acceptance.

## Project status

Working prototype and engineering baseline. Further validation, security controls, automated tests and operational documentation are required before production use.
