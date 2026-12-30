---
title: Upgrade Notes 2026.3.0
description: Upgrade Notes 2026.3.0
toc_max_heading_level: 4
---

# Upgrade notes 2026.3.0

## Version upgrade

### Upgrading from 2026.2.x

Direct upgrade is supported, you will need to follow the plan :

1. Apply needed modifications after reading this upgrade notes
2. Upgrade ARender to 2026.5.0
3. Start all applications with their prerequisites
4. Create the share index of each existing scope with the CLM [`create-share-index`](/docs/flowerdocs/install/clm/jobs#create-share-index) operation, after the applications have started (scopes created with 2026.0.x, 2026.1.x or 2026.2.x have none; a scope upgraded from 2025 gets it from the [reindexing job](/docs/flowerdocs/install/opensearch/os-migrate))

### Upgrading from 2026.1.x or 2026.0.x

Apply the upgrade notes of each previous version first, in this order, then this upgrade notes, following the plan above:

- [2026.1.0 upgrade notes](/release-note/flowerdocs/2026.1.0/upgrade-notes) (from 2026.0.x only)
- [2026.2.0 upgrade notes](/release-note/flowerdocs/2026.2.0/upgrade-notes)

### Upgrading from 2025.x.x or earlier

Direct upgrade is **not** supported. Upgrades from 2025.x.x or earlier to 2026.3.0 must follow the following plan :

1. Apply the [2026.0.0 upgrade notes](/release-note/flowerdocs/2026.0.0/upgrade-notes) first, as well as all upgrade notes between your version and 2026.0.0
2. Then apply the [2026.1.0 upgrade notes](/release-note/flowerdocs/2026.1.0/upgrade-notes), the [2026.2.0 upgrade notes](/release-note/flowerdocs/2026.2.0/upgrade-notes) and this upgrade notes, following the plan above

## Architecture

### Added components

- **FlowerDocs Share UI** (`flower-docs-share-ui`): the application in which an external recipient opens the documents shared with them. Deploy it only to offer external sharing (see [Share UI](/docs/flowerdocs/install/share-ui)). It is delivered as `flower-docs-share-ui-webapp-2026.3.0.jar` on the download portal and as the image `docker.uxopian.com/release/flower-docs-share-ui:2026.3.0`.

### Modified components

- **ARender** 2026.3.1 → 2026.5.0
- **Plume** 2026.2.0 → 2026.3.0

### Delivery

**Docker stack of the default template.** The stack in `flower-templates-2026.3.0-package.zip` now pulls the FlowerDocs and ARender images from the Uxopian registry, `docker.uxopian.com/release` (`DOCKER_REGISTRY` in `.env`), instead of Artifactory: log in with `docker login docker.uxopian.com -u release -p <your-token>`, with the token of the download portal.
**Bundled OpenLDAP of the default template.** The `ldap` profile of the docker stack in `flower-templates-2026.3.0-package.zip` now seeds three demo accounts, `fadmin` (group `Admin`), `user_update` (groups `JURIDIQUE`, `COMPTABILITE`, `SANTE`) and `user_consult` (group `groupe5`), instead of the 49 test accounts of previous versions. Their password is no longer fixed: set `LDAP_DEMO_PASSWORD` in `.env` before starting the `ldap` profile, which refuses to start without it. If a demo or test environment relied on one of the other accounts, create it in your directory before upgrading. For any use other than a local demo, connect FlowerDocs to your own directory.

## Customisation and configuration

### Configuration

#### Added properties

The Share UI properties are on the [Share UI](/docs/flowerdocs/install/share-ui) page.

| Property                                           | File                            | Default    | Description                                                                                                                                                                                                                                       |
| :------------------------------------------------- | :------------------------------ | :--------- | :------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `gui.external.share.ui.url`                        | `gui.properties`                | `/shareUI` | Address of the Share UI used to build share links. A path uses the domain the user is on, so each scope served on its own domain gets links on that domain; a full URL (`https://...`) is used as is. Must match `share.context` of the Share UI. |
| `share.token.secret`                               | `core.properties`               | none       | Key with which Core signs the share links (environment variable `SHARE_TOKEN_SECRET`). Required to share. Give it as `ENC(...)`, with the same key as on the Share UI.                                                                            |
| `arender.security.provider-token.header`           | ARender document service broker | none       | Set to `token`, for external sharing.                                                                                                                                                                                                             |
| `arender.security.provider-token.provider`         | ARender document service broker | none       | Set to `flowerdocs`.                                                                                                                                                                                                                              |
| `registry.providers.flowerdocs.base-url`           | ARender document service broker | none       | Set to `http://<core-host>:8081/core/rest/arender/provider`.                                                                                                                                                                                      |
| `registry.providers.flowerdocs.whitelisted-params` | ARender document service broker | none       | Set to `fdDocId,fdFileId,fdVersionId,fdTmpFileId,scope,shareId`.                                                                                                                                                                                  |

#### Encrypted values

Encrypted property values now use AES-256. The `/core/rest/encrypt` endpoint and the CLM `string-encrypt` operation return `ENC(AES256:...)` values, decrypted with the same `secret` (environment variable `SECRET`) as before. The previous algorithm is kept for decryption only: values encrypted by an earlier version keep working and do not need to be encrypted again, but every new value is encrypted with AES-256 (see [String encryption](/docs/flowerdocs/apis/core/examples/stringEncryptor)).

### Product

#### Security

- Improvements to FlowerDocs security have been made by upgrading library versions and internal behaviours. This proactive approach ensures better protection against vulnerabilities.

#### External document sharing

External sharing is available: users see the **Share** action, and Core refuses every share (`F00836`) until a share key is set. To offer it (see [External document sharing](/docs/flowerdocs/concepts/sharing)):

1. **Install the Share UI and set the share key** `share.token.secret` on Core and on the Share UI, following [Install the Share UI](/docs/flowerdocs/install/share-ui) and [External sharing settings](/docs/flowerdocs/config/core/external-sharing).
2. **Declare Core as the** `flowerdocs` **provider** of the ARender document service broker. The `authorized.urls` entry for Core added in 2026.2.0 can be removed.
3. **Create the share index** of each scope created with 2026.0.x to 2026.2.x, with the CLM [`create-share-index`](/docs/flowerdocs/install/clm/jobs#create-share-index) operation. Scopes created with 2026.3.0 or reindexed from 2025 already have it.
4. **Update existing scopes from the default scope template**: `SHARE_MANAGER` profile, `TokenMode` tag, `Logo` class.
5. **Grant the** `SHARE` **permission** to the users who may share.

#### Search

- **User criteria offer the _is empty_ and _is not empty_ operators** (`EMPTY`, `NOT_EMPTY`), as text criteria do. A criterion restricted to a list of operators keeps only those (see [Configure search](/docs/flowerdocs/config/gui/search/configure)).

#### Behaviour changes

##### Administration roles

- **`RECOVERYBIN_MANAGER` no longer restores or purges components of a technical class.** This is reserved for `ADMIN` and `SYSTEM_ADMIN`; others are refused with `F00336` (see [Administration roles](/docs/flowerdocs/concepts/securite/administration-roles) and [Recovery bin](/docs/flowerdocs/concepts/recovery-bin)).
- **New `SHARE_MANAGER` role** (team Share managers in the default scope template): its members see, open and revoke the shares of every user. Add the team to existing scopes to use it. See [Administration roles](/docs/flowerdocs/concepts/securite/administration-roles).
- **`SECURITY_ADMIN` creates and edits business teams.** A team identifier used twice in a scope is refused with `F00337`. See [Administration roles](/docs/flowerdocs/concepts/securite/administration-roles).

##### Exploitation

- **CSV exports are stored under `file.dir`.** When `export.files.base.dir` is not set, Core now writes CSV exports to `<file.dir>/<scope>/exports` instead of the JVM temporary folder, so that any Core instance sharing the file system can serve them. A value set in `export.files.base.dir` still takes precedence (see [Export](/docs/flowerdocs/config/core/export)).

### API

#### Behaviour changes

- **New facts for shares.** `fact.registrations.document` now also records `share`, `share_revoke`, `share_expire`, `share_view` and `share_download`, and the new `fact.registrations.share` records the life of each share. Integrations that read facts receive these new actions (see [History](/docs/flowerdocs/concepts/facts)).
- **`F00805`**, refused share end date, now reads `The maximum duration of a share is {0} days.`
- **An empty date tag value is ignored when a component is created**, instead of failing the creation. A value the index refuses is now reported with the new technical code `T00109`: integrations that recognise refused values by `T00101` or `T00102` must also handle it.

#### Additions

##### REST API

- **Shares can be revoked and searched**: `POST /core/rest/share/{id}/revoke`, and `POST /core/rest/share/search` by status, document, recipient or owner (see [Share API](/docs/flowerdocs/apis/core/examples/share)).
- **`POST /core/rest/token/identity`** takes a token in its body and, once its signature and expiry are checked, returns its user: identifier, display name, scope, profiles, groups (full token only), delegators, attributes, expiry and whether it is light. It needs no credential other than the token. A token not issued by this FlowerDocs or modified is refused with `T01027`, an expired one with `T01028` (see [Token identity](/docs/flowerdocs/apis/core/examples/tokenIdentity)).

##### Token mode of plugin routes

- A `Route` document takes an optional `TokenMode` tag, `full` or `light` (see [Plugins](/docs/flowerdocs/config/gui/plugins)).
- Without it, or with an unknown value, the route keeps forwarding the user's session token.
- A `light` route forwards a token derived for each call, without the user's groups, which replaces any token header the client sent: the plugin can identify the user but cannot call FlowerDocs with it (`T01026`).
- The `TokenMode` tag class and the tag on the `Route` class come with the default scope template.

##### JavaScript API

- Search popup (see [Search popup](/docs/flowerdocs/apis/jsapi/popups/recherche)):
    - `setResultActionsEnabled(boolean)` hides the quick actions, the contextual menu and the CSV export of its results.
    - `setTableDisplayOnly(boolean)` shows its results as a list only.

##### Error codes

See [Error codes](/docs/flowerdocs/apis/core/errorCodes).

| Code     | Message                                                                                                                                                                                                                                    |
| :------- | :----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `F00336` | `You cannot restore {0}: its class '{1}' is technical. Restoring or purging the documents, folders and tasks of a technical class is reserved for the ADMIN or SYSTEM_ADMIN profile.` (`purge` and `update` variants)                      |
| `F00337` | `The team id {0} is already used by another team of the scope. Team ids must be unique.`                                                                                                                                                   |
| `T01026` | `FlowerDocs refused this request because its token only identifies the user to a plugin and cannot be used to call FlowerDocs. If this plugin needs to call FlowerDocs, an administrator can set its plugin route to the full token mode.` |
| `T01027` | `FlowerDocs cannot tell who this token belongs to: it was not issued by this FlowerDocs, it was modified, or it is not a FlowerDocs token. The application that sent it must send the token it received unchanged.`                        |
| `T01028` | `FlowerDocs cannot tell who this token belongs to because it expired at {0}. The user must sign in again.`                                                                                                                                 |

## FlowerDocs GEC

Update the GEC scope with CLM.

### Deployment

- **The GEC services accept HTTP request headers up to 64 KB**, instead of 8 KB, so that the requests of users with a large token (many groups) are no longer refused with HTTP 400. Nothing to change: the value is set in the application, and its `server.max-http-request-header-size` line is shown commented in each service's properties file to override it.

### Modified configuration documents

From the GEC client package (`gec-scope`). Its `gec-env-scope`, GEC with eProcess, receives these changes and the eProcess ones listed in FlowerDocs eProcess.
The following configuration documents have been added :

- `acl-logo-administration.xml`
- `Logo.xml`
- `LogoType.xml`
- `TokenMode.xml`

The following configuration documents have been modified :

- `gec-useModel.js`
- `Route.xml`
- `scope.xml`
- `sol-workflowAdmin.js`
- `solutionStyle.css`

## FlowerDocs eProcess

Update the eProcess scope with CLM.

### Deployment

- **The eProcess services accept HTTP request headers up to 64 KB**, instead of 8 KB, so that the requests of users with a large token (many groups) are no longer refused with HTTP 400. Nothing to change: the value is set in the application, and its `server.max-http-request-header-size` line is shown commented in each service's properties file to override it.

### Attachments

- **The attachment search popup no longer offers quick actions, the contextual menu or the CSV export** on its results: it is used only to pick the documents to attach (see [Attachment action](/docs/flowerdocs/apis/plugins/attachment#searchattachmentplugin)).

### Modified configuration documents

From the eProcess client package (`env-scope`).
The following configuration documents have been added :

- `acl-logo-administration.xml`
- `Logo.xml`
- `LogoType.xml`
- `TokenMode.xml`

The following configuration documents have been modified :

- `env-useModel.js`
- `Route.xml`
- `scope.xml`
- `searchAttachmentPlugin.js`
- `sol-workflowAdmin.js`
- `solutionStyle.css`
