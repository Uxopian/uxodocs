---
title: Error codes
sidebar_position: 6
description: Every error code FlowerDocs can return, and what to do about it.
date: "2026-11-16T00:00:00+01:00"
---

Every error FlowerDocs Core returns carries a code: `F00xxx` for **functional** errors
(something about the request, the data or the caller's rights — usually fixable by the
caller) and `T00xxx` for **technical** errors (the platform itself failed — search engine,
storage, directory). The tables below list every code, when it is returned and what to do
about it. Deprecated codes are not listed.

:::tip[In case of doubt]
Send the message and the Core log of the time of the error to Uxopian support: they help you analyse it.
:::

## How an error reaches the caller

- **REST**: Core answers with the HTTP status of the code (column *HTTP*), the headers `code` and `message`, and the body `{"code": "F00328", "message": "F00328: …"}`. The message always starts with the code.
- **GUI**: shows the server message. `F00039` and `T00001` are shown as they are, without the generic header.
- **Operation handlers**: Core passes on the code of a remote (REST) operation handler's error, read from the body or the `code` header, but only as a technical code. It reads the code as a `T` code, so a handler that answers an `F` code (e.g. `F00039`) does not get its code through. A Java operation handler can throw any code directly, using the `FunctionalErrorCode` / `TechnicalErrorCode` enum.
- **HTTP 500 for many functional codes**: most older functional codes still answer 500. Only the codes listed with 400, 403 or 404 use a client-error status.

## Error blocks

| Block | Domain                                      |
| ----- | ------------------------------------------- |
| F000  | Components and search                       |
| F001  | Folders                                     |
| F002  | Classes                                     |
| F003  | Security, sign-in and roles                 |
| F004  | Tasks                                       |
| F006  | Scopes                                      |
| F007  | Document files                              |
| F008  | Shares                                      |
| F009  | Tag categories and tag classes              |
| F010  | Reservations                                |
| F011  | Delegations                                 |
| F013  | Annotations and data masking                |
| F014  | Processes (workflows)                       |
| F015  | Versions                                    |
| F016  | Status (closed, draft)                      |
| F017  | Favorites                                   |
| F018  | Text content index                          |
| F020  | Logos                                       |
| T000  | General technical errors                    |
| T001  | Component storage                           |
| T002  | Class, scope, fact and saved-search storage |
| T003  | Process storage                             |
| T005  | Login history storage                       |
| T006  | Scope storage                               |
| T007  | File storage                                |
| T0080 | Tag class storage                           |
| T0085 | Tag category storage                        |
| T010  | ACL storage, users, groups and tokens       |
| T011  | Dates and other                             |
| T013  | Delegation storage                          |
| T015  | Archives and exports                        |
| T016  | Jobs                                        |
| T018  | Text content index                          |
| T019  | Text extraction                             |
| T020  | Annotations                                 |
| T021  | History entries (facts)                     |
| T022  | Caches                                      |
| T0230 | OpenSearch reindex                          |
| T0231 | Shares                                      |

## Functional errors

### F000xx · Components and search

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00000` | `{message}` | 500 | A generic refusal whose message says what went wrong. | An operation handler changed a component or content in a way the operation does not allow; updating a favorite of a user who has none. | Read the message: it names the object. Check the operation handlers configured on the scope. |
| `F00001` | `Cannot process an empty list of documents` | 500 | The request carries no document or component to process. | Creating, updating or deleting components with an empty list. | Send at least one component. |
| `F00005` | `The supplied document {documentId} is invalid. It must contain data` | 500 | The component sent has no data (class, tags…). | Creating or updating a component. | Send the component with its data block. |
| `F00008` | `Class must be set for each component` | 500 | A component was sent without a class. | Creating or updating a component. | Set the class id on every component. |
| `F00009` | `The component class with id {classId} does not exits but is set to component with id {componentId}` | 500 | The class set on the component does not exist in the scope. | Creating or updating a component. | Check the class id, or create the class first. |
| `F00012` | `The component {componentId} does not exist` | 500 | The component does not exist. | Getting, updating, versioning or deleting a component by id; getting a document's files; thumbnails. | Check the id and the scope. |
| `F00013` | `The provided creation date '{creationDate}' is later than server one.` | 500 | The creation date sent is later than the server's clock. | Creating a component with an explicit creation date. | Send a date in the past, or let the server set it. |
| `F00016` | `The category of component {componentId} is {componentCategory} whereas the category of class {classId} is {classCategory}` | 500 | The component's category does not match its class's category (e.g. a folder with a document class). | Creating or updating a component. | Use a class of the same category as the component. |
| `F00020` | `The component {componentId} is invalid: the value {value} is not an allowed choice for tag {tagName}` | 500 | A tag value is not one of the allowed choices of its choice list. | Creating or updating a component. | Use a value listed in the tag class. |
| `F00023` | `Criterion operator is not correctly set, correct values are {allowedOperators}` | 500 | A search criterion has an unknown operator. | Search requests. | Use one of the operators the message lists. |
| `F00024` | `Criterion type is not correctly set, correct values are {allowedTypes}` | 500 | A search criterion has an unknown type. | Search requests. | Use one of the types the message lists. |
| `F00026` | `Criterion name must be set` | 500 | A search criterion has no name. | Search requests. | Name the field the criterion filters on. |
| `F00027` | `Criterion value must be set` | 500 | A search criterion has no value. | Search requests. | Give the criterion a value. |
| `F00029` | `Order name must be set` | 500 | A sort clause has no field name. | Search requests. | Name the field to sort on. |
| `F00030` | `Order type is not correctly set, correct values are {allowedDirections}` | 500 | A sort clause has an unknown direction. | Search requests. | Use one of the values the message lists. |
| `F00031` | `Criteria item is not correctly set, correct values are {allowedItemTypes}` | 500 | A search criteria item is malformed. | Search requests. | Use one of the item types the message lists. |
| `F00032` | `The tags {tagNames} are not allowed for component {componentId} of class {classId}` | 500 | The component carries tags its class does not declare. | Creating or updating a component. | Remove the tags, or add them to the class. |
| `F00033` | `The component {componentId} is invalid: the tag {tagName} is mandatory for class {classId}` | 500 | A mandatory tag is missing. | Creating or updating a component; answering a task whose answer requires the tag. | Fill in the tag the message names. |
| `F00034` | `The component {componentId} is invalid: the value '{value}' does not match expected pattern for tag '{tagName}'` | 500 | A tag value does not match the pattern set on its tag class. | Creating or updating a component. | Enter a value in the expected format. |
| `F00035` | `Component to update has no Id set` | 500 | The component to update has no id. | Updating a component. | Send the id of the component to update. |
| `F00036` | `The component {componentId} is invalid: the value '{value}' is not valid for tag {tagName}` | 500 | A tag value is not valid for its type (date, number, boolean…). | Creating or updating a component. | Enter a value of the tag's type. |
| `F00037` | `Component {componentId} of class {classId} has a multivalued tag {tagName} whereas it is not referenced as multivalued` | 500 | Several values were sent for a tag that takes only one. | Creating or updating a component. | Send a single value, or make the tag multivalued in the class. |
| `F00038` | `The component {componentId} has an invalid conditional tag {tagName} with value {value}` | 500 | A conditional tag value is not allowed for the value of the tag it depends on. | Creating or updating a component. | Pick a value allowed for the parent tag's value. |
| `F00039` | `{message}` | 500 | A business rule refused the operation; the message comes from the rule. | FlowerDocs itself never raises it; it is for custom operation handlers. The GUI shows its message as it is. | Read the message: it is the rule's own text. |
| `F00040` | `The component {componentId} is invalid: the tag name '{tagName}' is duplicated` | 500 | The same tag appears twice on the component. | Creating or updating a component. | Send each tag once. |

### F001xx · Folders

| Code     | Message (EN)                                                                                          | HTTP | Meaning                                                  | When it is returned          | What you can do                                             |
| -------- | ----------------------------------------------------------------------------------------------------- | ---- | -------------------------------------------------------- | ---------------------------- | ----------------------------------------------------------- |
| `F00117` | `The component {componentId} is already a child of {folderId}` | 500  | The component is already a child of this folder.         | Adding children to a folder. | Do not add it twice.                                        |
| `F00118` | `Folder {folderId} has a child with class {childClassId} but it is not allowed for folder class {folderClassId}` | 500  | The folder class does not accept children of this class. | Adding children to a folder. | Add the child class to the folder class's allowed children. |
| `F00119` | `Folders {folderIds} can not be deleted since they have at least a child` | 500  | A folder that still has children cannot be deleted.      | Deleting folders.            | Remove its children first.                                  |

### F002xx · Classes

| Code     | Message (EN)                                                                            | HTTP | Meaning                                              | When it is returned                                                    | What you can do                                            |
| -------- | --------------------------------------------------------------------------------------- | ---- | ---------------------------------------------------- | ---------------------------------------------------------------------- | ---------------------------------------------------------- |
| `F00201` | `The list of component class must not be empty` | 500  | The request carries no class to process.             | Creating or updating classes (document, folder, virtual folder, task). | Send at least one class.                                   |
| `F00202` | `A component class already exist with the id {classId}` | 500  | A class with this id already exists.                 | Creating a class.                                                      | Pick another id, or update the existing class.             |
| `F00203` | `The component class {classId} has no data set` | 500  | The class has no data.                               | Creating or updating a class.                                          | Send the class with its data block.                        |
| `F00204` | `The component class {classId} has no category set` | 500  | The class has no category.                           | Creating or updating a class.                                          | Set the category (DOCUMENT, FOLDER, VIRTUAL_FOLDER, TASK). |
| `F00205` | `The tag class(es) do(es) {tagClassIds} not exist but are referenced for component class {classId}` | 500  | The class references tag classes that do not exist.  | Creating or updating a class; validating a component's tags.           | Create the tag classes first, or remove the references.    |
| `F00206` | `The component classes {classIds} of category {category} do not exist` | 500  | The class does not exist.                            | Getting or updating a class by id; the logo administration screen.     | Check the class id and the scope.                          |
| `F00207` | `The component class {classId} category has been changed from {oldCategory} to {newCategory}` | 500  | The category of an existing class cannot be changed. | Updating a class.                                                      | Create a new class with the other category.                |
| `F00208` | `The component class {classId} of category {category} does not reference a valid security object: {aclId}` | 500  | The class does not point to a valid ACL.             | Creating or updating a class.                                          | Set an existing ACL as the class's security object.        |

### F003xx · Security, sign-in and roles

| Code     | Message (EN)                                                                                                                                                                                                 | HTTP | Meaning                                                                                                        | When it is returned                                                                                                                             | What you can do                                                                      |
| -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---- | -------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------ |
| `F00301` | `Cannot process an empty list of ACL` | 500  | The request carries no ACL to process.                                                                         | Creating or updating ACLs.                                                                                                                      | Send at least one ACL.                                                               |
| `F00302` | `Not allowed to create the scope {scopeId}` | 403  | The user is not allowed to create a scope.                                                                     | Creating a scope.                                                                                                                               | Use a SYSTEM_ADMIN account.                                                          |
| `F00303` | `Not allowed to delete the scope {scopeId}` | 403  | The user is not allowed to delete a scope.                                                                     | Deleting a scope.                                                                                                                               | Use a SYSTEM_ADMIN account.                                                          |
| `F00306` | `Not allowed to store a component of class {classId}` | 500  | The user is not allowed to create a component of this class.                                                   | Creating a component.                                                                                                                           | Grant [`CREATE`](/docs/flowerdocs/config/core/securite/acl) on the class's ACL. |
| `F00308` | `Not allowed to update the component {componentId} of class {classId}` | 500  | The user is not allowed to update this component.                                                              | Updating a component; changing a document's class.                                                                                              | Grant [`UPDATE`](/docs/flowerdocs/config/core/securite/acl) on the component's ACL ([`UPDATE_SECURITY`](/docs/flowerdocs/config/core/securite/acl) too to change its ACL). |
| `F00309` | `Not allowed to delete the component {componentId} of class {classId}` | 500  | The user is not allowed to delete this component.                                                              | Deleting a component (a closed component cannot be deleted); creating a component directly in the DELETED status without the delete permission. | Grant [`DELETE`](/docs/flowerdocs/config/core/securite/acl) on the component's ACL ([`ADMINISTRATION`](/docs/flowerdocs/config/core/securite/acl) where only administrators may delete, or to delete another user's draft); reopen a closed component first. |
| `F00314` | `The class {classId} has an invalid referenced ACL {aclId}` | 500  | The class points to an ACL that cannot be resolved.                                                            | Any access to a component of that class.                                                                                                        | Fix the class's security object.                                                     |
| `F00315` | `Invalid user type {userType} has been retrieved from security context for user {userId}` | 500  | The signed-in user's identity is of an unexpected type.                                                        | Authentication.                                                                                                                                 | Check the authentication configuration (custom user provider).                       |
| `F00316` | `User {userId} is not allowed to access to {scopeId}` | 500  | The user is not allowed in this scope.                                                                         | Signing in to a scope; any request to a scope.                                                                                                  | Add the user (or a group) to the scope's ACL.                                        |
| `F00317` | `You are not allowed to modify the scope {scopeId}` | 403  | The user is not allowed to modify this scope.                                                                  | Updating a scope.                                                                                                                               | Use an administrator account.                                                        |
| `F00318` | `ACL {aclId} has no ACE set` | 500  | An ACL has no entry.                                                                                           | Creating or updating an ACL.                                                                                                                    | Add at least one entry.                                                              |
| `F00319` | `ACL {aclId} 's ACE has no grant value set` | 500  | An ACL entry does not say whether it grants or denies.                                                         | Creating or updating an ACL.                                                                                                                    | Set the grant value of each entry.                                                   |
| `F00320` | `ACL {aclId} 's ACE has no principal` | 500  | An ACL entry has no principal (user or group).                                                                 | Creating or updating an ACL.                                                                                                                    | Name at least one principal per entry.                                               |
| `F00321` | `ACL {aclId} 's ACE has no permission` | 500  | An ACL entry has no permission.                                                                                | Creating or updating an ACL.                                                                                                                    | Give each entry at least one permission.                                             |
| `F00322` | `ACL(s) {aclIds} do not exist` | 500  | The ACL does not exist.                                                                                        | Getting, updating or deleting an ACL.                                                                                                           | Check the ACL id.                                                                    |
| `F00323` | `Failed to change password for user {userId}: given passwords are null or mismatch` | 500  | The new passwords are empty or do not match.                                                                   | Changing a password in the GUI.                                                                                                                 | Enter the same new password twice.                                                   |
| `F00324` | `The credentials of user {userId} are invalid` | 500  | The user name or password is wrong.                                                                            | Signing in (GUI, REST, token); changing a password.                                                                                             | Check the credentials.                                                               |
| `F00325` | `The user is not allowed to update the content of component {componentId}` | 500  | The user is not allowed to change this document's content (files, annotations).                                | Adding, replacing, renaming or deleting a document's files; editing annotations.                                                                | Grant [`UPDATE_CONTENT`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL (adding files also accepts [`ADD_CONTENT`](/docs/flowerdocs/config/core/securite/acl), deleting files [`DELETE_CONTENT`](/docs/flowerdocs/config/core/securite/acl), replacing files both [`DELETE_CONTENT`](/docs/flowerdocs/config/core/securite/acl) and [`ADD_CONTENT`](/docs/flowerdocs/config/core/securite/acl)). |
| `F00326` | `Change the password of user {userId} is not allowed` | 500  | The user is not allowed to change another user's password.                                                     | Changing a password.                                                                                                                            | Only the user themself, a USERS_MANAGER or a SECURITY_ADMIN can.                     |
| `F00327` | `The user is not allowed to create technical fact` | 500  | The user is not allowed to create history entries (facts).                                                     | Creating facts through the API.                                                                                                                 | Use an ADMIN account.                                                                |
| `F00328` | `Not allowed to perform this operation, one of the following roles is required: {requiredRoles}` | 403  | The user lacks the role the operation needs; the message lists the roles.                                      | Administration and role-gated operations (REST, GUI, MCP tools), e.g. the recycle bin.                                                          | Give the user one of the listed roles.                                               |
| `F00329` | `Your {userRole} role lets you edit the data model, not delete {objectId}. This action is reserved for the ADMIN or SYSTEM_ADMIN profile.` | 403  | Deleting part of the data model (class, tag category, process, tag value) is reserved for full administrators. | Deleting a class, tag category, process or tag value.                                                                                           | Ask an ADMIN or SYSTEM_ADMIN.                                                        |
| `F00330` | `Your {userRole} role lets you choose the ACL of a class when you create it, not change the ACL of {classId}, which secures everything that uses the class. This action is reserved for the ADMIN or SYSTEM_ADMIN profile.` | 403  | The ACL of an existing class can only be changed by a full administrator.                                      | Updating a class's ACL.                                                                                                                         | Ask an ADMIN or SYSTEM_ADMIN.                                                        |
| `F00331` | `User {userId} account is temporary locked, try again later or contact your administrator` | 500  | The account is temporarily locked after too many failed sign-ins.                                              | Signing in.                                                                                                                                     | Wait and try again, or ask an administrator to unlock it.                            |
| `F00332` | `Only a system administrator is authorized to unlock an account` | 500  | Only a system administrator can unlock an account.                                                             | Unlocking an account.                                                                                                                           | Use a SYSTEM_ADMIN account.                                                          |
| `F00333` | `Not allowed to modify the privileged profile {profileName}` | 403  | The user cannot add people to a privileged profile (e.g. ADMIN, SYSTEM_ADMIN).                                 | Editing users, groups or scope profiles.                                                                                                        | Ask someone who holds that profile's role.                                           |
| `F00335` | `Your {userRole} role lets you change the profiles of the scope {scopeId}, not {field}. This action is reserved for the ADMIN or SYSTEM_ADMIN profile.` | 403  | An identity manager may change the scope's profiles, not the scope itself.                                     | Updating a scope's description, languages, display names or ACL.                                                                                | Ask an ADMIN or SYSTEM_ADMIN.                                                        |
| `F00336` | `You cannot restore {componentId}: its class '{classId}' is technical. Restoring or purging the documents, folders and tasks of a technical class is reserved for the ADMIN or SYSTEM_ADMIN profile.` | 403 | A recovery bin manager cannot restore, purge or change a component of a technical class from the recovery bin. The message says purge or change instead of restore accordingly. | Restoring, purging or updating a document, folder or task of a technical class in the recovery bin. | Ask an ADMIN or SYSTEM_ADMIN. |
| `F00337` | `The team id {teamId} is already used by another team of the scope. Team ids must be unique.` | 409 | A scope update repeats a team id. | Updating a scope. | Give each team of the scope its own id. |

### F004xx · Tasks

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00412` | `The user is not allowed to apply the reasoned answer` | 500 | The user is not allowed to apply this answer. | Answering a task. | Grant [`APPLY_ANSWER`](/docs/flowerdocs/config/core/securite/acl) on the task's ACL. |
| `F00413` | `At least one required attachment is missing on task {taskId}` | 500 | A mandatory task attachment is missing. | Answering or updating a task. | Attach the required document. |
| `F00414` | `An attachment was found but this task does not accept attachments {taskId}` | 500 | The task does not accept attachments. | Answering or updating a task. | Remove the attachments. |
| `F00415` | `An attachment was found from a class not accepted as attachments on task {taskId}` | 500 | The attachment's class is not accepted by this task. | Answering or updating a task. | Attach a document of an accepted class. |
| `F00416` | `A readOnly attachment was being updated on task {taskId}` | 500 | A read-only attachment was changed. | Answering or updating a task. | Leave read-only attachments unchanged. |
| `F00417` | `The monovalued attachment {attachmentName} has more than one occurrence on task {taskId}` | 500 | A single-valued attachment was given several times. | Answering or updating a task. | Attach one document only. |
| `F00418` | `The task {taskId} is already reserved by another user, you cannot assign it to yourself` | 500 | The task is reserved by another user. | Answering, assigning or updating a task. | Wait for it to be released, or ask that user. |
| `F00419` | `The answer {answerId} you tried to apply does not exist in task class {taskClassId}` | 500 | The answer does not exist in the task class. | Answering a task. | Use one of the class's answers. |
| `F00420` | `The user is not allowed to assign the task {taskId} of class {classId}` | 500 | The user is not allowed to assign this task. | Assigning a task. | Grant [`ASSIGN`](/docs/flowerdocs/config/core/securite/acl) on the task's ACL. |
| `F00421` | `The user is not allowed to appropriate the task {taskId} of class {classId}` | 500 | The user is not allowed to take this task. | Taking (appropriating) a task. | Grant [`APPROPRIATE`](/docs/flowerdocs/config/core/securite/acl) (or [`ASSIGN`](/docs/flowerdocs/config/core/securite/acl)) on the task's ACL. |
| `F00422` | `The user is not allowed to appropriate the task {taskId} of class {classId} already assigned` | 500 | The user is not allowed to take a task already assigned to someone else. | Taking an assigned task. | Grant [`APPROPRIATE_ALREADY_ASSIGNED`](/docs/flowerdocs/config/core/securite/acl) on the task's ACL. |
| `F00423` | `The task {taskId} is not assigned to the user` | 500 | The task is not assigned to this user. | Answering, updating or deleting a task. | Assign the task to the user first. |
| `F00433` | `The answer is invalid: the tag {tagName} is mandatory` | 500 | The answer is missing a mandatory tag. | Answering a task. | Fill in the tag the message names. |
| `F00434` | `The answer is invalid: the tag {tagName} is monovalued` | 500 | The answer gives several values for a single-valued tag. | Answering a task. | Send a single value. |

### F006xx · Scopes

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00601` | `The symbolic name of a scope must be unique. One of {scopeIds} already exists` | 500 | A scope with this id already exists. | Creating a scope. | Pick another id. |
| `F00605` | `The provided list of scope must not be empty` | 500 | The request carries no scope. | Creating scopes. | Send at least one scope. |

### F007xx · Document files

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00702` | `The access to files of document {documentId} is not allowed.` | 500 | The user is not allowed to read this document's files. | Downloading or viewing a document's files. | Grant [`READ_CONTENT`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F00703` | `At least one of the files in document {documentId} has no identifier` | 500 | A file of the document has no id. | Creating or updating a document. | Give every file an id (the temporary file id from the upload). |
| `F00704` | `The file {fileId} cannot be found` | 500 | The file does not exist on the document. | Renaming or getting a file. | Check the file id. |

### F008xx · Shares

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00802` | `The ending date {endDate} is after the current date {currentDate}` | 500 | The share's end date is in the past. | Creating a share. | Pick an end date in the future. |
| `F00805` | `The maximum duration of a share is {maxDurationDays} days.` | 500 | The share's end date is beyond the maximum duration of a share, 90 days. | Creating a share. | Pick an end date within 90 days. The maximum cannot be raised. |
| `F00806` | `The share cannot be created without a recipient: add at least one recipient email address.` | 500 | The share has no recipient. | Creating a share. | Add at least one recipient email address. |
| `F00807` | `The recipient address '{recipientAddress}' is not a valid email address. Enter it in the form name@example.com.` | 500 | A recipient address is not a valid email address. | Creating a share. | Enter it as name@example.com. |
| `F00808` | `The address {address} is not allowed to open share {shareId}: only the addresses chosen by the person who shared it can.` | 403 | The address given is not a recipient of the share. | A recipient signing in to a share; recording a recipient's view or download. | Use the address the share was sent to. |
| `F00810` | `The share search cannot filter on {field} with the operator {operator} and the values {values}. It filters on: {allowedFields}.` | 400 | The share search cannot filter this way. | Searching shares. | Filter on one of the fields the message lists. |
| `F00811` | `The share search cannot sort on {field}. It sorts on: {allowedFields}.` | 400 | The share search cannot sort on this field. | Searching shares. | Sort on one of the fields the message lists. |
| `F00812` | `You cannot open share {shareId}: only the user who created it, an administrator, or a user who can read one of its documents can open it.` | 403 | The user cannot open this share. | Getting a share in FlowerDocs. | Only its creator, an administrator, or a user who can read one of its documents can. |
| `F00814` | `The share {shareId} ended on {endDate}: the end date its sender set has passed. Ask the sender to share the documents with you again.` | 403 | The share has ended. | A recipient opening a share. | Ask the sender to share the documents again. |
| `F00823` | `The share search cannot look for the shares of {objectType} {objectId}: it only looks for the shares of a DOCUMENT.` | 400 | Only the shares of a document can be searched. | Searching the shares of a component. | Search on a document. |
| `F00824` | `You cannot share document {documentId}: sharing a document needs the Share permission on it, and you do not have it on this one, or you cannot read it, or it does not exist. Ask an administrator, or whoever manages the security of this document, to grant you the Share permission on it.` | 403 | The user cannot share this document. | Creating a share. | Grant [`SHARE`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL, and make sure the user can read it. |
| `F00825` | `The share {shareId} does not exist: it may have been deleted, or the link is wrong. Ask the sender for a new link.` | 404 | The share does not exist. | Getting or opening a share. | Check the link, or ask the sender for a new one. |
| `F00826` | `The link to share {shareId} is not valid: it was changed or comes from another share. Open the link exactly as you received it, or ask the sender for a new one.` | 403 | The share link is not valid for this share. | A recipient opening a share. | Open the link exactly as received. |
| `F00827` | `Share {shareId} was revoked: its link no longer opens it. Ask the sender to share the documents with you again.` | 403 | The share was cancelled by its sender. | A recipient opening a share. | Ask the sender to share the documents again. |
| `F00828` | `Share {shareId} cannot be revoked: it already ended on {endDate}, so its recipients can no longer open it.` | 409 | The share already ended or was already revoked. The message says which, and by whom when a user revoked it. | Revoking a share. | Nothing: its recipients can no longer open it. |
| `F00829` | `Share {shareId} does not exist, or you are not allowed to revoke it: only the user who created it or an administrator can revoke it.` | 403 | The user did not create the share and is neither a share manager nor an administrator, or the share does not exist. The answer is the same in both cases. | Revoking a share. | Use the account that created the share, or ask a share manager or an administrator. |
| `F00830` | `The share history cannot record the action {action}: it only records a recipient viewing or downloading a shared document.` | 400 | The share history only records views and downloads. | Recording a recipient's action. | Record VIEW or DOWNLOAD only. |
| `F00831` | `Document {documentId} is not part of share {shareId}: the share history only records the documents the share gives access to.` | 403 | The document is not part of the share. | Recording a recipient's view or download. | Record only the share's documents. |
| `F00832` | `The access given to a share's recipient only opens the shared documents in the viewer, nothing else in FlowerDocs` | 403 | The access given to a share's recipient in the viewer is used on another endpoint than the rendition provider. The code is in the `X-ERROR-CODE` header of the response. | Calling Core with that access outside the viewer. | Use it for the viewer only. |
| `F00833` | `Only the share application can record what a recipient of share {shareId} viewed or downloaded: it does so with a system administrator account, and you are not a system administrator.` | 403 | Only the share application records what a recipient viewed or downloaded. | Recording a recipient's view or download. | Call it with the share application's system administrator account. |
| `F00834` | `Only a system administrator can open share {shareId} in the viewer for a recipient.` | 403 | Only a system administrator gets the viewer access of a share's recipient. | Opening a share in the viewer for a recipient. | Call it with the share application's system administrator account. |
| `F00835` | `The user name {userId} cannot be used: names starting with fd-share: are kept for the recipients of a share. Choose another name.` | 400 | A user name starts with the prefix kept for the recipients of a share. | Creating a user. | Choose a name that does not start with `fd-share:`. |
| `F00836` | `The documents cannot be shared: sharing is not set up on this platform. Ask an administrator to set it up.` | 500 | No share signing key is set on this platform. | Creating a share. | Ask an administrator to set the share signing key (`share.token.secret`) on Core. |
| `F00837` | `Only a system administrator can perform this operation on share {shareId}.` | 403 | Only a system administrator can allow identification of a recipient to a share, revoke a share automatically, or record or lift a blocked identification. | Identifying a share's recipient; revoking a share automatically; recording or lifting a blocked identification. | Call it with the share application's system administrator account. |
| `F00838` | `Share {shareId} cannot be revoked automatically without a reason.` | 400 | An automatic revocation gives no reason. | Revoking a share automatically. | Send the reason of the revocation. |
| `F00839` | `Share {shareId} does not exist, or you are not allowed to mark its automatic revocation as seen: only the user who created it or a share manager can.` | 403 | The user did not create the share and is not a share manager, or the share does not exist. The answer is the same in both cases. | Marking the automatic revocation of a share as seen. | Use the account that created the share, or ask a share manager. |

### F009xx · Tag categories and tag classes

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F00898` | `A valid identifier must be set on tag category (actual='{id}')` | 500 | The tag category or process has an invalid id. | Creating or updating a tag category or a process (workflow). | Set a valid id. |
| `F00900` | `A tag category with id {tagCategoryId} already exists` | 500 | A tag category with this id already exists. | Creating a tag category. | Pick another id. |
| `F00901` | `A valid identifier must be set on tag class (actual='{id}')` | 500 | The tag class has an invalid id. | Creating or updating a tag class. | Use a valid id. |
| `F00902` | `A valid tag value type must be set on tag class (actual='{valueType}')` | 500 | The tag class has no valid value type. | Creating or updating a tag class. | Set a supported type (string, date, integer…). |
| `F00903` | `A tag class with id {tagClassId} already exists` | 500 | A tag class with this id already exists. | Creating a tag class. | Pick another id. |

### F010xx · Reservations

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01002` | `Components are already reserved: {componentIds}` | 500 | The components are already reserved. | Reserving components; versioning a reserved document. | Wait for the reservation to be released. |
| `F01003` | `The reservations for components {componentIds} could not be released because they are reserved by other user(s).` | 500 | The reservations belong to other users and cannot be released. | Releasing reservations. | Ask the users who hold them, or an administrator. |

### F011xx · Delegations

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01101` | `The current user who wants to create a delegation must be a Delegation Manager or the Delegator himself.` | 403 | Only a delegation manager or the delegator can create this delegation. | Creating a delegation. | Ask a delegation manager. |
| `F01102` | `The current user who wants to update a delegation must be a Delegation Manager or the Delegator himself.` | 403 | Only a delegation manager or the delegator can change or delete this delegation. | Updating or deleting a delegation. | Ask a delegation manager. |
| `F01103` | `The delegation is not valid.` | 500 | The delegation is not valid. | Creating or updating a delegation. | Check the delegation id and content. |
| `F01104` | `The delegation must have coherent dates.` | 500 | The delegation's dates are missing or incoherent, or fixed values were changed. | Creating or updating a delegation. | Set a start date before the end date; do not change fixed fields. |
| `F01105` | `Delegation(s) asked to be updated is not found in the database.` | 500 | The delegation to update does not exist. | Updating a delegation. | Check the delegation id. |

### F013xx · Annotations and data masking

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01301` | `Current user is not allowed to create data masking on document {documentId}` | 500 | The user is not allowed to mask data on this document. | Creating data masking (obfuscation). | Grant [`OBFUSCATE`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F01303` | `Current user is not allowed to read annotations for document {documentId}` | 500 | The user is not allowed to read this document's annotations. | Reading annotations. | Grant [`READ_ANNOTATION`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F01304` | `Current user is not allowed to create annotations for document {documentId}` | 500 | The user is not allowed to create annotations on this document. | Creating annotations. | Grant [`CREATE_ANNOTATION`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F01305` | `Current user is not allowed to update annotations for document {documentId}` | 500 | The user is not allowed to update annotations on this document. | Updating annotations. | Grant [`CREATE_ANNOTATION`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F01306` | `Current user is not allowed to delete annotations for document {documentId}` | 500 | The user is not allowed to delete annotations on this document. | Deleting annotations. | Grant [`CREATE_ANNOTATION`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |

### F014xx · Processes (workflows)

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01401` | `A workflow with id {workflowId} already exists` | 500 | A process with this id already exists. | Creating a process (workflow). | Pick another id. |

### F015xx · Versions

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01500` | `The document {documentId} is not the current version` | 500 | The document is not the current version. | Updating or versioning an older version. | Work on the current version. |
| `F01501` | `The version label must be set` | 500 | The version label is missing. | Promoting a version in the GUI. | Enter a version label. |
| `F01502` | `Version {versionLabel} already exist` | 500 | A version with this label already exists. | Creating a version. | Use another label. |
| `F01504` | `Reverted target version {versionId} does not exist in version series {seriesId}` | 500 | The version to revert to does not exist. | Reverting a document to a version. | Check the version id. |
| `F01505` | `Not allowed to read version {versionId} of class {classId}` | 500 | The user is not allowed to read this version. | Reading a version. | Grant [`READ`](/docs/flowerdocs/config/core/securite/acl) on the version's ACL. |
| `F01507` | `Not allowed to update version {versionId} of class {classId}` | 500 | The user cannot update the document. | Creating a new version of a document; restoring an earlier version. | Grant [`UPDATE`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |
| `F01508` | `Not allowed to delete version {versionId} of class {classId}` | 500 | The user is not allowed to delete this version. | Deleting a version. | Grant [`DELETE`](/docs/flowerdocs/config/core/securite/acl) on the version's ACL. |
| `F01509` | `Not allowed to update file on version {versionId} of class {classId}` | 500 | The user cannot change the document's files. | Restoring an earlier version. | Grant [`UPDATE_CONTENT`](/docs/flowerdocs/config/core/securite/acl) on the document's ACL. |

### F016xx · Status (closed, draft)

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01601` | `Not allowed to update a closed component {componentId} of class {classId}` | 500 | A closed component cannot be changed. | Updating a closed component, adding children to a closed folder, answering or assigning a closed task. | Reopen it first, if the class allows it. |
| `F01602` | `Not allowed to answer a draft task {taskId} of class {classId}` | 500 | A draft task cannot be answered. | Answering a task. | Submit the task first. |

### F017xx · Favorites

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01701` | `Favorites concurrent modification is not supported` | 500 | Two updates of the same favorites happened at once. | Updating favorites. | Reload and try again. |

### F018xx · Text content index

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F01801` | `Cannot index document content with invalid identifiers : document={documentId}, file={fileId}` | 500 | The document or file id is invalid. | Indexing a file's text content. | Check the document and file ids. |
| `F01802` | `Cannot de-index document content with invalid identifiers : document={documentId}, file={fileId}` | 500 | The document or file id is invalid. | Removing a file's text content from the index. | Check the document and file ids. |
| `F01803` | `Cannot get document content with invalid identifiers : document={documentId}, file={fileId}` | 500 | The document or file id is invalid. | Getting a file's indexed text content. | Check the document and file ids. |

### F020xx · Logos

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `F02001` | `No logo of type {logoType} is configured. Please contact your administrator.` | 404 | No logo of this type is configured. | Getting a logo (GUI, share application). | Configure the logo in the administration. |
| `F02002` | `The logo {0} of type {1} cannot be shown: {2,choice,0#it has no file&#124;1#its file format {3} is not a PNG, JPEG or SVG image}. Please contact your administrator.` | 404 | The logo has no file, or its file is not a PNG, JPEG or SVG image. | Getting a logo. | Upload a PNG, JPEG or SVG file for the logo. |

## Technical errors

### T000xx · General technical errors

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00000` | `{message}` | 500 | An unexpected technical error; the message carries the cause. | Operation handlers (script, rules, REST), folder updates, merging a scope, altering a document, LDAP start-up, and any error a called service returns without a code. | Read the message and the server log; contact support with both. |
| `T00001` | `{message}` | 500 | The folders to import do not form a consistent hierarchy. | Importing folders through CLM. The GUI shows its message as it is. | Read the message; fix the import data. |
| `T00007` | `The search index is unavailable. Retry in a few minutes, or ask your administrator.` | 500 | The search engine (OpenSearch) cannot be reached. | Any request that reads or writes the index; reindexing. | Check the search index is up and reachable from Core, then retry. |
| `T00008` | `Authentication impossible: {cause}` | 500 | Authentication failed for a technical reason. | Signing in, and any request whose access to its scope fails for a technical reason. | Check the identity provider (LDAP, SSO) and the server log. |
| `T00012` | `The {objectType} object cannot be serialized to String using JAXB` | 500 | An object could not be written as XML. | Exporting a scope, classes or components through CLM; merging. | Contact support with the server log. |

### T001xx · Component storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00101` | `Components cannot be stored due to a technical error` | 500 | Components could not be saved. | Creating components. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T00102` | `Components {componentIds} cannot be updated due to a technical error` | 500 | Components could not be updated. | Updating components or favorites. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T00103` | `Components cannot be fetched due to a technical error for ids={componentIds}` | 500 | Components could not be read. | Getting components or versions, including a version that does not exist. | If the message ends with "The search index is unavailable", retry later; otherwise read the Core log. |
| `T00104` | `Components cannot be found due to a technical error for {searchRequest}` | 500 | The search could not run. | Searching; exports. | If the message ends with "The search index is unavailable", retry later; otherwise read the Core log. Check the search request. |
| `T00105` | `Components cannot be deleted due to a technical error for ids={componentIds}` | 500 | Components could not be deleted. | Deleting components or versions. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T00107` | `Components {componentIds} could not be updated due to conflict version: {version}` | 500 | The component was changed by someone else in the meantime. | Updating a component. | Reload it and apply the change again. |
| `T00108` | `Components {componentIds} already exist` | 500 | Components with these ids already exist. | Creating components with explicit ids. | Use new ids. |
| `T00109` | `The documents {documentIds} could not be saved: the search index refused one of their values.` | 500 | The search index refused a value of the documents. The message adds the tag and the value when it is a tag value, or tells to check the date, number and boolean fields. | Creating or updating documents, folders, tasks or virtual folders. | Fix the value the message gives; when it names none, check the date, number and boolean fields. |
| `T10102` | `Some component cannot be updated due to a technical error: {details}` | 500 | Some components of a batch could not be updated. | Updating two or more documents, folders or tasks in one call when more than one of them fails; a single failure returns its own error. | Read the errors listed in the message, fix each one and retry. |

### T002xx · Class, scope, fact and saved-search storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00201` | `Component classes cannot be stored: {cause}` | 500 | Classes, facts, scopes or saved searches could not be saved. | Creating classes, history entries, scopes or saved searches, and searching the history. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00202` | `Component classes cannot be updated` | 500 | Classes or saved searches could not be updated. | Updating classes or saved searches. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00203` | `Component classes cannot be fetched from ids={classIds}` | 500 | Classes or saved searches could not be read. | Getting classes or saved searches. | If the message ends with "The search index is unavailable", retry later. |
| `T00205` | `Component classes cannot be removed for ids={classIds}` | 500 | Classes or saved searches could not be deleted. | Deleting classes or saved searches. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T00206` | `Component classes cannot be found for category={category}` | 500 | The classes of a category could not be listed. | Listing all classes. | If the message ends with "The search index is unavailable", retry later. |

### T003xx · Process storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00301` | `Workflows {workflowIds} cannot be stored` | 500 | Processes could not be saved. | Creating processes (workflows). | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00302` | `Workflows {workflowIds} cannot be fetched` | 500 | Processes could not be read. | Getting processes. | If the message ends with "The search index is unavailable", retry later. |
| `T00303` | `All workflows cannot be fetched` | 500 | The processes could not be listed. | Listing processes. | If the message ends with "The search index is unavailable", retry later. |
| `T00304` | `Workflows {workflowIds} cannot be updated` | 500 | Processes could not be updated. | Updating processes. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00305` | `Workflows {workflowIds} cannot be deleted` | 500 | Processes could not be deleted. | Deleting processes. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |

### T005xx · Login history storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00501` | `The login history cannot be saved` | 500 | The sign-in history could not be saved. | Signing in (the login history entry). | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T00503` | `All baskets cannot be fetched` | 500 | The sign-in history could not be read or purged. | Reading or purging login history. | If the message ends with "The search index is unavailable", retry later; otherwise read the Core log. |

### T006xx · Scope storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00602` | `Scopes cannot be fetched for {scopeIds}` | 500 | The scope could not be read, or it does not exist. | Getting scopes; signing in to a scope or checking access to it. | If the message ends with "The search index is unavailable", retry later. Check that the scope exists. |
| `T00604` | `Scopes {scopeIds} cannot be updated` | 500 | The scope could not be updated. | Updating a scope. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00605` | `Scopes {scopeIds} cannot be deleted` | 500 | The scope could not be deleted. | Deleting a scope. | If the message ends with "The search index is unavailable", retry once it answers. |

### T007xx · File storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00701` | `The file could not be stored: {cause}` | 500 | The file could not be stored. | Uploading or adding a file (file system or S3), exporting a folder as a ZIP, exporting search results as CSV. | Check the storage (disk space, rights, S3 bucket). |
| `T00702` | `Document files cannot be retrieved for {documentId} and scope {scopeId}` | 500 | The file could not be read. | Downloading or viewing a file, or running an operation handler whose registration has no readable script, rules or configuration file. | Check the storage and that the file is still there; for an operation handler, attach its file to the registration. |
| `T00703` | `Document files cannot be deleted for {documentId}` | 500 | The file could not be deleted. | Deleting a file or a document. | Check the storage rights. |
| `T00704` | `Document file {fileId} cannot be read` | 500 | The file could not be read. | Reading a file's size or content (S3, text extraction). | Check the storage. |
| `T00705` | `Temporary file cannot be created in the folder {folderPath}` | 500 | A temporary file could not be created. | Uploading a file. | Check the temporary folder exists and is writable. |
| `T00707` | `No temporary file could be found for id {uploadId}` | 500 | A temporary or export file is no longer on disk. | Using an upload id to create a document, or downloading or deleting a search export. | Upload the file again; it may have expired. |
| `T00708` | `Integrity of file {fileId} has been violated` | 500 | The stored file is corrupted: its checksum no longer matches. | Reading or copying a file. | Restore the file from backup; contact support. |
| `T00709` | `File {fileId} cannot be indexed` | 500 | The file could not be renamed or indexed. | Renaming a file. | Check the storage and the server log. |

### T0080x · Tag class storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00801` | `Tag classes cannot be stored` | 500 | Tag classes could not be saved. | Creating tag classes. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00803` | `Tag classes cannot be got for {tagClassIds}` | 500 | Tag classes could not be read. | Getting tag classes. | If the message ends with "The search index is unavailable", retry later. |
| `T00804` | `All tag classes cannot be fetched from data store` | 500 | The tag classes could not be listed. | Listing tag classes. | If the message ends with "The search index is unavailable", retry later. |
| `T00805` | `Tag classes {tagClassIds} cannot be updated` | 500 | Tag classes could not be updated. | Updating tag classes. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00806` | `Tag classes {tagClassIds} cannot be deleted` | 500 | Tag classes could not be deleted. | Deleting tag classes. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |

### T0085x · Tag category storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T00851` | `Tag categories cannot be stored` | 500 | Tag categories could not be saved. | Creating tag categories. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00853` | `Tag categories cannot be got for {tagCategoryIds}` | 500 | Tag categories could not be read. | Getting tag categories. | If the message ends with "The search index is unavailable", retry later. |
| `T00854` | `All tag categories cannot be fetched from data store` | 500 | The tag categories could not be listed. | Listing tag categories. | If the message ends with "The search index is unavailable", retry later. |
| `T00855` | `Tag categories {tagCategoryIds} cannot be updated` | 500 | Tag categories could not be updated. | Updating tag categories. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T00856` | `Tag categories {tagCategoryIds} cannot be deleted` | 500 | Tag categories could not be deleted. | Deleting tag categories. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |

### T010xx · ACL storage, users, groups and tokens

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01001` | `ACL cannot be stored` | 500 | ACLs could not be saved. | Creating ACLs. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T01002` | `ACL cannot be got for {aclId}` | 500 | An ACL could not be read, or does not exist. | Getting ACLs, including an ACL id that no longer exists. | If the message ends with "The search index is unavailable", retry later. |
| `T01003` | `ACL {aclId} cannot be updated` | 500 | The ACL could not be updated. | Updating an ACL. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T01005` | `ACL {aclId} could not be removed` | 500 | The ACL could not be deleted. | Deleting an ACL. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T01006` | `Could not get all ACLs` | 500 | The ACLs could not be listed. | Listing ACLs, or loading the ACLs of a scope into the cache (on any request that checks rights). | If the message ends with "The search index is unavailable", retry later. |
| `T01007` | `The user {userId} could not be got` | 500 | The user was not found in the directory, its DN is malformed or outside the base DN, or the LDAP bind failed. | Signing in; reading a user or group (LDAP). | Check the user exists once under the base DN and the LDAP bind account is valid. |
| `T01008` | `The user {userId} could not be created` | 500 | The user could not be created. | Creating a user in the GUI. | Check the directory and the server log. |
| `T01009` | `The user {userId} could not be modified` | 500 | The user could not be changed. | Updating a user, changing a password, or any other directory change of a user that the directory refuses (LDAP). | Check the directory and the server log. |
| `T01010` | `Could not find users for {searchCriteria}` | 500 | Users could not be searched. | Searching users. | Check the directory. |
| `T01012` | `Could not found LDAP Distinguished Name for user {userId}` | 500 | The user's entry was not found, or was found more than once, in the directory. | Changing a user's password (LDAP). | Check the user exists under the configured base DN. |
| `T01013` | `Could not map attribute {attributeName} on identity` | 500 | A directory entry has no value for the identifier attribute. | Reading a user or group (LDAP). | Check the attribute mapping configuration. |
| `T01014` | `The user token is invalid: '{token}'` | 500 | The token signature does not match the token key of this platform. | Any request with a token; opening a share link. | Sign in again; check every server shares the same token key. |
| `T01015` | `The user token has expired: '{token}'` | 500 | The token has expired. | Any request with a token; opening a share link. | Sign in again, or ask for a new link. |
| `T01016` | `The password does not meet the length, complexity, or history requirements of the domain` | 500 | The password does not meet the directory's password rules. | Changing a password (LDAP). | Choose a longer or more complex password. |
| `T01017` | `LDAP action could not be performed within non-secure connection` | 500 | The directory refuses this change over an unencrypted connection. | Changing a password (LDAP). | Configure LDAPS. |
| `T01018` | `The user {userId} could not be created because it already exists in the directory` | 500 | The user already exists in the directory. | Creating a user (LDAP). | Use another login. |
| `T01019` | `The group {groupId} could not be created because it already exists in the directory` | 500 | The group already exists in the directory. | Creating a group (LDAP). | Use another name. |
| `T01020` | `The group {groupId} could not be got` | 500 | The group was not found in the directory, or matches more than one entry. | Reading groups (LDAP). | Check the group exists once under the group base DN. |
| `T01021` | `The group {groupId} could not be created` | 500 | The group could not be created. | Creating a group. | Check the directory and the server log. |
| `T01022` | `The group {groupId} could not be modified` | 500 | The group could not be changed. | Updating or creating a group when the directory refuses it (LDAP). | Check the directory and the server log. |
| `T01023` | `Could not find groups for {searchCriteria}` | 500 | Groups could not be searched. | Searching groups. | Check the directory. |
| `T01024` | `The user {userId} could not be deleted` | 500 | The user could not be deleted. | Deleting a user. | Check the directory and the server log. |
| `T01025` | `The group {groupId} could not be deleted` | 500 | The group could not be deleted. | Deleting a group. | Check the directory and the server log. |
| `T01026` | `FlowerDocs refused this request because its token only identifies the user to a plugin and cannot be used to call FlowerDocs. If this plugin needs to call FlowerDocs, an administrator can set its plugin route to the full token mode.` | 403 | A light token, which only identifies the user to a plugin, is used to call FlowerDocs. | Any request authenticated with a light token. | Ask an administrator to set the plugin route to the full token mode. |
| `T01027` | `FlowerDocs cannot tell who this token belongs to: it was not issued by this FlowerDocs, it was modified, or it is not a FlowerDocs token. The application that sent it must send the token it received unchanged.` | 401 | FlowerDocs did not issue the token, it was modified, or it is not a token. | Identifying the user of a token. | Send the token exactly as received. |
| `T01028` | `FlowerDocs cannot tell who this token belongs to because it expired at {expirationDate}. The user must sign in again.` | 401 | The token has expired. | Identifying the user of a token. | Sign in again. |

### T011xx · Dates and other

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01101` | `The date {dateValue} cannot be parsed. The valid format is {expectedFormat}` | 500 | A date could not be read; the message gives the expected format. | Any XML or JSON request carrying a date. | Send the date in the format the message gives (set with the `flower.docs.date.pattern` system property). |
| `T01102` | `Uncategorized error: {cause}` | 500 | An unexpected error while changing a password. | Changing a password in the GUI. | Read the server log. |

### T013xx · Delegation storage

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01301` | `Delegation cannot be stored: {cause}` | 500 | The delegation could not be saved. | Creating a delegation. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T01302` | `Delegation cannot be updated` | 500 | The delegation could not be updated. | Updating a delegation. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T01303` | `The delegations {delegationIds} could not be retrieved. Please contact your administrator.` | 500 | Delegations could not be read. | Getting delegations by id, and any operation that reads them first: updating a delegation, assigning or answering a task as a delegate, signing in as a delegate. | If the message ends with "The search index is unavailable", retry later; otherwise read the Core log. |
| `T01304` | `Delegation cannot be removed for ids={delegationIds}` | 500 | The delegation could not be deleted. | Deleting a delegation. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T01305` | `The delegation search could not be executed. Please contact your administrator.` | 500 | Delegations could not be searched. | Searching delegations, and finding the delegations of a user. | If the message ends with "The search index is unavailable", retry later; otherwise read the Core log. |

### T015xx · Archives and exports

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01501` | `Content cannot be fetched for search : {searchRequest}` | 500 | The content of a search could not be gathered. | Downloading the documents of a search as an archive. | Check the search and the server log. |
| `T01502` | `Content cannot be fetched for {objectType} with id {id}` | 500 | The folder or virtual folder to download does not exist, or the component is not a folder or virtual folder. | Downloading a folder or virtual folder as an archive. | Check the id and that it is a folder or virtual folder you can read. |
| `T01503` | `Folder does not exist or is empty, its content cannot be exported.` | 500 | The folder does not exist or is empty: nothing to export. | Downloading folders, documents or search results as an archive when none of them has a file. | Check the folder has documents. |

### T016xx · Jobs

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01601` | `Job identifier '{jobId}' is invalid` | 500 | The finished job has no valid result file. | Getting the file a job produced (CSV export…). | Start the export again; contact support if it repeats. |
| `T01603` | `No job can be found for jobId {jobId}` | 500 | The job has no result to return: unknown id, not finished yet, or already downloaded. | Getting a job's result. | Check the job status first and download once it is COMPLETED; an archive result can be downloaded only once. |

### T018xx · Text content index

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01801` | `Could not index document content for file {fileId} of document {documentId}` | 500 | A file's text could not be indexed. | Calling the full-text index endpoint of a document file; when Core indexes a file by itself the error is only logged. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T01802` | `Could not de-index document content for file {fileId} of document {documentId}` | 500 | A file's text could not be removed from the index. | Calling the full-text delete endpoint, and also deleting a file or a document that has indexed text. | If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T01803` | `Could not get document content for file {fileId} of document {documentId}` | 500 | A file's indexed text could not be read. | Getting a file's text content. | If the message ends with "The search index is unavailable", retry later. |

### T019xx · Text extraction

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T01901` | `Could not extract document content for file {fileId} of document {documentId}. Mime type {mimeType} is not supported` | 500 | The file type is not supported for text extraction. | Core indexing a file's text automatically (logged only, never returned to the caller). | Nothing for that file; to index this type, add its MIME type to the `text.extractor.mime.types.text` property of Core. |
| `T01902` | `Could not extract document content for file {fileId} of document {documentId}. Cannot fetch page informations for Layout '{layout}'` | 500 | The rendition server does not support the file format, or returned a layout the extraction cannot read. | Indexing a file's text content. | Check the file is a format ARender can open; the file's text stays unsearchable otherwise. |
| `T01903` | `Could not extract document content for file {fileId} of document {documentId}` | 500 | The text of the file could not be extracted. | Core indexing a file's text (logged only), and the Java REST client when reading a document's files fails for any other reason. | Check the rendition server (ARender) and the Core log; from the Java client, read the cause. |

### T020xx · Annotations

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T02001` | `Could not create data masking for document={documentId}` | 500 | Data masking could not be created. | Creating data masking on a document. | Check the rendition server and the server log. |
| `T02003` | `Could not convert document content as annotation for document={documentId}` | 500 | A stored annotation file is empty or cannot be read as XFDF. | Reading annotations. | Check the annotation file (XFDF). |
| `T02004` | `Could not transform annotation to document={documentId}, annotation={annotationId}` | 500 | An annotation could not be converted for storage. | Saving annotations. | Contact support with the server log. |
| `T02005` | `Could not serialize XFDF to document={documentId} for annotation={annotationId}` | 500 | An annotation could not be written as XFDF. | Saving annotations. | Contact support with the server log. |

### T021xx · History entries (facts)

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T02101` | `Could not process object type={objectType} to create or to get a fact` | 500 | The history entry's object type is not supported. | Creating or reading history entries (facts) through the client library. | Use a supported object type. |
| `T02102` | `Fact cannot be null` | 500 | The history entry is missing. | Creating a fact. | Send the fact. |
| `T02103` | `The object type must be set on fact` | 500 | The history entry has no object type. | Creating a fact. | Set the object type. |
| `T02104` | `The object id must be set on fact` | 500 | The history entry has no object id. | Creating a fact. | Set the object id. |

### T022xx · Caches

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T02201` | `Cache={cacheName} for FlowerDocs GUI does not exist` | 500 | The GUI cache does not exist. | Clearing a GUI cache by name. | Use one of the existing cache names. |

### T0230x · OpenSearch reindex

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T02301` | `OpenSearch reindex completed with validation issues: {report}` | 500 | Reindexing finished but the check found differences between source and target. | OpenSearch reindex through CLM. | Read the validation report in the CLM output, fix the differences and run the reindex again. |
| `T02302` | `OpenSearch reindex failed due to a communication error: {cause}` | 500 | Reindexing failed: a cluster could not be reached. | OpenSearch reindex through CLM. | Check both clusters are reachable. |
| `T02303` | `OpenSearch reindex was interrupted` | 500 | Reindexing was interrupted. | OpenSearch reindex through CLM. | Run it again. |

### T0231x · Shares

| Code | Message (EN) | HTTP | Meaning | When it is returned | What you can do |
|---|---|---|---|---|---|
| `T02307` | `Could not stored share {shareId}` | 500 | The share could not be saved. | Creating a share in the GUI, where any refusal or failure of the creation is shown as this error without share id or cause; Core itself raises it only when the share cannot be written. | Read the reason at the end of the message, then the Core log; retry once the search index answers. |
| `T02308` | `Could not update share {shareId}` | 500 | The share could not be updated. | Cancelling a share, or marking its cancellation as seen. | Reload the share and cancel again if it is still running. If the message ends with "The search index is unavailable", retry once it answers; otherwise read the Core log. |
| `T02310` | `Could not found share {shareId}` | 500 | The share could not be read. | Getting, cancelling or opening a share; the Share UI shows it as a deleted share. | If the message ends with "The search index is unavailable", retry later. |
| `T02313` | `A share token is required to open a share` | 500 | A share link was opened without its token. | Opening a share link in the Share UI (sign-in), when the link names no share or carries no token. | Open the link exactly as received. |
| `T02316` | `The shares cannot be searched because of a technical error. Try again, and contact your administrator if it happens again.` | 500 | The shares could not be searched. | Searching shares. | If the message ends with "The search index is unavailable", retry once it answers. |
| `T02320` | `The shares whose end date has passed could not be marked as expired because of a technical error. They will be tried again at the next run.` | 500 | Ended shares could not be marked as expired. | The background job that expires shares. | Nothing: it retries at the next run. If it repeats, read the "share update step failed" warning in the Core log. |
| `T02321` | `The share index of scope {scopeId} could not be set up: {cause}. Nothing was removed; fix the cause and run the operation again.` | 500 | The share index of a scope could not be set up. | Setting up a scope's share index through CLM. | Fix the cause the message gives and run it again. |
| `T02322` | `The documents of the active shares could not be listed to find the deleted ones because of a technical error. They will be checked again at the next run.` | 500 | The documents of the active shares could not be listed to find the deleted ones. | The background job that updates the shares of deleted documents. | Nothing: it retries at the next run. If it repeats, read the "share update step failed" warning in the Core log. |
| `T02323` | `The shares of the deleted documents could not be updated because of a technical error. They will be updated at the next run.` | 500 | The shares that reference deleted documents could not be searched. | The background job that updates the shares of deleted documents. | Nothing: it retries at the next run. If it repeats, read the "share update step failed" warning in the Core log. |
