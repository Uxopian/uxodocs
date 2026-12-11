---
title: Shares
sidebar_position: 41
description: Create, read, revoke and search the shares of documents
date: "2026-12-11"
---

A share gives people outside FlowerDocs, identified by their email address, access to documents for a limited time. The share service creates, reads, revokes and searches them.

## Create shares

```
POST /rest/share
```

The request body is a list of shares, and the response is the list of created shares, each with its `id`. A share carries:

| Field        | Type   | Description                                                                                                  |
| ------------ | ------ | ------------------------------------------------------------------------------------------------------------ |
| `title`      | String | The title of the share.                                                                                      |
| `message`    | String | A message for the recipients.                                                                                |
| `recipients` | List   | The recipients, each with an `email`. At least one is required.                                              |
| `references` | List   | The shared documents, each with its `id`, its `category` (`DOCUMENT`) and the `rights` granted on it.        |
| `endDate`    | Date   | The day the share ends (default: the default share duration). It is at most 90 days from now.                |

The caller needs the `SHARE` permission on every shared document. The share is owned by the caller.

The example below shares a document with one recipient, who can read and download it.

```bash
# <CORE_HOST>  FlowerDocs Core base URL
# <TOKEN>      authentication token

curl -X POST "<CORE_HOST>/rest/share" \
  -H "token: <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '[
    {
        "title": "Contract",
        "message": "Here is the signed contract.",
        "recipients": [
            { "email": "alice@example.com" }
        ],
        "references": [
            {
                "id": "documentId",
                "category": "DOCUMENT",
                "rights": ["READ", "DOWNLOAD_CONTENT"]
            }
        ]
    }
]'
```

The response lists the created shares:

```json
[
  {
    "id": "shareId",
    "owner": "bob",
    "status": "IN_PROGRESS",
    "title": "Contract"
  }
]
```

Errors specific to this operation:

- `F00805`: the end date is beyond the maximum duration of a share, 90 days. The maximum cannot be changed.
- `F00836`: no share signing key is set on the platform, so no share can be created.

## Read shares

```
GET /rest/share/{ids}
```

`{ids}` is one or more share identifiers separated by commas. The response lists the shares in the order of the identifiers.

```bash
# <CORE_HOST>  FlowerDocs Core base URL
# <TOKEN>      authentication token
# <IDS>        share identifiers (comma-separated)

curl -X GET "<CORE_HOST>/rest/share/<IDS>" \
  -H "token: <TOKEN>"
```

A user can read the shares they created, and a share manager or an administrator can read every share. A user who can read one of the documents of a share can also read it.

## Revoke a share

```
POST /rest/share/{id}/revoke
```

Revoking a running share stops its recipients from opening it. The response is the share, with the status `REVOKED`. A recipient who already opened it in the share application keeps its documents until the application checks the share again, which is at most every 5 minutes by default.

```bash
# <CORE_HOST>  FlowerDocs Core base URL
# <TOKEN>      authentication token
# <ID>         share identifier

curl -X POST "<CORE_HOST>/rest/share/<ID>/revoke" \
  -H "token: <TOKEN>"
```

Errors specific to this operation:

- `F00828` (HTTP `409`): the share already ended or was already revoked.
- `F00829` (HTTP `403`): the caller did not create the share, and is neither a share manager nor an administrator. The answer is the same when the share does not exist.

## Search shares

```
POST /rest/share/search
```

The request body is a search request, as for the [generic search](/docs/flowerdocs/apis/core/examples/search): filter clauses, order clauses, `start` and `max`. A user searches their own shares, and a share manager or an administrator searches every share.

The search filters and sorts on these fields, which are also the names of the fields of each result:

| Field                    | Type      | Description                                                              |
| ------------------------ | --------- | ------------------------------------------------------------------------ |
| `id`                     | STRING    | The share identifier.                                                    |
| `status`                 | STRING    | `IN_PROGRESS`, `REVOKED` or `EXPIRED`, as stored.                        |
| `owner`                  | STRING    | The user who created the share.                                          |
| `title`                  | STRING    | The title of the share.                                                  |
| `revokedBy`              | STRING    | The user who revoked the share.                                          |
| `revocationReason`       | STRING    | Why the platform revoked the share on its own.                           |
| `revocationUnseen`       | BOOLEAN   | Whether an automatic revocation is still to be seen.                     |
| `creationDate`           | TIMESTAMP | The creation date.                                                       |
| `lastUpdateDate`         | TIMESTAMP | The last update date.                                                    |
| `endDate`                | TIMESTAMP | The end date.                                                            |
| `recipients.email`       | STRING    | The recipients.                                                          |
| `references.id`          | STRING    | The shared documents.                                                    |
| `references.category`    | STRING    | The category of the shared components.                                   |
| `deletedReferences.id`   | STRING    | The shared documents deleted since the share was created.                |

A filter or a sort the field does not accept is refused with a `400` response and the error `F00810` or `F00811`, whose message names what the field accepts.

To list every share of one document, whoever created it, filter on one `references.id` and one `references.category` with the value `DOCUMENT`, both in one top-level AND clause. The caller must be able to read the document.

The example below lists the running shares sent to an address, the first ending first.

```bash
# <CORE_HOST>  FlowerDocs Core base URL
# <TOKEN>      authentication token

curl -X POST "<CORE_HOST>/rest/share/search" \
  -H "token: <TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "filterClauses": [
        {
            "criteria": [
                {
                    "name": "status",
                    "operator": "EQUALS_TO",
                    "type": "STRING",
                    "values": ["IN_PROGRESS"]
                },
                {
                    "name": "recipients.email",
                    "operator": "EQUALS_TO",
                    "type": "STRING",
                    "values": ["alice@example.com"]
                }
            ]
        }
    ],
    "orderClauses": [
        {
            "name": "endDate",
            "type": "TIMESTAMP",
            "ascending": true
        }
    ],
    "start": 0,
    "max": 20
}'
```

The response has the same shape as the response of the generic search: `found` and, for each share, its `id` and its `fields`.

## Errors

Every error carries its code, listed on the [error codes](/docs/flowerdocs/apis/core/errorCodes#f008xx--shares) page.
