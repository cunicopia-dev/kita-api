# API design patterns

The shared API contract for the kita micro-SaaS framework. These are *shape*
conventions — route naming, response envelope, errors, pagination, auth,
rate limits — distilled from a production API serving 60+ endpoints. No business
logic here; copy `openapi-template.yaml` and rename the resource to start a
new service.

## 1. Route naming: verb-in-path resource families

Routes are grouped by resource family and the operation is a path segment, not
an HTTP verb. HTTP verbs do follow REST (`get`/`post`/`put`/`delete`), but the
family segment carries the operation noun:

```
/projects/list             GET     — list
/projects/create           POST    — create
/projects/update           PUT     — update (id in body)
/projects/delete           DELETE  — delete (id in query)
/notifications/get-items   GET
/notifications/mark-read   POST
```

Rules worth keeping:
- Family prefix first (`/projects/...`, `/notifications/...`, `/members/...`).
- CRUD verbs: `list` / `create` / `update` / `delete` as segments.
- Update takes the resource id **in the JSON body** (`project_id`, uuid);
  delete takes it **as a query param**. Consistent either way — pick one per family.
- `operationId` per operation in camelCase (`listProjects`, `createProject`).

## 2. Response envelope

Every JSON response wraps in a `success` boolean. Two shapes:

**Data response:**
```json
{
  "success": true,
  "projects": [ { ... } ],
  "pagination": { "total": 250, "limit": 100, "offset": 0, "has_more": true }
}
```

**Error response** (`components/schemas/Error`):
```json
{ "error": "unauthorized", "message": "Invalid or missing authentication token", "code": "AUTH_REQUIRED" }
```
Triple redundancy is deliberate: machine-readable `error`, human `message`,
stable `code`. Status codes carry semantics (400/401/402/403/429) and shared
responses are `$ref`'d: `#/components/responses/BadRequest`,
`#/components/responses/Unauthorized`.

**Tier gating** (subscription product pattern): a `402`-style `UpgradeRequired`
returns `status: "upgrade_required"` plus `current_tier` / `required_tier` —
enough for the client to render an upsell without a second call. Tier *names*
are per-product; the *shape* is the contract.

## 3. Pagination

Two shared parameters, reused via `$ref` across endpoints:

```yaml
parameters:
  LimitParam:  { name: limit,  in: query, schema: { type: integer, default: 100, maximum: 500 } }
  OffsetParam: { name: offset, in: query, schema: { type: integer, default: 0 } }
```

And a `Pagination` object in every list response: `{ total, limit, offset, has_more }`.
There is also a `CursorParam` (`cursor`: timestamp-or-identifier) for high-churn
feeds. `maximum: 500` on limit is a hard server-side clamp, not a suggestion.

## 4. Auth: dual bearer schemes

```yaml
securitySchemes:
  ApiKeyAuth: { type: http, scheme: bearer, bearerFormat: "API Key" }
  JwtAuth:    { type: http, scheme: bearer, bearerFormat: JWT }
security:
  - ApiKeyAuth: []
  - JwtAuth: []
```

Both accepted on the same endpoint; the authorizer resolves which was used and
passes user context downstream. The contract names the *shape* (bearer API key
vs. bearer user JWT), not the identity provider — the authorizer implementation
lives in **kita-auth**.

## 5. Rate limits surfaced in headers

Every API-key response carries:
- `X-RateLimit-Limit` — max requests in the window
- `X-RateLimit-Remaining` — remaining in the current window
- `X-RateLimit-Reset` — unix timestamp of window reset

Limits are tier-based (server-side), and the header contract is documented in the
spec so clients can back off without guessing.

## 6. Media types

JSON is the default. A second media type (e.g. `text/csv`) exists only where a
bulk-export use case justifies it — never speculatively.

## 7. Versioning

Major version in the base path (`/v1`), version pinned in the spec
(`version: 1.0.0`). Environments get distinct base URLs (see `env` docs in
README.md), not query flags.
