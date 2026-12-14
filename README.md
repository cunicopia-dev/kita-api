# kita-api

The shared API design contract for the kita micro-SaaS framework. Copy the
template, rename the resource, ship a consistent API.

## What's inside

| File | Purpose |
|---|---|
| `openapi-template.yaml` | Drop-in OpenAPI 3.0 starter: fictional `projects` resource demonstrating every convention |
| `PATTERNS.md` | The full convention reference: routing, envelope, errors, pagination, auth, rate limits, versioning |

## Conventions at a glance

- **Routes:** verb-in-path resource families — `/projects/list` (GET), `/projects/create` (POST), `/projects/update` (PUT, id in body), `/projects/delete` (DELETE, id in query)
- **Envelope:** every JSON response wraps in `success: true/false`
- **Errors:** triple `error` / `message` / `code`, shared via `$ref`; `402 UpgradeRequired` carries `current_tier` / `required_tier`
- **Pagination:** shared `LimitParam` (default 100, hard max 500) / `OffsetParam`, plus a `Pagination` object (`total`, `limit`, `offset`, `has_more`) on every list response
- **Auth:** dual bearer schemes — `ApiKeyAuth` (programmatic) and `JwtAuth` (user). The contract names the shape, not the identity provider; the authorizer implementation lives in **kita-auth**
- **Rate limits:** `X-RateLimit-Limit` / `-Remaining` / `-Reset` headers on API-key responses
- **Versioning:** major version in base path (`/v1`); environments get distinct base URLs, not query flags

## Spin-up: start a new API

```bash
# 1. Copy the template
cp openapi-template.yaml openapi.yaml

# 2. Fill in your service (or export the env vars and run envsubst)
export API_TITLE="Acme API" API_VERSION="1.0.0"
export API_BASE_URL_PROD="https://api.acme.com/v1"
export API_BASE_URL_DEV="https://dev-api.acme.com/v1"
envsubst < openapi-template.yaml > openapi.yaml

# 3. Rename the Projects tag/paths/schema to your resource,
#    keep components/ untouched — it is the shared contract

# 4. Validate
npx @redocly/cli lint openapi.yaml

# 5. (optional) Generate client/server stubs
npx @openapitools/openapi-generator-cli generate \
  -i openapi.yaml -g typescript-fetch -o ./client
```

## Env shape

The template's `info` and `servers` blocks read these at build time
(`envsubst` or your CI's equivalent). No secrets here — only public
deployment facts.

| Variable | Example | Purpose |
|---|---|---|
| `API_TITLE` | `Acme API` | Service name in the spec |
| `API_VERSION` | `1.0.0` | Spec version (pinned per release) |
| `API_BASE_URL_PROD` | `https://api.acme.com/v1` | Production base URL |
| `API_BASE_URL_DEV` | `https://dev-api.acme.com/v1` | Development base URL |

Runtime secrets (API keys, JWT signing keys, tier configuration) are **not**
part of this contract — they belong to **kita-auth** and your deployment's
secret store. Shapes only, never values.

## Related kita repos

- **kita-auth** — the authorizer behind `ApiKeyAuth` / `JwtAuth`
- **kita-web** — frontend conventions that consume this envelope
- **kita-py-client** — typed Python client built for this contract

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).
If you build on kita-api, keep the NOTICE with your copy.

kita-api is part of [kita](https://github.com/cunicopia-dev/kita), a kit of small parts for building micro-SaaS.
