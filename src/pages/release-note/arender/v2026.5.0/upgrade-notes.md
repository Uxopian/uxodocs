---
title: "ARender v2026.5.0 – Upgrade Notes"
draft: false
date: "2026-12-07"
weight: -202605
_build:
  list: never
---

import DocLink from '@site/src/components/DocLink';

> **Release note:** See [v2026.5.0](../release-notes).

ARender 2026.5.0 is a minor release of the 2026 line. For the documents opened through a provider (ARender Horizon), the Document Service Broker now enforces **user permissions and watermarks** decided by the providers. Some Horizon users may lose actions that 2026.4.0 never checked, and **uploads are refused when `registry.default-provider` names a provider** until its policy grants them. The Hazelcast version is unchanged, so a 2026.4.0 cluster can be upgraded node by node. No cache flush or data migration is needed.

## ⚙️ Customization and Configuration

### New Properties

* **Permission policy** (FileNet, Alfresco and M-Files providers). Each provider ships a policy in its `application.properties`: `arender.permissions.policy.defaults`, `arender.permissions.policy.rules` and `arender.permissions.policy.annotation-rules`. Each of these keys you set in your own configuration replaces the shipped list as a whole. `arender.permissions.facts-cache-ttl` (default: `60s`) sets how long the groups, roles and rights of a user are reused. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#permission-policy">Permissions → Permission policy</DocLink>.

:::warning[Action required]
* A policy that sets its own `defaults` must keep `DOCUMENT_READ`. Otherwise every document request is refused.
* Uploads now need `DOCUMENT_UPLOAD`, asked to the provider named by `registry.default-provider`. No shipped policy grants it. If your users upload local files in Horizon, add `DOCUMENT_UPLOAD` to the policy of that provider. A broker without `registry.default-provider` does not check uploads.
:::

* **Watermarks** (FileNet, Alfresco and M-Files providers). `arender.watermarks.view.*`, `arender.watermarks.download.*` and `arender.watermarks.print.*` set the text, placement, font size, rotation, color and opacity of each watermark. They are applied only to users the policy does not grant `VIEW_UNMARKED`, `DOWNLOAD_UNMARKED` or `PRINT_UNMARKED`. The shipped policies grant them to everyone, so nothing is watermarked after the upgrade. A watermark that cannot be drawn fails the provider startup. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/watermarks#configuring-the-watermarks">Watermarks</DocLink>.

* **`arender.server.mfiles.annotations.path`** (default: `annotations`, which is `/arender/annotations` in the image). Applies to the M-Files provider, which now stores the annotations as XFDF files in this folder.<br/>
**Action required:** mount this folder on a persistent volume shared by every replica of the M-Files provider. Otherwise annotations are lost when the container restarts.

* **`registry.providers.<name>.denied-permissions`** (default: empty). Applies to the Document Service Broker and withdraws permissions from every user of that provider, whatever the provider grants. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#broker-deny-list">Permissions → Broker deny-list</DocLink>.

* **`arender.security.provider-token.header`** and **`arender.security.provider-token.provider`** (default: unset). Apply to the Document Service Broker: a request carrying this header is authenticated by the named provider on `GET /auth/user`, even with `arender.security.enabled=false`. Set both properties or neither: the broker fails to start when only one is set. See <DocLink version="v2026.5.0" product="arender-horizon" to="concepts/security-model#token-validated-by-a-provider">Token validated by a provider</DocLink>.

* **`redaction.on-the-fly.route-ttl-ms`** (default: `600000`), **`redaction.on-the-fly.build-timeout-ms`** (default: `60000`), **`watermark.on-the-fly.route-ttl-ms`** (default: `600000`) and **`watermark.on-the-fly.build-timeout-ms`** (default: `60000`). Apply to the Document Service Broker and bound how long a changed redaction, a revoked clearance or a changed watermark takes to apply, and how long a request waits for a redacted or watermarked copy. See the <DocLink version="v2026.5.0" product="arender" to="reference/rendition-properties#permissions-watermarks-and-redactions">Rendition properties</DocLink>.

* **`advanced.searchexplorer.default.scope`** (default: `AllDocuments`). Applies to the Web-UI (ARender Classic) and sets the scope selected when the advanced search opens: `AllDocuments`, `AllPages` (current document) or `CurrentPage`. It also applies to the quick search of the top panel when `topPanel.search.default` is `false`. See the <DocLink version="v2026.5.0" product="arender" to="reference/viewer-configuration#advanced-search-panel">viewer configuration</DocLink>.<br/>
If you ship your own full copy of `arender-hmi-configuration.xml`, the advanced search bean has a new `defaultScope` property bound to `${advanced.searchexplorer.default.scope}`. Without it, the scope is `AllDocuments` and cannot be changed.

:::warning[Default change from v2026.4.0]
The advanced search of ARender Classic now searches all the documents of a set by default, instead of the current document.

**Action required:** set `advanced.searchexplorer.default.scope=AllPages` to keep the previous behavior.
:::

### Changed and Deprecated Properties

No properties were changed or deprecated in this release.

### Deleted Properties

No properties were deleted in this release.

## 📦 Product

### Technical Changes and Security

* **Security fixes and dependency updates.** This release updates third-party dependencies and the container base images. For details, contact [ARender support](https://arondor.atlassian.net/servicedesk/customer/portals).

### Docker and Kubernetes Deployments

* **`netstat` removed from the Rendition images.** The broker and converter images no longer ship `netstat`. The pre-stop dump reads the connections from `/proc/net` and keeps the same output. If your own scripts call `netstat` inside these containers, read `/proc/net` instead.
* **Connector libraries in `/arender/client_libs`.** This folder is now on the classpath of the broker image only. If you used a custom entry point to load connector libraries, you can remove it from the broker.

### Behavior Changes

* **Permissions enforced for provider documents.** For documents opened through a provider, the broker asks the provider for the user's permissions on every request and answers `403` to any action the user may not perform: reading the document (`DOCUMENT_READ`), downloading it, printing it, uploading, reading or creating annotations. Documents opened without a provider, and ARender Classic, are not affected. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions">Permissions</DocLink>.

:::warning[Behavior change from v2026.4.0]
The shipped policies of the FileNet and Alfresco providers apply the rights of the ARender Classic connectors to Horizon users:

* **FileNet:** annotating needs the `LINK` right on the document. Updating or deleting the annotations of other users, and seeing through redactions, need `WRITE`.
* **Alfresco:** site contributors annotate, site collaborators moderate the annotations of other users and see through redactions, and site consumers only read.

The M-Files policy grants every permission except `DOCUMENT_UPLOAD`, as before.

**Action required:** review the shipped policy of your provider before the upgrade, and set your own rules if your users need more rights. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#changing-the-shipped-policy">Changing the shipped policy</DocLink>.
:::

* **Redactions applied on the server.** A user who may not see through the redactions of a provider document (`REDACTION_SEE_THROUGH`) is served the document with its redactions burnt in, on display, search, text, print and PDF download, and gets `403` on its source. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#redactions">Permissions → Redactions</DocLink>.

* **Annotation rights per annotation.** A provider can mark each annotation as read-only or locked for a user. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#annotation-flags">Annotation flags</DocLink>.

* **Annotations signed by the broker.** Annotations created or updated through the broker now get their creation or modification date, their author and the ARender version from the broker. The author is the user's login, not their display name.

* **Excel data view without download.** The source of an `.xlsx` document is served to the Horizon Excel data view with `DOCUMENT_READ` only, without `DOWNLOAD`.

## 💻 API

### REST API Changes

* **New broker endpoints:** `GET /documents/{documentId}/permissions`, `GET /documents/{documentId}/watermarks` and `GET /user`. See the <DocLink version="v2026.5.0" product="arender" to="reference/rest-api/broker-api">Broker API</DocLink>.

* **New provider endpoints, all optional:** `GET /documents/permissions`, `GET /documents/watermarks` and `GET /auth/user`. A custom provider written for an earlier version keeps working: without them, the broker grants every permission except its deny-list, uses the built-in watermarks, and cannot validate a provider token. See the <DocLink version="v2026.5.0" product="arender" to="reference/rest-api/provider-api">Provider API</DocLink>.

:::warning[Breaking change from v2026.4.0]
A custom provider without annotation storage must answer `501 Not Implemented` on `GET /annotations`. A `404` now fails the request.

A custom provider that sets no `readonly` or `locked` flag on its annotations lets every user holding `ANNOTATION_CREATE` update and delete every annotation. See <DocLink version="v2026.5.0" product="arender" to="reference/rest-api/provider-api#annotation-flags">Provider API → Annotation flags</DocLink>.
:::

### JavaScript API Changes

* **`FORBIDDEN` and `NOT_READY` errors** (ARender Horizon). `download` and the annotation commands now fail with `FORBIDDEN` when the user lacks the permission, and with `NOT_READY` until the permissions of the document have arrived. See the <DocLink version="v2026.5.0" product="arender-horizon" to="reference/javascript-api#errors">JavaScript API</DocLink>.

### Java API Changes

* **`TransformationOrder.watermark`** (rendition API). New field carrying the watermark burnt over the pages. It is set by the broker only.
* **`AskLaunchAdvancedSearchEvent.searchPanelScope`** (ARender Classic, GWT). New flag: when `true`, the search takes its scope from the search panel, as the quick search does.
