---
title: Standard jobs
sidebar_position: 3
date: "2004-03-21T13:21:01+02:00"
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
content_hash: 5a3ce92f0e084b9ceb9112d5d625e2503e1c33b819d2a2dccb931d0ccea8c8d7
---

## Create

The CLM can be used to create a scope from a [template](/docs/flowerdocs/install/clm/template) using the `create` job.

```properties
<clm> create --template=<template> --scope=<scope> --admin=<admin>
```

<br/>
__Parameters:__

| Parameter | Description                                                     |
| --------- | --------------------------------------------------------------- |
| template  | Template identifier (name of the folder in which it is located) |
| scope     | Identifier of the scope to be created                           |
| admin     | Name of the user who owns the new scope                         |
| ws.url    | The FlowerDocs CORE url. Example : localhost:8081/core/rest |
| user      | The admin account ID                                            |
| password  | The password for the admin account                              |

## Delete

To delete a scope, you can use the `delete` job, such as:

```properties
<clm> delete --scope=<scope>
```

## Reset

Jobs can be merged; resetting a scope can be done using the `delete` and `create` jobs:

```properties
<clm> delete create --template=<template> --scope=<scope>
```

## Update

The `update` job is used to update an existing scope.

- Components present in the template but absent from the initial scope will be added.
- Components that differ from the initial scope will be updated.
- Documents present in the initial scope but absent from the template will not be deleted.

This job can be used, for example, to update a scope's configuration without deleting existing documents.

The update can proceed even if the template doesn't include a scope.xml file. In this case, objects that may be configured in this file, as teams, and which have been created after the scope initialisation will not be removed.

<br/>
__Example:__ Update ``HR`` scope

```properties
<clm> update --template=simple --scope=HR
```

There are also more specific update jobs. These allow you to update only a certain type of configuration.

| Job            | Description                                                                  |
| -------------- | ---------------------------------------------------------------------------- |
| update-config  | Updating configuration files                                                 |
| update-model   | Update component classes, tags, categories and workflow                      |
| update-content | Updating content (documents, folders, virtual folders and tasks)             |
| update-scope   | Update scope.xml file (which manages ACLs, display names, scope teams, etc.) |

## Export

A scope can be exported using the `export` job. This job creates a template from an existing scope.

```properties
<clm> export --scope=<scope> --template=<template>
```

<br/>
__Parameters:__

| Parameter | Description                                                                          |
| --------- | ------------------------------------------------------------------------------------ |
| scope     | Identifier of the scope to be exported                                               |
| template  | Identifier of the template to be created (name of the folder in which it is located) |
| ws.url    | The FlowerDocs CORE url. Example : localhost:8081/core/rest                      |
| user      | The admin account ID                                                                 |
| password  | The password for the admin account                                                   |

By default, the scope will be exported to a `data` folder in the runtime directory.

To change the directory where the export will be stored, add the ` --data.dir=<chemin>` parameter to the command `<clm>`

<br/>
There are also more specific export jobs.

| Job                | Description                                                                  |
| ------------------ | ---------------------------------------------------------------------------- |
| export-config      | Export configuration files                                                   |
| export-model       | Export component classes, tags, categories and workflow                      |
| export-content     | Export content (documents, folders, virtual folders and tasks)               |
| export-scope       | Export scope.xml file (which manages ACLs, display names, scope teams, etc.) — composite job, equivalent to running `scope-export` |
| export-annotations | Export document's annotations                                                |

The `export` or `export-config` jobs do not get annotations. Only the `export-annotations` job export it.
Before version 2025.2.0, annotations were exported by `export-config` job.

:::note
The jobs listed above (`export-config`, `export-model`, `export-content`, `export-scope`, `export-annotations`) are composite jobs that group one or more atomic operations for convenience. The atomic operations they rely on (e.g. `scope-export`) are also available individually and are listed in the job list below.
:::

## Job list {#job-list}

Only some of the operations can be carried out. Below is a complete list of possible operations:

| Import                      | Export                      | Merge                      |
| --------------------------- | --------------------------- | -------------------------- |
| scope-import                | scope-export                | scope-merge                |
| tag-category-import         | tag-category-export         | tag-category-merge         |
| tag-class-import            | tag-class-export            | tag-class-merge            |
| document-class-import       | document-class-export       | document-class-merge       |
| folder-class-import         | folder-class-export         | folder-class-merge         |
| task-class-import           | task-class-export           | task-class-merge           |
| workflow-import             | workflow-export             | workflow-merge             |
| virtual-folder-class-import | virtual-folder-class-export | virtual-folder-class-merge |
| acl-import                  | acl-export                  | acl-merge                  |
| technical-document-import   | technical-document-export   | technical-document-merge   |
| document-import             | document-export             | document-merge             |
| folder-import               | folder-export               | folder-merge               |
| virtual-folder-import       | virtual-folder-export       | virtual-folder-merge       |
| task-import                 | task-export                 | task-merge                 |
| facts-import                |                             | facts-merge                |

In addition to these operations, there is a job to purge the caches of the **FlowerDocs Core** part named `purge-cache`.

<br/>

**Example:** Import tag classes only

```properties
<clm> tag-class-import --scope=<scope>
```

## Create the share index {#create-share-index}

The `create-share-index` job sets up the index that holds the shares of a scope. It is only needed for a scope created between versions 2026.0.0 and 2026.3.0: a scope created since has this index, and so does a scope moved from 2025 with the [reindexing job](/docs/flowerdocs/install/opensearch/os-migrate). Running it again is safe: a scope already set up is left as it is.

<br/>
__Example:__ Set up the share index of the `HR` scope

```properties
java -jar flower-docs-clm-{{version}}-bundle.jar create-share-index --scope=HR
```

<br/>
__Parameters:__

| Parameter       | Description                                                                         |
| --------------- | ----------------------------------------------------------------------------------- |
| scope           | Identifier of the scope                                                             |
| target          | OpenSearch URL _(optional, default: the value of `opensearch.uris`)_                |
| target-username | OpenSearch user name _(optional)_                                                   |
| target-password | OpenSearch user password _(optional)_                                               |
