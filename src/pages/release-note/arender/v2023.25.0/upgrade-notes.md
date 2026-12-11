---
title: "ARender v2023.25.0 – Upgrade Notes"
draft: false
date: "2026-12-07"
weight: -202325
_build:
  list: never
---

import DocLink from '@site/src/components/DocLink';

> **Release note:** See [v2023.25.0](../release-notes).

ARender 2023.25.0 is a maintenance release of the 2023.x line. It mostly brings security upgrades. It also adds a property to choose the scope the advanced search starts with, without changing the default. Hazelcast is unchanged, so the instances of a cluster can be upgraded one by one. No data migration or cache flush is needed.

## ⚙️ Customization and Configuration

### New Properties

* **`advanced.searchexplorer.default.scope`** (default: `AllPages`). Applies to the Web-UI and sets the scope selected when the advanced search opens: `AllPages` for the current document, `AllDocuments` for all the documents of a set, or `CurrentPage`. It also applies to the quick search of the top panel when `topPanel.search.default` is `false`. The default keeps the previous behavior. See <DocLink version="v2023.25.0" product="arender" to="features/search#advanced-search">Search</DocLink>.<br/>
If you ship your own full copy of `arender-hmi-configuration.xml`, add the `defaultScope` property to the advanced search bean. Otherwise, `advanced.searchexplorer.default.scope` is ignored and the search starts on the current document:

```xml
<property name="defaultScope" value="${advanced.searchexplorer.default.scope}" />
```

### Changed and Deprecated Properties

No properties were renamed or deprecated in this release.

### Deleted Properties

No properties were deleted in this release.

## 📦 Product

### Technical Changes and Security

* **Dependencies upgraded**: Embedded libraries and container base images have been upgraded to address known vulnerabilities. For details on the specific advisories addressed, please contact [ARender support](https://arondor.atlassian.net/servicedesk/customer/portals).

## 💻 API

### Java API Changes

* **`AskLaunchAdvancedSearchEvent`** (Web-UI, GWT). New `searchPanelScope` flag, `false` by default: when `true`, the search takes its scope from the search panel, as the quick search does. Custom code that fires this event is not affected.
