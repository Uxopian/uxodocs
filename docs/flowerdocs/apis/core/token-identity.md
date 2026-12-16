---
title: Token identity
sidebar_position: 6
description: Find out which user a FlowerDocs token belongs to.
---

The token identity endpoint tells which user a token belongs to. A [plugin](/docs/flowerdocs/config/gui/plugins#security) uses it to check who is calling it, with the full or the light token it receives in the `token` header.

## Request

```http
POST {host.core}/rest/token/identity HTTP/1.1
Content-Type: application/json

{
  "value": "<TOKEN>"
}
```

The token to check is the only credential the request needs. FlowerDocs checks the token source (has to be issued by FlowerDocs), that the token was not modified and that it has not expired. The answer grants nothing.

## Response

| Name | Type | Description |
| ---- | ---- | ----------- |
| `id` | String | User identifier |
| `displayName` | String | User display name |
| `scope` | String | Scope the token was issued for |
| `profiles` | String list | Teams of the user, [roles](/docs/flowerdocs/concepts/securite/identities#roles) included |
| `groups` | String list | Groups of the user, full token only |
| `delegators` | String list | Users who delegated to this user, full token only |
| `attributes` | List | Identity attributes of the user, each with a `name` and its `values`, full token only |
| `expiration` | Date | Expiry of the token |
| `light` | Boolean | `true` for a light token |

A field with no value is left out of the answer.

For a full token:

```json
{
  "id": "jdoe",
  "displayName": "John Doe",
  "scope": "MYSCOPE",
  "profiles": ["ADMIN"],
  "groups": ["accounting"],
  "delegators": ["asmith"],
  "attributes": [{ "name": "mail", "values": ["jdoe@example.com"] }],
  "expiration": "2026-12-11 18:30:00.000 +0100",
  "light": false
}
```

For a light token:

```json
{
  "id": "jdoe",
  "displayName": "John Doe",
  "scope": "MYSCOPE",
  "profiles": ["ADMIN"],
  "expiration": "2026-12-11 18:30:00.000 +0100",
  "light": true
}
```

## Errors

| Code | HTTP status | Cause |
| ---- | ----------- | ----- |
| `T01027` | 401 | The token was not issued by this FlowerDocs, was modified, or is not a FlowerDocs token. |
| `T01028` | 401 | The token has expired. The message gives its expiry. |

A light token sent to any other FlowerDocs endpoint is refused with `T01026` (HTTP 403).

## Example: a plugin that checks its caller

The plugin below only answers users of the `ADMIN` team. It reads the token FlowerDocs GUI sends in the `token` header, asks FlowerDocs Core whom it belongs to, and refuses the call when the token is unknown, expired, or names a user outside the team. It works with a `full` or a `light` route and needs **Node.js** 18 or later.

```js
// <CORE_HOST>  FlowerDocs Core base URL, for example http://localhost:8081/core
// Run with: CORE_HOST=<CORE_HOST> node plugin.mjs
import { createServer } from "node:http";

const CORE_HOST = process.env.CORE_HOST;

async function identify(token) {
  const response = await fetch(`${CORE_HOST}/rest/token/identity`, {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ value: token }),
  });
  return response.ok ? response.json() : null;
}

createServer(async (request, response) => {
  const token = request.headers["token"];
  const caller = token ? await identify(token) : null;
  if (!caller || !(caller.profiles ?? []).includes("ADMIN")) {
    response.writeHead(403).end();
    return;
  }
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end(`Hello ${caller.displayName}, scope ${caller.scope}`);
}).listen(8090);
```

Declare it with a `Route` document whose `URL` is `http://<plugin host>:8090` and whose `TokenMode` is `light`: the plugin never calls FlowerDocs with the token, so it does not need the full one.
