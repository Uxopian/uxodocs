---
title: Configure gateway routes
last_update:
  date: '2026-08-06T14:32:17.232Z'
  author: CI/CD Bot
sidebar_label: Gateway routes
sidebar_position: 8
content_hash: 6251c7c2b298b495871dd65e2a52536233a527485002f66cb53c4576a6553f8a
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

`gateway-application.yaml` defines how the uxopian-gateway matches incoming requests, authenticates them, and forwards them to the backend. This page explains the three fields that control path handling — `path`, `prefix`, `rewritePath` — how they interact, and how to derive the right values for your deployment.

## Route field reference

```yaml
app:
  routes:
    - id: my-route          # Unique identifier (for logs)
      uri: http://backend:8080
      path: /incoming/**    # (1) Match — which requests this route handles
      prefix: /incoming/    # (2) Anchor — security rules are relative to this
      rewritePath: /incoming/?(?<segment>.*), /backend/$\{segment}
                            # (3) Transform — path sent to the backend
      provider: FlowerDocsProvider
      host: ai.example.com  # (optional) Match on the incoming host as well
      attributes:           # (optional) Signed and sent to uxopian-ai
        FLOWERDOCS_ENDPOINT: https://flowerdocs.example.com/core
      login-url: https://flowerdocs.example.com/gui/login  # (optional)
      login-redirect-param: redirect                       # (optional)
      security:
        - path: /assets/**
          public: true
        - path: /admin/**
          roles: ["ADMIN"]
```

| Field | Purpose | Used by |
|---|---|---|
| `path` | Ant pattern that must match for this route to activate | Request routing + `DefaultProviderHeaderFilter` |
| `prefix` | Prepended to each security rule `path` at startup | `AuthFilter`, `SecurityConfig` |
| `rewritePath` | Regex + replacement applied to the path **before** forwarding to the backend | Spring Cloud Gateway `rewritePath` filter |
| `provider` | AuthProvider bean name called to validate credentials | `AuthFilter` |
| `security` | Per-path rules (public or role-restricted). Paths are **relative** to `prefix` | `AuthFilter`, `SecurityConfig` |
| `host` | Since 2026.1.0. Pattern for the `Host` header of the request, with `.` as separator (`ai.client-a.com`, `*.example.com`). Empty: any host | Request routing, `AuthFilter`, `SecurityConfig` |
| `attributes` | Since 2026.1.0. Flat map of strings signed into the `X-Gateway-Auth` assertion of every request the route serves. See [Per-client routes](#per-client-routes-host-and-attributes) | `AuthFilter` |
| `login-url` | Since 2026.1.0. Login page a browser is sent to when it is not authenticated. See [Send the browser to the login page](#send-the-browser-to-the-login-page) | `AuthFilter` |
| `login-redirect-param` | Since 2026.1.0. Query parameter of `login-url` that receives the page to come back to. Optional | `AuthFilter` |

## How the three fields work together

```mermaid
flowchart LR
    IN["GET /incoming/api/v1/requests"]

    subgraph gw ["uxopian-gateway"]
        P["(1) path: /incoming/**<br/>→ route activates"]
        PX["(2) prefix: /incoming/<br/>→ security rule /assets/**<br/>becomes /incoming/assets/**<br/>checked against incoming path"]
        RW["(3) rewritePath<br/>/incoming/** → /backend/**<br/>→ path sent to backend"]
    end

    OUT["Backend receives:<br/>GET /backend/api/v1/requests"]

    IN --> P --> PX --> RW --> OUT
```

**Execution order in the pipeline:**

1. `DefaultProviderHeaderFilter` uses `path` to match the route and inject `X-Provider-ID`.
2. `AuthFilter` and `SecurityConfig` read the **formatted** security rules (with `prefix` prepended) and check them against the **incoming** path (before any rewrite).
3. Spring Cloud Gateway applies `rewritePath` and forwards to the backend `uri`.

The rewrite only affects what the backend receives. Authentication runs on the original path.

## Step-by-step: finding the right values

Follow these steps for any new deployment. The process goes **backend → gateway → entry point**.

### Step 1 — What does the backend expect?

Determine the full path the backend listens on. If uxopian-ai has a context path configured:

```yaml
# config/application.yml
server:
  servlet:
    context-path: /gui/gateway/uxopian-ai
```

Then all API paths are prefixed: `/gui/gateway/uxopian-ai/api/v1/requests`, `/gui/gateway/uxopian-ai/assets/...`, etc.

If no context path is set (default), paths are `/api/v1/requests`, `/assets/...`, etc.

### Step 2 — What path arrives at the gateway?

Determine what path the gateway receives. This depends on whether a proxy (FlowerDocs, nginx, etc.) strips a prefix before forwarding:

| Entry point | Incoming path at the gateway |
|---|---|
| Direct browser | Same path as in the browser URL |
| FlowerDocs Route | FlowerDocs strips `/gui/plugins/<scope>/gateway` and prepends the Route URL's path. With the Route URL shipped in the scope files (`…/gui/gateway`), `/gui/plugins/<scope>/gateway/uxopian-ai/api/v1/requests` → `/gui/gateway/uxopian-ai/api/v1/requests`. On Kubernetes the gateway may see another path, see [Keep the Route URL and the context path together](./configure_flowerdocs_scope.mdx#keep-the-route-url-and-the-context-path-together) |
| nginx `proxy_pass /;` | Full path preserved |
| nginx `proxy_pass /prefix/;` | Prefix stripped |

### Step 3 — Set `path`

`path` must be the Ant pattern that matches the path the gateway actually receives:

```yaml
path: /uxopian-ai/**     # if a proxy strips a prefix and sends /uxopian-ai/...
path: /gui/gateway/**    # if direct with full path
```

### Step 4 — Set `prefix`

`prefix` is the base of the `path` pattern, without wildcards. Security rule paths like `/assets/**` are formatted by prepending this value:

```yaml
# path: /uxopian-ai/**  →  prefix: /uxopian-ai/
# path: /gui/gateway/uxopian-ai/**  →  prefix: /gui/gateway/uxopian-ai/
```

Rule: `prefix` + `security.path` must equal the full incoming path for that resource.

### Step 5 — Set `rewritePath` (only if needed)

`rewritePath` is needed when the incoming path ≠ the path the backend expects. Format: `regex, replacement` (comma-separated, no quotes).

```yaml
# Incoming: /uxopian-ai/api/v1/requests
# Backend expects: /gui/gateway/uxopian-ai/api/v1/requests
rewritePath: /uxopian-ai/?(?<segment>.*), /gui/gateway/uxopian-ai/$\{segment}
```

The regex uses **named capture groups** (`(?<name>...)`). The replacement references them as `$\{name}`. The backslash before `{` is required in YAML to avoid variable substitution.

If the incoming path already matches what the backend expects, omit `rewritePath`.

## rewritePath syntax

```
rewritePath: <regex>, <replacement>
```

| Part | Description |
|---|---|
| `regex` | Java regex applied to the full incoming path |
| `replacement` | Replacement string. Use `$\{groupName}` for named captures |

Named capture group example:

```yaml
# /uxopian-ai/api/v1/requests
# (?<segment>.*) captures: api/v1/requests
rewritePath: /uxopian-ai/?(?<segment>.*), /gui/gateway/uxopian-ai/$\{segment}
# Result: /gui/gateway/uxopian-ai/api/v1/requests
```

The `?` after `/uxopian-ai/` makes the trailing slash optional, so both `/uxopian-ai` and `/uxopian-ai/api/...` match.

:::warning[The comma separator must not have quotes]
`rewritePath` is parsed by splitting on the **first comma**. Do not wrap the value in quotes — Spring YAML binding will include them in the regex.
:::

## Routes the review screen needs

A route that forwards the whole application (`path: /**` or `path: <prefix>/**`) already carries everything. If you list the paths of your route one by one, or restrict them with security rules, make sure the [human review screen](./human_in_the_loop_review.md) can reach these, with the same authentication as the rest of the API:

| Path (relative to the route prefix) | Used for |
|---|---|
| `/api/v1/tasks/**` | The task queue API |
| `/viewer/**` | The review page |
| `/rendition/**` | The relay to ARender, so the browser never calls ARender directly |
| `/api/web-components/viewer/**` | The `viewer-element` script and stylesheet |

The page and the API are found under any prefix, for example `/gui/gateway/uxopian-ai/viewer`. The admin and viewer pages cannot be framed (`Content-Security-Policy: frame-ancestors 'none'` and `X-Frame-Options: DENY`, relayed by the gateway), so an `iframe` on them stays blank.

The Swagger groups also changed: `/v3/api-docs/Admin` and `/v3/api-docs/User` no longer exist. Allow `/v3/api-docs` or `/v3/api-docs/<group>` (one group per type: Agents, Code modules, Conversations, Files, LLM providers, MCP servers, Plans, Prompts, Requests, Scripts, Statistics, Tasks, Tools, Usage profiles, Users) in route allow-lists.

## YAML anchors for shared configuration

When multiple routes share the same URI or security rules, use YAML anchors (`&`) and aliases (`*`) to avoid duplication:

```yaml
# Define anchors at the top level (outside app:)
ai-uri: &AI_URI http://ai-standalone-service:8080

security-rules: &AI_SECURITY
  - path: /.well-known/**
    public: true
  - path: /assets/**
    public: true
  - path: /actuator/health
    public: true
  - path: /prompt/**
    roles: ["ADMIN"]

app:
  routes:
    - id: route-a
      uri: *AI_URI            # ← references the anchor
      security: *AI_SECURITY  # ← references the anchor
      ...
    - id: route-b
      uri: *AI_URI
      security: *AI_SECURITY
      ...
```

Changing the URI or security rules in one place updates all routes that reference the anchor. This is especially useful when managing multiple entry points (a stripped prefix and the full path) for the same backend.

## Example: two entry points for one backend

Here a reverse proxy in front of the gateway strips its own prefix and sends `/uxopian-ai/…`, while monitoring and admin calls reach the gateway at the full path `/gui/gateway/uxopian-ai/…`. Two routes serve the same backend:

:::note[Not needed for FlowerDocs]
The gateway's default routes (image or Helm chart) already cover FlowerDocs: you don't need to write routes for it. See [Keep the Route URL and the context path together](./configure_flowerdocs_scope.mdx#keep-the-route-url-and-the-context-path-together).
:::

```yaml
ai-standalone-service-uri: &UXOPIAN_AI_URI http://ai-standalone-service:8080

security-rules: &UXOPIAN_AI_SECURITY
  - path: /.well-known/**
    public: true
  - path: /assets/**
    public: true
  - path: /v3/**
    public: true
  - path: /swagger-ui/**
    public: true
  - path: /actuator/health
    public: true
  - path: /prompt/**
    roles: ["ADMIN"]
  - path: /goal/**
    roles: ["ADMIN"]
  - path: /prompt-statistics
    roles: ["ADMIN"]

app:
  gateway:
    provider-header: X-Provider-ID
  routes:
    - id: uxopian-ai-stripped  # Entry point: proxy that strips its prefix
      uri: *UXOPIAN_AI_URI
      prefix: /uxopian-ai/
      path: /uxopian-ai/**
      rewritePath: /uxopian-ai/?(?<segment>.*), /gui/gateway/uxopian-ai/$\{segment}
      provider: FlowerDocsProvider
      security: *UXOPIAN_AI_SECURITY

    - id: uxopian-ai-direct    # Entry point: direct path (same backend)
      uri: *UXOPIAN_AI_URI
      prefix: /gui/gateway/uxopian-ai/
      path: /gui/gateway/uxopian-ai/**
      provider: FlowerDocsProvider
      security: *UXOPIAN_AI_SECURITY

    - id: uxopian-ai-ws        # WebSocket (always public — auth is via the REST session)
      uri: ws://ai-standalone-service:8080
      path: /uxopian-ai/ws/**
      prefix: /uxopian-ai/ws/
      security:
        - path: /**
          public: true

server:
  port: 8085

logging:
  level:
    com.uxopian.ai: DEBUG
```

### Why two routes?

A request to `GET /uxopian-ai/api/v1/requests` from the proxy flows as follows:

```mermaid
flowchart TD
    Proxy["Reverse proxy<br/>strips its own prefix"]
    GW["uxopian-gateway<br/>route: uxopian-ai-stripped<br/>receives: /uxopian-ai/api/v1/requests"]
    RW["rewritePath<br/>/uxopian-ai/** → /gui/gateway/uxopian-ai/**"]
    AI["uxopian-ai<br/>GET /gui/gateway/uxopian-ai/api/v1/requests<br/>context-path: /gui/gateway/uxopian-ai"]

    Proxy --> GW --> RW --> AI
```

The `uxopian-ai-direct` route handles requests that arrive at the canonical path directly (admin access, health checks from monitoring, etc.) without going through that proxy.

### Why the same security rules work for both routes

The YAML anchor `*UXOPIAN_AI_SECURITY` defines rules with **relative** paths like `/assets/**`. The `prefix` field formats them for each route:

| Route | `prefix` | Formatted rule for `/assets/**` |
|---|---|---|
| `uxopian-ai-stripped` | `/uxopian-ai/` | `/uxopian-ai/assets/**` |
| `uxopian-ai-direct` | `/gui/gateway/uxopian-ai/` | `/gui/gateway/uxopian-ai/assets/**` |

Both formatted rules match their respective incoming paths, so authentication is applied consistently regardless of entry point.

## Per-client routes: host and attributes

Since gateway 2026.1.0, one gateway can serve several clients, each with its own FlowerDocs or ARender, in front of a single uxopian-ai. Give each client a route that matches on its host, and put the client's endpoints in the route's `attributes`:

```yaml
app:
  routes:
    - id: client-a
      host: ai.client-a.example.com
      uri: http://ai-standalone-service:8080
      path: /gui/gateway/uxopian-ai/**
      prefix: /gui/gateway/uxopian-ai/
      provider: FlowerDocsProvider
      attributes:
        FLOWERDOCS_ENDPOINT: https://flowerdocs.client-a.example.com/core
        ARENDER_ENDPOINT: https://flowerdocs.client-a.example.com/rendition
      security: *AI_SECURITY   # the rules anchored in "YAML anchors" above
```

- **`host`** is compared with the `Host` header that reaches the gateway. The gateway does not read `X-Forwarded-Host`: your ingress or reverse proxy must keep the original `Host`.
- **`attributes`** are signed into the `X-Gateway-Auth` assertion, as the `attrs` claim. uxopian-ai reads two of them: `FLOWERDOCS_ENDPOINT` replaces `ws.url` (`FD_WS_URL`), and `ARENDER_ENDPOINT` replaces `rendition.base-url` (`RENDITION_BASE_URL`), for the requests of that route. Both are URLs that uxopian-ai calls, not URLs for the browser. Without the attribute, uxopian-ai uses its own setting.
- The gateway checks the attributes at startup and refuses to start when a rule is broken: at most 16 attributes, keys of at most 64 characters, values of at most 512 characters.
- Two places still use uxopian-ai's own settings in 2026.1.0: the `/rendition/` relay of the review screen always goes to `rendition.base-url`, and the nodes of a [plan run](../understanding/agentic_plans.md) carry no route attribute. On a route that serves the review screen, do not set an `ARENDER_ENDPOINT` different from `RENDITION_BASE_URL`: the document would be sent to one ARender and displayed through the other.

:::warning[First match wins]
Routes are tried in order. A client route on `/gui/gateway/uxopian-ai/**` also catches the `ws/` and `filenet/` paths of that host, so it hides the built-in WebSocket and FileNet routes. If the client needs them, declare its own `ws/` and `filenet/` routes **before** its main route.
:::

The Helm chart of the gateway exposes this as `extraRoutes` (rendered before the built-in routes) and `routeAttributes` (attributes added to a built-in route), see [Install on Kubernetes](../installation/kubernetes.mdx).

## Send the browser to the login page

By default, an unauthenticated request gets `401`. Since gateway 2026.1.0, a route can send a **browser** to its login page instead:

```yaml
    - id: uxopian-ai
      # ...
      login-url: https://flowerdocs.example.com/gui/login
      login-redirect-param: redirect
```

| Request | Answer |
|---|---|
| Page loaded by the browser (`Accept` lists `text/html`), not authenticated or session expired, on a route with `login-url` | `302` to `login-url` |
| API or `fetch` call, route without `login-url`, path served by no route | `401`, as before |
| Authenticated, but without the required role | `403`, as before |

With `login-redirect-param`, the gateway adds `?<param>=<path and query of the request>` to the login URL, for example `https://flowerdocs.example.com/gui/login?redirect=/gui/gateway/uxopian-ai/admin`. The value is a path, relative to the public origin of the gateway, not a full URL.

## Debug logging

Enable debug logging to trace route matching and path rewriting:

```yaml
logging:
  level:
    com.uxopian.ai: DEBUG
```

With DEBUG enabled, the gateway logs:

| Log message | What it means |
|---|---|
| `Matched route [uxopian-ai-stripped] for path [/uxopian-ai/api/v1/requests]` | Route matched via `path` field |
| `No provider header found for path [/uxopian-ai/assets/...]` — with `public: true` following | Path matched a public rule, auth skipped |
| `Provider [FlowerDocsProvider] resolved for path [/uxopian-ai/api/v1/...]` | `DefaultProviderHeaderFilter` injected the provider header |
| `Authenticated user [john@example.com] tenant [GEC]` | FlowerDocsProvider validated the token |

### Debugging workflow

**Step 1 — Find the incoming path.** Enable DEBUG and make a request. Look for the route match log to confirm the actual path arriving at the gateway.

**Step 2 — Verify the security rule match.** If the gateway returns 401 on a path you expected to be public, check the formatted rule. Add a temporary log or check the value by looking at the loaded route with:

```bash
curl http://localhost:8085/actuator/gateway/routes
```

**Step 3 — Verify the rewrite.** The Spring Cloud Gateway `rewritePath` filter logs the rewritten path at TRACE level:

```yaml
logging:
  level:
    org.springframework.cloud.gateway: TRACE
```

Look for: `Rewriting path [/uxopian-ai/api/v1/requests] to [/gui/gateway/uxopian-ai/api/v1/requests]`

**Step 4 — Confirm what the backend receives.** On the `uxopian-ai` side, enable request logging to verify the path and headers received:

```yaml
logging:
  level:
    org.springframework.web: DEBUG
```

## Common mistakes

| Mistake | Symptom | Fix |
|---|---|---|
| `prefix` doesn't end with `/` | Security rules for `/assets/**` formatted as `/prefixassets/**` | Always end `prefix` with `/` |
| `path` doesn't include `/**` | Only the root path matches, sub-paths return 404 | Use `path: /prefix/**` |
| `rewritePath` has quotes around the value | Regex includes literal quote characters | Remove quotes — YAML scalar, not string |
| A proxy strips a different prefix than expected | Route doesn't match, gateway returns 404 | Log the incoming path (Step 1 above) and adjust `path` |
| Security rule path starts with `/` and prefix ends with `/` | Double-slash in formatted path: `/prefix//asset/**` | `formatRule()` handles this — but verify with debug logs |
| YAML anchor defined inside `app:` | Alias resolution fails | Define anchors at root level, before `app:` |

## Related pages

- [Configuration file reference](../reference/configuration.md) — full `gateway-application.yaml` field table
- [Authentication and gateway](../understanding/authentication.md) — AuthProvider and identity headers
- [Integrate with FlowerDocs](./integrate_with_flowerdocs.mdx) — FlowerDocs provider and scope setup
