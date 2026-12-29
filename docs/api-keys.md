# API Keys

API keys (Personal Access Tokens) let you authenticate with the Flintbay API and MCP server without a browser session. Use them for AI integrations, scripts, and automation.

## Who Can Manage Keys

Key management requires a **deployment administrator** session — the account named in
`FLINTBAY_SUPERADMIN_USERNAME`. Key management is deployment-wide. See
[Security](security.md#deployment-administrators).

In releases supporting workspace restriction, an optional workspace on a key limits
it to that workspace; without it the key can reach workspaces its owner belongs to.
The owner's role and key scopes still apply. Rotation preserves the restriction.
Direct API requests to workspace resources must include the matching
`Flintbay-Workspace-Id` header. The profile, workspace list and editor-context GET
are limited exceptions; MCP selects the workspace and sends the header. Older releases
do not offer this restriction.

Keys also cannot manage keys: these routes require a browser session, which keeps a
leaked key from minting more.

## Creating a Key

1. Sidebar → **Administration** → **API Keys**
2. Click **Create Key**
3. Choose a **name**, **scope preset**, and **expiry**
4. Copy the key immediately — it's shown only once

The key format is `flintbay_pat_<prefix>_<secret>`: 16 hex characters that identify the key, then
32 hex characters of secret. The `flintbay_pat_` prefix marks it as a Flintbay token, so secret
scanners can recognise it.

## Scope Presets

| Preset | What It Can Do | Use Case |
|--------|---------------|----------|
| **read-only** | View screens, pages, widgets, bindings, sources, logs, and workspace members | Monitoring dashboards, read-only integrations |
| **dashboard** | Full CRUD on screens, pages, widgets, bindings, sources, endpoints, plus widget catalogue management — but cannot see the member list | AI assistants (MCP), automation scripts |
| **full** | Everything including workspace management, user admin, member management | Admin automation, CI/CD |

### Detailed Scopes

The presets are not nested: `dashboard` is not `read-only` plus writes — it trades
`member:view` for the ability to change things. Each list below is complete.

**read-only** (9 scopes):
`screen:view`, `page:view`, `widget:view`, `binding:view`, `endpoint:view`, `source:view`, `audit_log:view`, `telemetry:view`, `member:view`

**dashboard** (30 scopes) — every `read-only` scope except `member:view`, plus:
`screen:create/update/delete/set_default`, `page:create/update/delete/set_default`, `widget:create/update/delete/interact`, `widget_catalogue:manage`, `binding:create/update/delete`, `endpoint:create/update/delete`, `source:create/update/delete`

**full** (41 scopes) — every `dashboard` scope, plus `member:view` and:
`workspace:update/delete/set_default`, `audit_log:admin`, `user:admin`, `connection_log:admin`, `member:invite/remove/update_role`, `api_key:manage`

> A key never exceeds its owner: a request through it must pass both the key's scopes **and** the
> owner's role in the workspace it addresses. Scopes narrow, they do not grant.

The catalogue permission is available to workspace `admin` and `editor` roles in
the release containing migration 028. The upgrade adds it to existing keys that already
had `workspace:update`. Other existing keys keep their stored scopes, and rotation
preserves those scopes; create a new key to receive the new permission.

## Allow Destructive

`allow_destructive` decides whether the key may delete anything, and it is a blunt instrument on
purpose. For a request authenticated by an API key, the flag being `false` refuses **any request whose
HTTP method is `DELETE`**, whatever the key's scopes say. It is not a per-resource rule, so a
`dashboard` key without it can create and update screens, pages, widgets, bindings, endpoints and
sources, and delete none of them.

Changing who belongs to a workspace counts as destructive too, whatever the HTTP method: without the
flag, a `full` key cannot invite a member, change a member's role or remove a member.

It has one further effect that is easy to miss: applying a Connection Studio plan that reuses an
existing binding group needs `binding:update`, and a key without `allow_destructive` is refused
there too — even though applying a plan is a `POST`. Reusing a group rewrites what an existing widget
is bound to, which is destructive in the sense that matters.

Default: **false**. Rotation keeps the flag.

## Expiry

| Setting | Value |
|---------|-------|
| Default expiry | 90 days |
| Maximum expiry | 365 days |
| Minimum expiry | 1 day |

Expired keys stop working immediately. Create a new key or rotate before expiry.

## Rate Limits

Requests made **with** a key are limited exactly like any other request: per route, and keyed by
client address. There is no per-key quota — a key is an identity, not a bucket.

Key *management* is limited separately, because each of these costs a database write and one of them
hands out a new secret:

| Route | Limit |
|-------|-------|
| Create | 10/minute |
| List | 30/minute |
| Revoke | 10/minute |
| Rotate | 5/minute |

## Using a Key

### HTTP API

```bash
curl http://localhost:19580/api/screens \
  -H "Authorization: Bearer flintbay_pat_..." \
  -H "Flintbay-Workspace-Id: <workspace-id>"
```

### MCP Server (AI Integration)

```json
{
  "mcpServers": {
    "flintbay": {
      "url": "http://localhost:19580/mcp",
      "headers": {
        "Authorization": "Bearer flintbay_pat_..."
      }
    }
  }
}
```

### WebSocket

The realtime socket is per workspace, so the workspace ID is part of the path:

```javascript
// Preferred: the token travels in the subprotocol, not the URL.
const ws = new WebSocket(
  `ws://localhost:19580/api/realtime/ws/${workspaceId}`,
  ["access_token", "flintbay_pat_..."],
)
```

The server answers with the `access_token` subprotocol. A URL carrying a token is
written to proxy logs and browser history, which is why this is the default path.

```javascript
// Query string, for local development only.
const ws = new WebSocket(
  `ws://localhost:19580/api/realtime/ws/${workspaceId}?token=flintbay_pat_...`,
)
```

> ⚠️ Query-string token auth is disabled by default. Set `FLINTBAY_REALTIME_ALLOW_QUERY_TOKEN=true` to enable (not recommended for production).

## Key Rotation

Rotate a key to get a new secret with the same name, scopes and `allow_destructive` flag:

1. Sidebar → **Administration** → **API Keys**
2. Click the rotate icon on the key
3. The old key is immediately revoked
4. Copy the new key

Or via API:
```bash
curl -X POST http://localhost:19580/api/api-keys/{key_id}/rotate \
  -H "Cookie: ..."  # requires web session, not API key
```

The new key keeps the old key's scopes exactly and its lifetime length, capped at the maximum
expiry. Revoking the old key and creating the new one happen in one step, so a failure leaves the
old key working. An expired key cannot be rotated; create a new one.

> Before 0.1.7, a rotated key got the default 90 days whatever its lifetime was. A key whose scopes
> matched no current preset came back as `full`.

### Rotating the JWT secret

API keys are stored as HMACs keyed by the JWT secret (see below). When the secret changes with
`FLINTBAY_JWT_PREVIOUS_SECRET_KEY` set to the old one, a key that matches the previous secret is
accepted and moved to the new one the first time it is used. Keep the previous secret set until
every key has been used at least once, or rotate the keys that were not. This includes moving from
the auto-generated secret (`/var/lib/flintbay/.jwt_secret`) to an explicit one: set the previous
secret to the generated value.

> Before 0.1.7, any change of the JWT secret made every existing key fail with `Invalid API key`.

## Security Notes

- Keys are stored as HMAC-SHA256 digests keyed by the JWT secret, and compared in constant time. The
  plaintext is never stored
- Key management endpoints require **web session auth** — you cannot use an API key to create/revoke other keys (prevents escalation if a key is compromised)
- Keys track `last_used_at` and `last_used_ip` for auditing
- Revocation is immediate and irreversible
- Max 10 keys per user

## Environment Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `FLINTBAY_API_KEY_MAX_KEYS_PER_USER` | `10` | Maximum keys per user |
| `FLINTBAY_API_KEY_DEFAULT_EXPIRY_DAYS` | `90` | Default expiry when not specified |
| `FLINTBAY_API_KEY_MAX_EXPIRY_DAYS` | `365` | Maximum allowed expiry |
| `FLINTBAY_API_KEY_LAST_USED_THROTTLE_SECONDS` | `60` | How often `last_used_at` is written back |

`FLINTBAY_API_KEY_RATE_LIMIT_PER_MINUTE` also exists and is deliberately not listed as a setting:
nothing reads it. Setting it changes no behaviour. Rate limiting is per route and per client address,
as described above.
