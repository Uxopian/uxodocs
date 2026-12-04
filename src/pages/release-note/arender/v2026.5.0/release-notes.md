---
title: "ARender v2026.5.0 - Release Notes"
draft: false
date: "2026-12-07"
weight: -202605
aliases:
  - /release/2026.5/
description: "Fifth minor on the 2026 line: user permissions and watermarks for provider-based deployments, followed by ARender Horizon, links in documents, multi-view drag and drop, and Classic, Rendition and security fixes."
_build:
  list: never
---

import DocLink from '@site/src/components/DocLink';

<div className="arender-release-notes">

# ARender v2026.5.0 - Release Notes

ARender 2026.5.0 is the fifth minor release on the 2026 line. It brings **user permissions** to provider-based deployments: the repository decides what each user may do with each document, the Rendition enforces it on every request, and **ARender Horizon** only offers the actions the user is allowed. **Watermarks** follow the same model: a user who is not cleared for a clean copy is served a marked one, on display, download and print. Horizon also **follows the links embedded in documents** and lets users **drag thumbnails and panels** in multi-view. Classic search, video and annotation fixes, Rendition email and download fixes, and security hardening complete the release.

As in the previous releases, the changes below are grouped by viewer: a shared **Security** section, then **ARender Horizon (React)**, **ARender Classic (GWT)**, and finally **Rendition** for backend, conversion and integration changes that apply to both viewers.

---

## Security

Applies to the whole platform (both viewers).

#### Security fixes and dependency updates

`Changed` - This release includes security hardening across the platform together with updates to third-party dependencies and container base images to address known vulnerabilities. For details on the specific issues addressed, please contact [ARender support](https://arondor.atlassian.net/servicedesk/customer/portals).

---

## ARender Horizon (React)

Changes specific to the React viewer (ARender Horizon).

### New features and improvements

#### Actions follow the user permissions

`New` - Horizon now asks the Rendition, once for each document opened, which actions the user may perform, and only offers <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#what-users-see-in-horizon">those</DocLink>. A user who may not print, download or annotate a document no longer sees a button that the server would refuse.

- **Print** is offered only with the print permission on the displayed document. When all the documents of a set are printed, the documents the user may not print are left out and the user is told which ones. A refused Ctrl+P shows a message of its own.
- **Download** offers each file (original format, PDF) only when the user's permissions cover it, from the download menu, the download dialogs and the JavaScript API alike.
- **Annotations** are shown only to users allowed to read them. Without that permission, the document opens as if it had never been annotated: no annotation, no comment pin, no Comments button.
- **Annotation tools and comments** are offered only to users allowed to create annotations. Without that permission, comments and replies stay readable, but no reply field and no status action are offered.
- **Each annotation** can also be read-only or locked for the current user, as decided by the repository: such an annotation cannot be edited, or cannot be deleted, by that user.
- **Rotations** are shown and saved for every user who may read the document, whatever their annotation permissions.
- **Upload** of a local file, from the More actions menu, is hidden unless the user is allowed to upload.

#### Excel data view without download

`Changed` - A user who may read a spreadsheet but not download it can now open it in the Excel data view. When the user's display is watermarked, the watermark is drawn over the grid.

#### Links in documents

`New` - Links embedded in a document can now be followed, as in ARender Classic: a link to a page moves the view there, a web address opens in a new tab and an email address opens the mail client. Links are recognizable before clicking, since the cursor changes over them and a web address is shown on hover. They work on text, images and empty areas, can be followed with the keyboard and are announced as links by screen readers. Anything else embedded in the document, such as a script, is never run.

#### Multi-view: drag and drop

`New` - A page thumbnail can be dragged onto the document area to open it in a new panel, at the place it is dropped. In single view, the area splits in two and the page opens in the chosen half. A panel header can be dragged to reorder the panels; every panel keeps its width.

### Developer notes

#### JavaScript API: request headers

`New` - `ARender.setRequestHeaders()` lets the host page supply headers that the viewer adds to every request it sends to the Rendition, for example a CSRF token required by a proxy. The supplier is a callback, called for each request, so a token that changes is always current. Only requests to the configured Rendition carry the headers, and the viewer's own headers are never replaced.

#### JavaScript API: reorder panels

`New` - `moveView(viewId, index)` moves a panel to another place, as dragging its header does, and the `view.moved` event tells the host when the order of the panels changes. They complete the <DocLink version="v2026.5.0" product="arender-horizon" to="reference/javascript-api#panels">panel calls of the JavaScript API</DocLink>.

### Bug fixes

#### Excel data view in a set of URLs

`Fixed` - When several URLs are opened in one call, the Excel data view of a spreadsheet of the set loads again instead of failing.

---

## ARender Classic (GWT)

Changes specific to the Classic (GWT) viewer and its connectors.

### New features and improvements

#### Search in all documents by default

`Changed` - The advanced search now searches all the documents of a set by default. The new <DocLink version="v2026.5.0" product="arender" to="reference/viewer-configuration#advanced-search-panel">`advanced.searchexplorer.default.scope`</DocLink> property sets the scope selected when the search opens: `AllDocuments` (default), `AllPages` for the current document, or `CurrentPage`. It also applies to the quick search of the top panel when `topPanel.search.default` is `false`.

### Bug fixes

#### Comments saved empty in Firefox

`Fixed` - In Firefox 148 and later, the text typed in a comment is saved again when the user submits it.

#### Documents failing to open with distributed caching

`Fixed` - With the Alfresco connector, documents open again when the distributed caching strategy is enabled for a multi-node deployment.

#### Video not displayed in a hidden frame

`Fixed` - A video loaded while the viewer frame is hidden is now displayed once the frame is shown, instead of playing its sound over a grey page.

#### Animated GIFs

`Fixed` - Animated GIFs loop again, instead of stopping after the first play.

---

## Rendition

Backend, conversion and integration changes that apply regardless of the viewer.

### New features and improvements

#### User permissions

`New` - For documents opened through a <DocLink version="v2026.5.0" product="arender-horizon" to="guides/integration/providers">provider</DocLink>, the Rendition now asks the provider which actions each user may perform on each document, and enforces the answer on every request, as described in <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions">Permissions</DocLink>: reading the document, downloading its original or its PDF rendition, printing, uploading, reading and creating annotations. A request the user is not allowed is refused, whoever sends it, so a client that calls the Rendition directly gets the same answer as Horizon. Permissions are asked on every request and never cached, so a change in the repository applies at once.

- The FileNet, Alfresco and M-Files providers read a <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#permission-policy">permission policy</DocLink> from their own configuration, so each deployment decides what download, print or annotation means for its users.
- A <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#broker-deny-list">deny-list</DocLink> per provider in the Rendition withdraws permissions from every user of that provider, whatever the provider grants.
- Rights on each annotation travel with the annotation itself, as <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#annotation-flags">annotation flags</DocLink>, so a repository that secures each annotation separately is supported.
- A user who may not see through <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/permissions#redactions">redactions</DocLink> is served the document with its redactions applied, on display, search, text, print and PDF download.

Documents opened without a provider, and ARender Classic, keep their current behavior.

#### Watermarks

`New` - For each user, each document and each action (display, download, print), the provider decides whether the user gets a clean copy or a marked one, and with which mark. A user who is not cleared for a clean copy always gets the marked one, and a download in the original format is replaced by the marked PDF. A watermark is a line of free text that can include the reader's name and the date and time the document was served. It is centered, placed at the top left, or repeated across the whole page, adjusts to the page size, and follows the ARender font configuration. Built-in watermarks are used when the provider defines none: a confidentiality notice and a trace mark for each action. See <DocLink version="v2026.5.0" product="arender-horizon" to="guides/features/watermarks">Watermarks</DocLink>.

#### M-Files: annotations and per-user rights

`New` - The M-Files provider now supports annotations, stored as XFDF files on the file system like the M-Files connector of ARender Classic. In M-Files Web and M-Files Desktop, each Horizon user now gets their own rights: the vault application signs a short-lived statement of the user's rights on the document, Horizon sends it with every request, and the M-Files provider answers <DocLink version="v2026.5.0" product="arender-horizon" to="guides/integration/m-files#permissions">permissions</DocLink> from it. One provider can serve several vaults.

### Developer notes

#### Integrator tokens validated by the provider

`New` - The Rendition can read the user token from a header chosen by the integrator and have it validated by the provider that issued it, so integrations with their own security, and no OAuth2 server, can secure the Rendition (see <DocLink version="v2026.5.0" product="arender-horizon" to="concepts/security-model#token-validated-by-a-provider">Token validated by a provider</DocLink>). The provider token is also validated when `arender.security.enabled` is `false`, so <DocLink version="v2026.5.0" product="arender-horizon" to="concepts/security-model#classic-and-horizon-on-one-broker">ARender Classic and Horizon can share one Rendition</DocLink>.

#### Connector libraries in Docker

`Fixed` - Connector libraries mounted in `/arender/client_libs` are now on the classpath of the Rendition images, so connectors load in Docker without a custom entry point.

### Bug fixes

#### Annotations missing from a downloaded PDF

`Fixed` - A PDF downloaded with editable annotations now carries every annotation: arrows, measures, freehand strokes, polylines and polygons are no longer missing, and text boxes and comment markers look the same as in the viewer, whatever PDF reader opens the file. A PDF downloaded with annotations from Horizon no longer arrives without any annotation when the repository does not date them.

#### Emails with lists

`Fixed` - Lists in the body of an email are displayed correctly.

#### Email background image

`Fixed` - An email whose background image is an embedded attachment now shows its background and its text.

---

## Changelog

| Summary | Viewer | Type | Key | Linked Issues |
|---------|--------|------|-----|---------------|
| Security hardening | Both | Security | AR-18959 | |
| Dependency security update | Both | Security | AR-18971 | |
| Dependency security update | Both | Security | AR-19007 | |
| Dependency security update | Both | Security | AR-19016 | |
| Dependency security update | Both | Security | AR-19025 | |
| Dependency security update | Horizon | Security | AR-18985 | |
| Viewer actions follow the user permissions | Horizon | Evolution | AR-18901 | |
| Read the user permissions of each document | Horizon | Evolution | AR-18916 | |
| Print only with the print permission | Horizon | Evolution | AR-18922 | |
| Print a set without the documents the user may not print | Horizon | Evolution | AR-18934 | |
| Download only with the download permissions | Horizon | Evolution | AR-18936 | |
| Upload only with the upload permission | Horizon | Evolution | AR-18937 | |
| Annotation actions follow the annotation permissions | Horizon | Evolution | AR-18938 | |
| Permissions asked once per set | Horizon | Evolution | AR-18939 | |
| Annotations shown only with the read permission | Horizon | Evolution | AR-17806 | |
| Annotation tools and comments only with the create permission | Horizon | Evolution | AR-18967 | |
| Read-only and locked annotations | Horizon | Evolution | AR-18987 | |
| Rotations shown and saved for every reader | Horizon | Evolution | AR-18992 | |
| Excel data view without the download permission | Horizon | Evolution | AR-19001 | |
| Watermark drawn over the Excel data view | Horizon | Evolution | AR-19009 | |
| Follow the links embedded in a document | Horizon | New feature | AR-18591 | |
| Multi-view: drag a thumbnail into a panel, reorder panels | Horizon | New feature | AR-18867 | |
| Request headers supplied by the host page | Horizon | New feature | AR-18966 | |
| Excel data view fails in a set of URLs | Horizon | Regression | AR-18949 | |
| Search in all documents by default | Classic | Evolution | AR-16084 | TMAPR-5390 |
| Comment text saved empty in Firefox 148+ | Classic | Bug fix | AR-18917 | TMAPR-7010 |
| Documents fail to open with distributed caching (Alfresco) | Classic | Bug fix | AR-18588 | TMAPR-6959 |
| Video not displayed in a hidden frame | Classic | Bug fix | AR-18962 | |
| Animated GIFs no longer loop | Classic | Bug fix | AR-18983 | |
| User permissions enforced by the Rendition, per-provider deny-list | Both | New feature | AR-18777 | |
| Document read permission checked on every request | Both | Evolution | AR-18953 | |
| Per-annotation rights carried by the annotation | Both | Evolution | AR-18986 | |
| Permission policy of the FileNet, Alfresco and M-Files providers | Both | New feature | AR-18864 | |
| Redactions applied for users who may not see through them | Both | New feature | AR-18795 | |
| Spreadsheet source served to the Excel data view without download | Both | Evolution | AR-19000 | |
| Watermark content, position and repeat mode | Both | New feature | AR-18658 | |
| Watermarks enforced for display, download and print | Both | New feature | AR-18898 | |
| Watermarks defined in the provider configuration | Both | New feature | AR-18972 | |
| M-Files provider: annotations | Both | New feature | AR-19003 | |
| M-Files provider: per-user rights | Both | New feature | AR-19005 | |
| Integrator token header validated by the provider | Both | New feature | AR-18868 | |
| Provider token validated with security disabled | Both | Bug fix | AR-19006 | |
| Connector libraries not loaded in Docker | Both | Bug fix | AR-18579 | |
| Annotations missing from a PDF downloaded with editable annotations | Both | Bug fix | AR-16610 | |
| PDF downloaded from Horizon without its annotations | Both | Bug fix | AR-19019 | |
| Lists in an email displayed incorrectly | Both | Bug fix | AR-15597 | TMAPR-5262 |
| Email background image not displayed | Both | Bug fix | AR-18772 | TMAPR-5198 |

</div>
