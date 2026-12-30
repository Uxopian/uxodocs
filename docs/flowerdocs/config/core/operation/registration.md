---
title: Subscribing to an operation
sidebar_position: 1
description: Determine which operations to respond to
date: "2001-03-28T13:20:01+02:00"
custom_edit_url: null
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
content_hash: c8b9809bca70ec331e5870cc6dfa9e86b5333bc0950f8152d2ae90e0cd5d107e
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

## Subscription

An operation subscription is a `OperationHandlerRegistration` class technical document.
The tags referenced by this class are used to configure the subscription:

<Tabs>
  <TabItem value="configuration" label="Configuration">

| Tag                 | Type         | Description                                                                                                                                                  |
| ------------------- | ------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `OperationHandler`  | _string_     | OperationHandler Java class or `RestOperationHandler` (REST) URL                                                                                             |
| `ExecutionPhase`    | _choicelist_ | Operation execution phase                                                                                                                                    |
| `Action`            | _choicelist_ | Operation action                                                                                                                                             |
| `ObjectType`        | _choicelist_ | Object type to respond to                                                                                                                                    |
| `Enabled`           | _boolean_    | Determines whether the subscription is active or inactive                                                                                                    |
| `Asynchronous`      | _boolean_    | Determines whether the OperationHandler should be executed asynchronously or not                                                                             |
| `RegistrationOrder` | _integer_    | Scheduling different subscriptions to the same operation                                                                                                     |
| `StopOnException`   | _boolean_    | Determines whether operation execution should be stopped in the event of an exception (_only if synchronous_)                                                |
| `Authorization`     | _string_     | Static authorization string sent in the `Authorization` HTTP header of hook requests. Typically BASIC auth, generated using [blitter](https://www.blitter.se/utils/basic-authentication-header-generator/) (_Hook only_) |
| `InjectToken`       | _boolean_    | When `true`, FlowerDocs generates a JWT token for the current user and sends it in the `token` HTTP header. Takes precedence over `Authorization` if both are set (_Hook only_) |

  </TabItem>
</Tabs>

## Error management

When an OperationHandler fails, two tags of its subscription determine what happens next: `Asynchronous` and `StopOnException`. These rules are the same for all OperationHandlers (script, Drools, `RestOperationHandler`...) and for all operations.

- **Synchronous with `StopOnException` set to `true`**: the processing stops at the error, which is returned to the caller.
- **Synchronous with `StopOnException` set to `false`** (default): the error is logged and the processing continues.
- **Asynchronous**: the OperationHandler runs in a separate job, so its failure never stops the processing. `StopOnException` has no effect.

### Impact of a failure in the BEFORE phase

| Failing `BEFORE` handler                  | Following `BEFORE` handlers | Operation    | `AFTER` handlers (synchronous or asynchronous) |
| ----------------------------------------- | --------------------------- | ------------ | ---------------------------------------------- |
| Synchronous, `StopOnException` = `true`   | Not called                  | Not executed | Not called                                     |
| Synchronous, `StopOnException` = `false`  | Called                      | Executed     | Called, if their filters match                 |
| Asynchronous                              | Called                      | Executed     | Called, if their filters match                 |

### Impact of a failure in the AFTER phase

The operation has already been executed when the `AFTER` phase starts: a failure in this phase does not cancel it. For example, if a synchronous `AFTER` handler with `StopOnException` set to `true` fails on a document update, the user sees an error but the document has been saved with its changes.

| Failing `AFTER` handler                   | Following `AFTER` handlers (synchronous or asynchronous) | Response to the caller                       |
| ----------------------------------------- | -------------------------------------------------------- | -------------------------------------------- |
| Synchronous, `StopOnException` = `true`   | Not called                                               | Error, but the operation is not rolled back  |
| Synchronous, `StopOnException` = `false`  | Called                                                   | Success                                      |
| Asynchronous                              | Called                                                   | Success                                      |

Within a phase, OperationHandlers are called in ascending `RegistrationOrder`. The _following_ handlers are those with a higher order.

:::warning
With `StopOnException` set to `false`, a failure in the `BEFORE` phase can still prevent an `AFTER` handler from being called. The filters of the `AFTER` subscription are evaluated on the component as the `BEFORE` phase left it. If they rely on a tag that the failing handler should have filled in, they do not match and the `AFTER` handler is not called.

For example, a `BEFORE` script fills in the `Status` tag and an asynchronous `AFTER` hook is filtered on `Status` = `Validated`. If the script fails before setting the tag, the document is saved without it and the hook is not called.
:::

### Good to know

- Changes made to the component by a script before it fails are kept if the operation continues. A `RestOperationHandler` that fails leaves the component unchanged.
- An asynchronous `BEFORE` handler is not guaranteed to run before the operation. To check or change a component before it is saved, use a synchronous handler.
- If the class specified in the `OperationHandler` tag does not exist, a warning is logged and the processing continues, even with `StopOnException` set to `true`.
- Failed asynchronous jobs can be viewed and retried through the [job API](/docs/flowerdocs/apis/core/examples/job).

## Filters

### Filter evaluation

For each operation subscription, execution filters can be defined through a `com.flower.docs.domain.search.SearchRequest` object. These filters can be used to restrict the contexts in which an operation handler is executed. In this way, a subscription can be limited to components that meet the configured criteria.

:::info
To restrict the triggering of a billing process to invoices, the administrator sets the class filter equal to `Bill`.
:::

Filters are evaluated according to the context in which an operation is performed. The data that can be used to filter operations differs according to the type of operation.

An operation performed on a component exposes the component concerned through its context. In this way, its data (tags, owner, class, etc.) can be used to evaluate the defined filters. Whereas when a search is run, filters are evaluated on its criteria.

### Storage

Filters are stored through a `com.flower.docs.domain.search.SearchRequest` object. When saved, this object is serialized (XML) and saved as the document file used to define the subscription.
The naming of the file containing the filters is imposed. Its name should be `request`.

### Special features

Some operations allow the use of specific criteria.

#### Assignment

The `Id` criterion corresponds to the identifier of the user to whom the task has been assigned.
Whereas the `criterion assigned to` corresponds to the user to whom the task was assigned before the operation.

#### Task response

The `Id` criterion corresponds to the identifier of the user to whom the task has been assigned.

#### Folder contents

When performing an operation on the contents of a folder (addition or deletion), the `Id` criterion corresponds to the class identifier of the component added to or deleted from the folder.

#### Search

During a search, subscription filters can be used to react to the execution of specific searches. The filters are then compared with the search criteria.

Filter operators are interpreted as follows:

- `EQUALS_TO` presence of the criterion in the request with the indicated value.
- `CONTAINS`: presence of the criterion in the request with a value containing the string indicated in the filter.
- `STARTS_WITH`: presence of the criterion in the request with a value starting with the character string indicated in the filter.
- `ENDS_WITH`: presence of the criterion in the request with a value ending in the string indicated in the filter.
- `DIFFERENT` no criterion or present with a value different from that indicated in the filter.

For Date criteria, specific operators are used and resolved, such as :

- `GREATER_THAN` presence of the criterion in the request with a value greater than that indicated in the filter.
- `LESS_THAN` presence of the criterion in the request with a value lower than that indicated in the filter.
- `BETWEEN`: The criterion must be present in the SearchRequest with a value between the two specified.

:::info

- The `EQUALS_TO` and `DIFFERENT` operators are case-sensitive.
  <br/>
- For criteria representing user identifiers, the `${user.id}` value can be defined. This value indicates the current user ID for the session.
  :::
