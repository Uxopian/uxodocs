---
title: Identifying the owner of a token
sidebar_position: 42
description: Find out which user a FlowerDocs token belongs to
date: "2026-12-11"
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

The `token` service can tell who a token belongs to. A [plugin](/docs/flowerdocs/config/gui/plugins#security) uses it to check who is calling it, with the full or the light token it receives in the `token` header.

## Token identity

The examples below show how to find the user a token belongs to. The token to check is the only credential the request needs. FlowerDocs checks that the token was issued by FlowerDocs, that it was not modified and that it has not expired. The answer grants nothing.

<Tabs>
  <TabItem value="rest" label="REST">

```bash
# <CORE_HOST>: FlowerDocs Core base URL
# <TOKEN>: token to identify
curl -X POST "<CORE_HOST>/rest/token/identity" \
  -H "Content-Type: application/json" \
  -d '{ "value": "<TOKEN>" }'
```

  </TabItem>
  <TabItem value="java" label="Java">

```java
@Autowired
private TokenService tokenService;

public TokenIdentity identify(String token) throws FunctionalException, TechnicalException
{
    return tokenService.identify(token);
}
```

  </TabItem>
</Tabs>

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
