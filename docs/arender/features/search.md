---
title: Search
last_update:
  date: '2026-03-06T18:23:33.786Z'
  author: CI/CD Bot
content_hash: 54f5d4aecd652546a6769e2272bfa159b47efc09608fc10064de7db1545d961b
---

## Search text

Click on the "Search text" area and enter the text you need to search.

![image](/img/arender/new/search1.png)

For example, enter "Solution" as word and click on "Enter" key:

![image](/img/arender/new/search2.png)

## Advanced search

### General

Advanced search is accessible from the search explorer. By default, it is enabled.
The width of the explorer is configurable.

![image](/img/arender/features/search/search-explorer.png)

| Property                        | Description                      | Default value |
| ------------------------------- | -------------------------------- | ------------- |
| advanced.searchexplorer.enabled | Activate search explorer         | true          |
| documentnavigator.search.width  | Change the width of the explorer | 400           |

```properties
advanced.searchexplorer.enabled=true
```

### Use

Click on the search box and enter the term(s) you are looking for.

#### Search Options

Several search options are available.

To the right of the search area there are:

- Case-sensitive button: upper and lower case texts can be treated as separate (case-sensitive) or equivalent (case-insensitive).
- The accents sensitive button: the sensitivity of the accent is linked to the consideration of accents.
- Regular expressions button: Regular expressions (“regex”) are templates used to match character combinations in strings.

![image](/img/arender/features/search/sensitive-button-en.png)

If you click on the button to the left of the search box, two drop-down lists will appear.

The drop-down list on the left allows you to choose the scope of the search:

- The whole document
- Current page
- All documents

The scope selected when the search explorer opens is configurable. The explorer returns to this scope when the search is reset.
It is also the scope of the search from the top panel when `topPanel.search.default` is `false`, since that search opens in the search explorer.

| Property                              | Description                                                                                                                                                                                      | Default value |
| ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------- |
| advanced.searchexplorer.default.scope | Scope selected by default: `AllPages` (the whole document), `CurrentPage` or `AllDocuments` (all the documents of a set, searched one after the other). Any other value falls back to `AllPages` | AllPages      |

```properties
advanced.searchexplorer.default.scope=AllDocuments
```

:::note
If you ship your own full copy of `arender-hmi-configuration.xml`, add the `defaultScope` property to the `advancedSearchOptions` bean. Otherwise, `advanced.searchexplorer.default.scope` is ignored and the search starts on the current document.

```xml
<property name="defaultScope" value="${advanced.searchexplorer.default.scope}" />
```

:::

The drop-down list on the right allows you to choose the target content of the search:

- With annotations
- Without annotations
- Only annotations

![image](/img/arender/features/search/list-box-en.png)

#### Launch the search

ARender offers several types of search:

- The classic search
- The search that highlights the text corresponding to the search on the document
- The search that redact the text corresponding to the search on the document

If you have enabled the redact property and you have the rights to it, the search and delete button will appear.

The search button that highlights the results is enabled by default.

| Property                                         | Description                              | Default value |
| ------------------------------------------------ | ---------------------------------------- | ------------- |
| advanced.searchexplorer.search.highlight.enabled | Activate the search and highlight button | true          |

```properties
advanced.searchexplorer.search.highlight.enabled=true
```

The results will appear in the search explorer and the text corresponding to the search will be highlighted on the document.

#### Management of research results

With the header buttons you can refresh the search results (1), reset the search (2) and reduce/expand (3) the display of the results.

![image](/img/arender/features/search/header-buttons.png)
