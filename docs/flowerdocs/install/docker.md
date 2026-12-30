---
title: Docker
sidebar_position: 6
date: "2000-03-31T13:20:01+02:00"
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
content_hash: 4bff1f4135131eac467d7e1ccf7bbc572dd50653e49e5282da86c5c3db9782ba
---

## Docker installation

This page describes how to launch a Docker environment, including the prerequisites.

For configuration of OpenSearch, Redis and OpenLDAP applications, please refer to the product documentation for production use.

### Prerequisites

FlowerDocs packages and Docker images are distributed through the [Uxopian download portal](https://downloads.uxopian.com). Access requires a token: request one by opening a ticket on the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59).

- **Docker images:** log in to the Uxopian registry with your token, then pull the FlowerDocs images from `docker.uxopian.com/release`:

  ```bash
  docker login docker.uxopian.com -u release -p <your-token>
  ```

  | Image | Path |
  | ----- | ---- |
  | FlowerDocs Core | `docker.uxopian.com/release/flower-docs-core:{{version}}` |
  | FlowerDocs GUI | `docker.uxopian.com/release/flower-docs-gui:{{version}}` |
  | FlowerDocs CLM | `docker.uxopian.com/release/flower-docs-clm:{{version}}` |
  | FlowerDocs ARender HMI | `docker.uxopian.com/release/flower-docs-arender-hmi:{{version}}` |
  | FlowerDocs Share UI | `docker.uxopian.com/release/flower-docs-share-ui:{{version}}` |

  The list of images is also shown on the [FlowerDocs Docker page of the portal](https://downloads.uxopian.com/?product=flowerdocs-docker&version={{version}}). The ARender images are published on the same registry (product *ARender Docker* on the portal).
- **Templates package:** download `flower-templates-{{version}}.jar` from the [FlowerDocs {{version}} page of the portal](https://downloads.uxopian.com/?product=flowerdocs&version={{version}}), and check it against its `.sha256` file (see [Verification of downloaded application integrity](/docs/flowerdocs/install/prerequisites#verification-of-downloaded-application-integrity)).
- Extract the package (a JAR is a ZIP archive), for example: `unzip flower-templates-{{version}}.jar -d flower-templates-{{version}}-package`

In the `docker` folder, a `.env` file is present. It may be hidden, depending on your system. This file defines the variables used in Docker Compose files.

### ARender Rendition installation

- Open the `docker` folder
- Copy the `.env`, `arender-stack.yml` files to the folder of your choice
- Run the following command in this folder: `docker-compose -f arender-stack.yml up`

### FlowerDocs installation

- Open the `docker` folder
- Copy the `.env`, `flowerdocs-stack.yml`, `custom-opensearch.yml`, `core.properties`, `gui.properties` files and the `ldifs` folder into the folder of your choice.
- Within the `flowerdocs-stack.yml` file, change the LDAP administrator password `LDAP_ADMIN_PASSWORD`.
- Within the `.env` file, set `LDAP_DEMO_PASSWORD`, the password of the demo accounts below. The OpenLDAP container does not start without it.
- Run the following command in this folder: `docker-compose -f flowerdocs-stack.yml --profile="*" up`

The OpenLDAP container creates three demo accounts, all with the password `LDAP_DEMO_PASSWORD`:

| Account        | Groups                               |
| -------------- | ------------------------------------ |
| `fadmin`       | `Admin`                              |
| `user_update`  | `JURIDIQUE`, `COMPTABILITE`, `SANTE` |
| `user_consult` | `groupe5`                            |

These accounts are for a local demo only.

For use in a non-development environment, `token.key` and `system.admin.password` must be changed. More details are available [here](/docs/flowerdocs/config/core/securite/ldap).

## Deploy the scope

The rest of this documentation allows you to start up a FlowerDocs application with a scope that includes the minimal technical model.

### Creation

**FlowerDocs Core** must be started.

- Open the `flower-templates-{{version}}-package` folder.
- Run the following command, adapting the value of the `ldapPassword` variable:

`docker run --volume=${PWD}\default-scope:/clm/default-scope --network=flowerdocs-net docker.uxopian.com/release/flower-docs-clm:{{version}} delete create --template=default-scope --scope=DEFAULT --password=yourPassword --ws.url=http://flower-docs-core:8081/core/rest --data.dir=/clm/ --ldap.type=OPENLDAP --ldap.baseDN="dc=flowerdocs,dc=com" --ldap.user="cn=admin,dc=flowerdocs,dc=com" --ldap.url=ldap://openldap-flowerdocs:389 --ldap.password=changeme --ldap.attributes.id=CN --ldap.attributes.search=displayName --ldap.attributes.displayName=displayName --ldap.attributes.members=uniqueMember`

### Access

- Access the **FlowerDocs GUI** url: `http://localhost:8080/gui/?scope=DEFAULT`
- Login as system administrator
    - Username= `system`
    - Password = `yourPassword` or the one you entered in the configuration files.
- To add new users, go to : `http://localhost:8080/gui/?admin=true#/admin:/iam/users`
