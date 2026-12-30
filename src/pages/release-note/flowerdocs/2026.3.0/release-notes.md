---
title: FlowerDocs 2026.3.0 Release notes
toc_max_heading_level: 4
description: FlowerDocs 2026.3.0 Release notes
---

This version requires the following software prerequisites:

- **ARender**: 2026.5.0  
- **Redis**: 8.8  
- **OpenSearch**: 3.6.0

<br />

**Legend**

- 💻 Native feature (enabled by default)  
- ⚙️ Feature requiring configuration  
- 👨‍💻 Feature requiring development  
- 👑 Premium feature

<br />

## Overview

Sharing one or more documents with a customer, a policyholder or a partner without leaving FlowerDocs: this is what version 2026.3.0 brings with external sharing. Users stay in control of what they share, with whom and until when, while every action remains traceable. On the administration side, role teams can now be told apart from business teams at a glance, and the technical configuration in the recovery bin is better protected. Finally, integrators and operators will find in this version ways to simplify exchanges with third-party applications and to better protect their configuration.

## Upgrade Notes

The major technical changes in this version are detailed in the upgrade notes available [here](../upgrade-notes). External sharing is enabled by granting the "Share" permission in ACLs. Before granting it, the recipient interface must be deployed and existing scopes must be prepared.

Configuration secrets can also be encrypted with AES-256, with no mandatory action.

## For users

#### ⚙️ External document sharing

Until now, sending a document to a policyholder, a customer or a partner meant downloading it and then sending it by email or sharing it through another application, with no way of knowing who had viewed it afterwards. FlowerDocs now lets users share one or more documents with external recipients, who view them in a dedicated interface, without a FlowerDocs account.

Sharing can be started from search results or while viewing a document. In a single action, the user shares one or more documents with one or more recipients, whose email addresses they enter. For each document, they choose whether recipients can only view it or also download it, then set the sharing period, from a few days up to 90 days. They then get a unique link, which they copy or send directly by email with their message.

<img src="/img/flowerdocs/release-notes/ExternalSharing_EN.gif" alt="Creating an external share" width="1000" />

In FlowerDocs, the "My shares" menu lists the user's shares with their status and recipients, and lets them filter and search them. The details of a share show its documents, its recipients and the history of actions performed on the share: views and downloads. A share can be duplicated, for example to send it to a new recipient, or revoked to cut off access immediately. Managers and administrators have an "All shares" view covering every share within their scope.

A shared document is flagged when it is viewed: the user sees the document's active shares, with their recipients and history, and is warned before modifying it. Sharing events (creation, view, download, revocation) are recorded in the document history. If a shared document is deleted, it is no longer available to recipients.

<img src="/img/flowerdocs/release-notes/AllShares_EN.png" alt="The All shares view" width="1000" />

The recipient opens the link, enters their email address, which the sender has authorized, and views the documents in the viewer. They can only download the documents for which this right has been granted. The interface complies with WCAG accessibility level AA. When a share has expired or has been revoked, the recipient is informed and knows whom to contact.

<img src="/img/flowerdocs/release-notes/RecipientInterface_EN.png" alt="The recipient interface" width="1000" />

Several measures protect shared documents. The link only gives access to the share it was created for, and its creator can copy it again from the share at any time. After several identification attempts with an unauthorized address, access is temporarily blocked. If attempts are repeated, the share is automatically revoked, and its creator and the administrators are notified.

External sharing will continue to evolve in upcoming versions. For more information, see the [external sharing documentation](/docs/flowerdocs/concepts/sharing).

#### 💻 Administrative roles: team and recovery bin management

The administrative roles introduced in 2026.2.0 have become clearer and better framed.

In the Teams screen, an icon now distinguishes role teams, which give access to FlowerDocs administration, from business teams, which reflect the company's organization. This distinction carries over to rights: the `SECURITY_ADMIN` role can now create and edit business teams, from the Teams menu as well as from a user's profile, but not role teams. Administrators can thus see at a glance which teams they can change.

<img src="/img/flowerdocs/release-notes/TeamsIcons_EN.png" alt="Role teams and business teams in the Teams screen" width="1000" />

The `RECOVERYBIN_MANAGER` role can no longer restore or permanently delete technical configuration documents in the recovery bin. Only administrators can do so, which prevents restoring an obsolete configuration or deleting a configuration that might need to be recovered.

#### 💻 "Is empty" and "is not empty" operators on User tags

The "is empty" and "is not empty" operators, introduced in 2026.2.0, are now available on User tags. They make it possible, for example, to find tasks that are not yet assigned to anyone in order to distribute them.

#### 💻 ARender viewer update

The ARender viewer embedded in FlowerDocs has been updated from version 2026.3.1 to version 2026.5.0. ARender versions 2026.4.0 and 2026.5.0 bring the following improvements in particular:

- Advanced search now covers all open documents by default.
- Animated GIFs loop again.
- A password-protected or corrupted document is reported as such, instead of showing a generic error message. This also applies to email attachments and files within an archive.
- Searching very large PDFs (tens of thousands of pages) is faster, shows its progress and returns all results.
- Audio files are converted two to three times faster.

For more information, see the ARender [2026.4.0](/release-note/arender/v2026.4.0/release-notes) and [2026.5.0](/release-note/arender/v2026.5.0/release-notes) release notes.

## For integrators

#### ⚙️ External sharing: setup

External sharing relies on a new service, the recipient interface. It must be deployed before granting the "Share" permission: without it, users cannot share documents, and an error message tells them that sharing is not set up. Access to documents within FlowerDocs is not affected. On an existing scope, a CLM command prepares the share storage, and the `SHARE_MANAGER` team, which gives access to the "All shares" view, must be added to the scope. These steps are described in the upgrade notes [here](../upgrade-notes#external-document-sharing).

No user can share by default: the "Share" permission is present in every ACL, but an administrator must tick it to grant this right. Sharing can thus be restricted to the document classes where it makes sense through the "Share" ACL permission, for example to prevent it on classes containing sensitive data, or to grant this right to a given group of users.

The sharing link automatically uses the domain the user is working on, which suits installations where each scope has its own domain. A different address can be defined for a scope whose recipient interface is served elsewhere. Finally, a new API service makes it possible to search shares by status, document, recipient or owner.

For more information, see the [external sharing documentation](/docs/flowerdocs/concepts/sharing), the [setting of the mail client](/docs/flowerdocs/concepts/sharing#send-a-share) used by the *Send by email* button and the [share API](/docs/flowerdocs/apis/core/examples/share).

#### ⚙️ Recipient interface logo: a dedicated configuration screen

The logo displayed in the external sharing recipient interface is configured from a dedicated administration screen (Display > Logo), which accepts PNG, JPEG and SVG images. It appears on every page of the recipient interface: identification, document viewing and the expired or revoked share page. The FlowerDocs interface logo is not affected: it keeps its current configuration, and will be managed from this screen in a later version.

For more information, see the [logo documentation](/docs/flowerdocs/config/gui/logo).

#### 👨‍💻 Lightweight token for plugin routes

When a user belongs to many groups, the token passed to plugins, which contains the full list of their groups, can exceed the header size accepted by the third-party application, which then rejects the call. To work around this issue, integrators previously had to develop and maintain an intermediate plugin to rewrite the token. This is no longer necessary: each plugin route can now choose between the full token, which is the current behavior, and a lightweight token that identifies the user without their FlowerDocs groups. Actions thus remain traceable all the way into the third-party application.

For more information, see the [plugin routes documentation](/docs/flowerdocs/config/gui/plugins#security) and the [token identity service](/docs/flowerdocs/apis/core/examples/tokenIdentity).

#### 💻 Search popups for attaching a document

The search popups opened from an attachment (`SearchAttachmentPlugin` plugin) or to add a document to a folder now display their results as a list only, without the quick actions (open, download, compare, start a task…) or the CSV export, which made no sense in this search context. Users thus stay focused on choosing the document, without leaving what they are doing. Custom developments made to hide these actions are no longer needed and can be removed. In search popups built with the JavaScript API, these actions remain displayed by default: two new methods, `setResultActionsEnabled` and `setTableDisplayOnly`, let integrators hide them and show the list only.

For more information, see the [search popup documentation](/docs/flowerdocs/apis/jsapi/popups/recherche#search-configuration).

## For operators

#### ⚙️ External sharing: new service to deploy

External sharing adds a new service to the platform, the recipient interface, delivered as a Docker image along with its viewer server. Before sharing is enabled, this service must be deployed and made reachable by external recipients. Setting it up also requires two settings: an encryption key specific to each installation, mandatory in every environment to secure sharing links, and the configuration of the ARender rendition server. All these steps are described in the upgrade notes [here](../upgrade-notes#external-document-sharing).

#### 💻 External sharing usage data

The anonymous usage data collection, in place since version 2026.0.0, now covers external sharing actions, in order to measure adoption of the feature. It remains limited to anonymous data and can still be disabled. The list of collected data is detailed in the [Product Analytics documentation](/docs/flowerdocs/config/exploit/product-analytics#flowerdocs).

#### 💻 Security

Secrets provided encrypted in the configuration (system administrator password, token and sharing keys, CLM variables…) can now be encrypted with AES-256. Values that are already encrypted remain valid: no action is required during the upgrade, and each secret can be migrated at your own pace. This version also includes fixes for vulnerabilities identified in third-party dependencies (CVEs).

#### 💻 ARender update: security

ARender versions 2026.4.0 and 2026.5.0 bring their own security fixes as well as third-party dependency updates.

For more information, see the ARender [2026.4.0](/release-note/arender/v2026.4.0/release-notes) and [2026.5.0](/release-note/arender/v2026.5.0/release-notes) release notes.

## Bug fixes

| Bug | Ticket |
| ----- | ----- |
| **Users** |  |
| Password — Changing the password from the login page works again, instead of failing with error F00323 although all fields are filled in (regression in 2026.0.0). | FD-18861 |
| Documents — Files whose stored format is not recognized can be viewed and downloaded again. This affects in particular some of the documents migrated from version 2.8 (.msg emails, Office files…). With file system storage, FlowerDocs no longer stores an invalid format for new files. | FD-18829 / TMAPR-7186 |
| Tasks — When an answer is applied to several tasks, the updates it triggers are no longer duplicated in each task's history. | FD-18363 / TMAFLW-1367 / TMAFLW-1316 |
| Off-menu — In full screen, buttons keep their order and the "-" button correctly collapses the panel. Action buttons remain visible when the document title is long. | FD-18607 / FD-18608 / FD-16568 / TMAFLW-1398 |
| Suggestions — Long suggestion labels can be read in full in a tooltip, making it possible to tell similar values apart. | FD-17952 / TMAFLW-1170 |
| Delegations — Sorting works on every column of the delegation administration screen. | FD-17950 / TMAFLW-1163 / TMAFLW-1392 |
| **Integrators** |  |
| Plugins — Plugins served through the GUI proxy receive again the path under which the browser calls them (issue present in 2026.2.0). | FD-18805 |
| LDAP directory — Group and user exclusion expressions no longer overwrite the other LDAP configuration settings. | FD-18851 / TMAPR-7194 |
| Administrative roles — Users with the `SYSTEM_ADMIN` role can delete an email body or signature template (known issue in 2026.2.0). | FD-18720 |
| Administration — The members of a team that references more than 200 users or groups can be edited directly from the team. | FD-17194 / TMAFLW-658 |
| Administration — A user whose identifier starts or ends with a space can no longer be created. | FD-17535 / TMAFLW-958 / TMAFLW-1399 |
| JavaScript API — A [`registerComponentIconResolver`](/docs/flowerdocs/apis/jsapi/autre/icons#icon-resolver) icon resolver that returns nothing keeps the default icon, without errors or repeated network calls. | FD-18195 / TMAFLW-1221 |
| API — When creating a document, an empty date value is ignored instead of causing a misleading error. | FD-18578 / TMAFLW-1354 |
| **Operators** |  |
| High availability — With shared file system storage, a CSV export can be downloaded whichever Core node receives the request. | FD-18842 |

## Known issues

- External sharing — When a recipient views an Excel document (.xlsx) shared with the download right, a download is recorded in the document history.
- Administrative roles — When opening the administration, users whose role does not give access to the Scope tab wrongly receive a notification about missing permissions, although the screen opens normally.

---

## FlowerDocs eProcess

### For users

No specific changes have been made to eProcess. This version benefits from all the changes and fixes made to FlowerDocs for users.

### For integrators

#### 💻 Calling external services from routes

Solution routes now accept HTTP headers of up to 64 KB. A user who belongs to many groups can thus call an external service from a route without the request being rejected. No action is required.

### For operators

No specific changes have been made to eProcess. This version benefits from all the changes and fixes made to FlowerDocs for operators.

### Bug fixes

*No eProcess-specific fixes in this version.*

### Known issues

*No known issues specific to eProcess for this version.*

---

## FlowerDocs GEC

### For users

No specific changes have been made to GEC. This version benefits from all the changes and fixes made to FlowerDocs for users.

### For integrators

#### 💻 Calling external services from routes

Solution routes now accept HTTP headers of up to 64 KB. A user who belongs to many groups can thus call an external service from a route without the request being rejected. No action is required.

### For operators

No specific changes have been made to GEC. This version benefits from all the changes and fixes made to FlowerDocs for operators.

### Bug fixes

*No GEC-specific fixes in this version.*

### Known issues

*No known issues specific to GEC for this version.*
