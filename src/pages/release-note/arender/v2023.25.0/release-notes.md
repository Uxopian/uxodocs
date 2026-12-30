---
title: "ARender v2023.25.0 - Release Notes"
draft: false
date: "2026-12-07"
weight: -202325
aliases:
  - /release/2023.25/
description: "A configurable default scope for the advanced search, including all the documents of a set, a fix for comments saved empty in Firefox, and security upgrades."
_build:
  list: never
---

import DocLink from '@site/src/components/DocLink';

<div className="arender-release-notes">

# ARender v2023.25.0 - Release Notes

ARender 2023.25.0 is a maintenance release on the 2023.x (ARender Classic) line. The scope the advanced search starts with can now be configured, so that it searches **all the documents** of a set from the start.

The release also fixes comments whose text was saved empty in recent Firefox versions. Embedded dependencies and container images are upgraded to address known security advisories.

---

## Security

#### Security fixes and dependency updates

`Changed` - This release includes security hardening together with updates to third-party dependencies and container base images to address known vulnerabilities. For details on the specific issues addressed, please contact [ARender support](https://arondor.atlassian.net/servicedesk/customer/portals).

---

## Developer notes

#### Default search scope

`New` - The new <DocLink version="v2023.25.0" product="arender" to="features/search#advanced-search">`advanced.searchexplorer.default.scope`</DocLink> property sets the scope selected when the advanced search opens: `AllPages` for the current document (default, unchanged behavior), `AllDocuments` for all the documents of a set, or `CurrentPage`. It also applies to the quick search of the top panel when `topPanel.search.default` is `false`.

---

## Bug fixes

#### Comments saved empty in Firefox

`Fixed` - In Firefox 148 and later, the text typed in a comment is saved again when the user submits it. Comments were saved empty in these versions, while Chrome and Edge were not affected.

---

## Changelog

| Summary | Type | Key | Linked Issues |
|---------|------|-----|---------------|
| Dependency security update | Security | AR-19010 | |
| Dependency security update | Security | AR-19017 | |
| Dependency security update | Security | AR-19026 | |
| Configurable default scope of the advanced search | Evolution | AR-16084 | TMAPR-5390 |
| Comment text saved empty in Firefox 148+ | Bug fix | AR-18917 | TMAPR-7010 |

</div>
