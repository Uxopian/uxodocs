---
title: External document sharing
sidebar_position: 13
description: What an external share is, what it contains, how it lives and ends, and who can act on it.
date: "2026-12-11"
---

:::info
An external share gives people outside **FlowerDocs** access to a set of documents for a limited time. Recipients open the share link in the **Share UI**, a web application separate from **FlowerDocs GUI**, and identify with their email address.
:::

A share lets a user hand documents to people who have no **FlowerDocs** account, without creating users, without copying the documents out of the platform, and without leaving the access open forever. The share is the only thing the recipients can reach: it exposes neither the rest of the repository nor the user's own rights.

Installing the **Share UI** is described in [Share UI installation](/docs/flowerdocs/install/share-ui).

## What a share is

A share is an object of its own that **references** documents. It does not copy them. It is made of:

| Property              | Description                                                                                                                         |
| --------------------- | ----------------------------------------------------------------------------------------------------------------------------------- |
| Name                  | Required. Recipients see it when they open the share.                                                                               |
| Documents             | The shared documents, each with its own right: **Read only** or **Read + Download**.                                                |
| Authorised recipients | Required. The email addresses that may open the share.                                                                              |
| Message               | Optional, up to 800 characters. Recipients see it when they open the share.                                                         |
| End date              | The share ends at the end of its last day. The duration is limited to 90 days and is 30 days by default.                            |
| Link                  | The unique address recipients use to open the share. It is generated when the share is created and is valid only for this share.    |
| Creator               | The user who created the share. The creator is shown to recipients when a link no longer opens the share, so they know whom to ask. |

The default duration can be set by the administrator, see [External sharing settings](/docs/flowerdocs/config/core/external-sharing).

A share is never modified once created. To change its recipients, documents or duration, create a new share, possibly by duplicating an existing one (see [Duplication](#duplication)).

## Who can share

Sharing a document requires the `SHARE` permission on the [ACL](/docs/flowerdocs/config/core/securite/acl) of **each** document of the share. A user cannot share a document he could not otherwise consult.

A document reserved by another user cannot be shared, see [Reservations](/docs/flowerdocs/concepts/reservations).

## Send a share

**FlowerDocs** never sends a share to its recipients by itself: creating a share does not notify anyone, and the link has to be sent manually.

Once the share has been successfully created from the interface, the following options allow to send it to the recipients:

**Copy link** to send it a secured way on your own.

**Send by email**. This option opens a new draft mail in the default mail client of the workstation:

- the recipients in Bcc, so that they do not see each other
- the subject *Documents shared with you:* followed by the share name
- the message for the recipient, then the link, in the body

When the workstation has no default mail client, the button does nothing and no error is shown. To check, type `mailto:test@example.com` in the address bar of the browser: if no new message opens, the workstation has no default mail client. On a workstation managed by an IT department, the default mail client may be set by policy: contact the IT department.

Only one default mail client is used at a time. To set it:

| Mail client                                 | Setting    |
| ------------------------------------------- | ----------------------------------------------------------------------------- |
| Desktop mail client, whatever the browser   | Windows: **Settings > Apps > Default apps**, search `MAILTO` and choose the mail client.       |
| Webmail in Chrome or Edge                   | Open the webmail and accept the browser prompt to open email links. Then set the webmail as the default email handler in `chrome://settings/handlers` (`edge://settings/content/handlers` in Edge), and set the browser as the `MAILTO` default application of the operating system. |
| Webmail in Firefox                          | **Settings > General > Applications**, `mailto`, choose the webmail.                                                                                                                                                                     
## Identification of the recipients

The link alone does not open a share: knowing the address is not enough. A recipient must also give an email address that is among the authorised recipients of the share. An address that is not one of them is refused.

This identification does not create an account and does not give access to anything outside the share. Once identified, a recipient consult the shared documents in a session that ends after a period of inactivity.

:::warning
When identification fails too many times, it is blocked for a few minutes. After several blocking, the share is revoked automatically, see [Automatic revocation](#automatic-revocation). The limits are set on the **Share UI**, see [Share UI installation](/docs/flowerdocs/install/share-ui).
:::

## Rights of the recipients

The rights are chosen document by document when the share is created.


| Right               | What the recipient can do                                                                          |
| ------------------- | -------------------------------------------------------------------------------------------------- |
| **Read only**       | View the document                                                                                  |
| **Read + Download** | View the document and download it as a PDF, or in its original format for a video or an audio file |

Whatever the right, recipients cannot print the documents nor see their annotations. Page rotations saved in **FlowerDocs** are shown; the ones a recipient makes in the viewer are not saved.

## Life cycle

A share has one of three statuses:

| Status          | Meaning                                                              |
| --------------- | -------------------------------------------------------------------- |
| **In progress** | The link opens the share.                                            |
| **Expired**     | The end date has passed. This is the normal end of a share.          |
| **Revoked**     | The share was ended before its end date, by a user or automatically. |

A share only goes from **In progress** to **Expired** or to **Revoked**. Both are final: an ended share is never reopened. A share whose end date has passed is **Expired** even if no one has looked at it since.

### Revocation

Revoking a share ends it at once. **It cannot be undone**: the link no longer opens the share, and the recipient is told that the share has been cancelled.

A share in progress can be revoked by:

- its creator
- the members of the Share managers team (`SHARE_MANAGER` profile)
- the administrators (`ADMIN`, `SYSTEM_ADMIN`), see [Administration roles](/docs/flowerdocs/concepts/securite/administration-roles)

### Automatic revocation

A share is revoked automatically in two cases:

- when the identification of its recipients has been blocked repeatedly
- when every document of the share has been deleted

The first case is a security measure: it is treated as a possible attempt to guess an authorised address. It raises an **alert** for the creator of the share, the share managers and the administrators, who are expected to look at what happened. The alert is cleared for everyone as soon as one of them opens the detail of the share.

### Duplication

Duplicating a share creates a **new** share, with its own link and its own end date, from the properties of an existing one: name, message, recipients and documents with their rights. The duration is counted again from the day of the duplication. The original share is left unchanged.

Duplication is the way to send a new link once a share has expired, been revoked or when what is shared needs to change. It works whatever the status of the original share. Documents that have been deleted, or that the user can no longer read, are left out of the new share.

It is available to the creator of the share, the share managers, the administrators, and any user who has the `SHARE` permission on its documents.

## Visibility of shares

Who can see a share depends on its relation to it:

| Who                                               | Sees                                                                                                          | Where                                                                                                       |
| ------------------------------------------------- | ------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| The creator                                       | Their own shares, with their link                                                                             | **My shares**, in the menu. It is shown once the user has created at least one share.                       |
| Share managers and administrators                 | Every share of every user, with its link                                                                      | **Administration > Security > All shares**, which also shows the creator of each share.                     |
| Any user who can read one of the shared documents | The shares in progress that hold this document, without their link and without the documents they cannot read | The opened document: a banner says that its content is shared, and **View active shares** lists the shares. |

The link is an access credential, so only the creator, the share managers and the administrators can retrieve it, and only while the share is in progress.

Documents of a share that a viewer cannot read are reported as unavailable rather than hidden, and deleted documents are reported as deleted, so that the content of a share is never misrepresented.

## Effect on the shared documents

### Live content

A share exposes the **current** content of the documents, not a snapshot taken when it was created. Any change to the content of a document, such as a new version of its file, is visible to the recipients as soon as it is saved. Changes to its tags are not exposed, because recipients do not see them.

For this reason a shared document is flagged to any user who can read it, so that nobody modifies its content without knowing it is visible from outside.

### Deletion

When a shared document is deleted, recipients no longer see it and the rest of the share still opens. The document is taken out of the share for good: restoring it from the [recovery bin](/docs/flowerdocs/concepts/recovery-bin) does not put it back, and it has to be shared again in a new share.

When every document of a share in progress is deleted, the share is revoked automatically.

## Traceability

The history of a share records its life, so that the creator, the share managers and the administrators can tell who accessed what:

- the creation, with its creator
- each opening of the share by a recipient
- each document downloaded
- the expiry
- the revocation, with who revoked it and when
- the temporary blocks of the identification

The history of each shared document also records those facts.
