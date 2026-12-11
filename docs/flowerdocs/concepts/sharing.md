---
title: External document sharing
sidebar_position: 13
description: Share documents with people outside FlowerDocs through a link that expires.
date: "2026-12-11"
---

:::info
An external share gives people outside **FlowerDocs** access to a set of documents for a limited time. Recipients open the share link in the **Share UI**, a web application separate from **FlowerDocs GUI**, and identify with their email address.
:::

Installing the **Share UI** is described in [Share UI installation](/docs/flowerdocs/install/share-ui).

## Create a share

The **Share** action is offered on documents:

- in the search results, on one or several selected documents
- in the header of an opened document

It requires the `SHARE` permission on the [ACL](/docs/flowerdocs/config/core/securite/acl) of each document. In the search results, it is not offered when one of the selected documents is reserved by another user.

The **Share documents** popup asks for:

| Field                                | Description                                                                                                                                          |
| ------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Share name**                       | Required. Recipients see it on the access page.                                                                                                      |
| Documents                            | The selected documents, each with its rights: **Read only** (default) or **Read + Download**. A document can be removed from the list.              |
| **Duration**                         | **7d**, **30d** or **90d**, or **Custom** to pick the end date in a calendar.                                                                       |
| **Authorised recipients**            | Required. The email addresses that may open the link.                                                                                                |
| **Message for recipient (optional)** | Up to 800 characters. Recipients see it on the access page.                                                                                         |

A share lasts at most 90 days and ends at the end of its last day. The duration selected when the popup opens is the default one set by the administrator, see [External sharing settings](/docs/flowerdocs/config/core/external-sharing).

**Create share** creates the share and opens the confirmation popup.

## Confirmation popup

The **Share created successfully** popup shows the title of the share, its number of documents, its end date, its status and the **Share link**:

- **Copy link** copies the link.
- **Send by email** opens a message to the recipients in the default mail client, see [Send the link by email](#send-the-link-by-email).

While the share is in progress, its link can be copied again from **My shares**, from the share detail and from the active shares of a document.

### Send the link by email

**Send by email** opens a new message in the default mail client of the workstation:

- the recipients in Bcc, so that they do not see each other
- the subject *Documents shared with you:* followed by the share name
- the message for the recipient, then the link, in the body

When the whole text is too long for an email link, the message is shortened; the link is always kept whole. The message is sent from the mail client, not by **FlowerDocs**.

When the workstation has no default mail client, the button does nothing and no error is shown. To check, type `mailto:test@example.com` in the address bar of the browser: if no new message opens, the workstation has no default mail client. On a workstation managed by an IT department, the default mail client may be set by policy: contact the IT department.

Only one default mail client is used at a time. To set it:

| Mail client                                 | Setting                                                                                                                                                                                                                                                                                 |
| ------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Desktop mail client, whatever the browser   | Windows: **Settings > Apps > Default apps**, search `MAILTO` and choose the mail client.                                                                                                                                                                                                |
| Webmail in Chrome or Edge                   | Open the webmail and accept the browser prompt to open email links. Then set the webmail as the default email handler in `chrome://settings/handlers` (`edge://settings/content/handlers` in Edge), and set the browser as the `MAILTO` default application of the operating system. |
| Webmail in Firefox                          | **Settings > General > Applications**, `mailto`, choose the webmail.                                                                                                                                                                                                                   |

## My shares

**My shares**, in the menu, lists the shares the user created. It is shown to the users allowed to share who have created at least one share, with the number of their active shares.

| Element  | Description                                                                                          |
| -------- | ---------------------------------------------------------------------------------------------------- |
| Tabs     | **Active**, **Expired**, **Revoked** and **All** (default)                                           |
| Searches | **Search by share title** and **Search by recipient email address**                                 |
| Columns  | **Share title**, **Recipients**, **Documents**, **Created**, **Expires**, **Status**, **Actions**    |
| Actions  | **Copy link** and **Revoke** while the share is in progress, **See detail** whatever its status     |

A share has one of three statuses: **In progress**, **Expired** or **Revoked**. A share whose end date has passed is shown as **Expired**.

## All shares

**Administration > Security > All shares** lists the shares of every user, with a **Created by** column. It is shown to the members of the **Share managers** team (`SHARE_MANAGER` profile) and to the administrators (`ADMIN`, `SYSTEM_ADMIN`), see [Administration roles](/docs/flowerdocs/concepts/securite/administration-roles).

They can copy the link of, revoke and duplicate any share, as its creator does.

## Share detail

**See detail** opens the detail of a share:

- its status, creator, creation date and end date, and who revoked it and when
- its link: with a copy button while the share is in progress, struck through with **Link expired** or **Link revoked** afterwards
- the message, the recipients, and the documents with their rights; a deleted document is shown as **Deleted document**, a document the user cannot read as **Document unavailable**
- its history: the creation, one line per opening of the share by a recipient, one line per downloaded document, the expiry, the revocation, and the temporary blocks of the identification

The creator, the share managers and the administrators see every share. A user who can read one of the documents of a share sees it from that document, without its link and without the documents they cannot read.

### Revoke a share

**Revoke** ends a share in progress at once. It is offered to the creator of the share, the share managers and the administrators, and asks for a confirmation: a revocation cannot be undone. The link no longer opens the share, and the recipient is told that the share has been cancelled.

### Duplicate a share

**Duplicate** opens the share popup filled from the share, whatever its status: name, message, recipients, documents with their rights, and the same duration counted from today. Documents the user can no longer read, and deleted documents, are left out, and the popup says how many. **Create share** creates a new share with its own link; the original share is not changed.

Duplicate a share to send a new link once it has expired or been revoked. **Duplicate** is offered to the creator of the share, the share managers, the administrators, and any user who has the `SHARE` permission on its documents.

## Shared documents

An opened document that is in a share in progress carries a banner: *The content of this document is currently shared with external recipients. Any content modification will be visible. Tag modifications are not impacted.* Any user who can read the document sees it.

**View active shares** opens **Active shares**: the shares in progress of every creator that hold the document, with their creation date, end date and creator, a **See detail** action, and a **Copy link** action for the creator, the share managers and the administrators.

The history of a shared document records when it is shared, when a recipient opens or downloads it, and when a share holding it expires or is revoked.

### Deleted documents

When a shared document is deleted, recipients no longer see it and the rest of the share still opens. The document is then taken out of the share and shown as **Deleted document** in its detail; the **Documents** column still counts it. Restoring the document from the [recovery bin](/docs/flowerdocs/concepts/recovery-bin) does not put it back in the share: share it again in a new share.

When every document of a share in progress is deleted, the share is revoked automatically.

### Revocation after failed identifications

When a recipient's identification fails too many times, it is blocked for a few minutes. When blocks repeat, the share is revoked automatically. The limits are set on the **Share UI**, see [Share UI installation](/docs/flowerdocs/install/share-ui).

This revocation raises an alert in **FlowerDocs GUI**:

- the creator sees the number of alerts next to **My shares**, and the share managers and the administrators next to **All shares**
- the title of the share carries an alert icon in the lists, and its detail carries a banner
- the alert disappears for everyone once the creator, a share manager or an administrator opens the detail of the share

Duplicate the share to send a new link.

## Recipient side

The share link opens the **Share UI**:

1. **Access shared documents** asks for the email address the share was sent to. An address that is not a recipient of the share is refused.
2. Once identified, the recipient sees who shared the documents, how many days the share stays open, the message, and the documents in a viewer.
3. After a period of inactivity, the session ends and the recipient enters the email address again.

| Right               | What the recipient can do                                                                          |
| ------------------- | -------------------------------------------------------------------------------------------------- |
| **Read only**       | View the document                                                                                  |
| **Read + Download** | View the document and download it as a PDF, or in its original format for a video or an audio file |

Recipients cannot print the documents nor see their annotations. Page rotations saved in **FlowerDocs** are shown; the ones a recipient makes in the viewer are not saved.

When the link no longer opens the share, the page says why and whom to ask, with the name and email address of the creator of the share when they are known:

- the share has expired, with its end date
- the share has been cancelled: it was revoked
- the link does not match the share: **Invalid link**

The **Share UI** is displayed in English or French: the language of the `locale` parameter of the link, otherwise the language of the browser, otherwise English.

:::note
**FlowerDocs GUI** says that a share is *revoked*; the **Share UI** tells the recipient that it has been *cancelled*.
:::
