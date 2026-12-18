---
title: Share UI
sidebar_position: 3.5
description: Install the FlowerDocs Share UI, where external recipients open the documents shared with them, run it as a service and connect it to Core, the GUI and ARender
---

**FlowerDocs Share UI** is the web application an external recipient reaches through a share link. It calls **FlowerDocs Core** with a system administrator account and shows the shared documents through the ARender rendition server.

## Prerequisites

- **FlowerDocs Core**, **FlowerDocs GUI**, Redis and the ARender rendition server, installed as described in [Before getting started](/docs/flowerdocs/install/getting-started).
- The Java version and the operating system given in [Prerequisites](/docs/flowerdocs/install/prerequisites), as for Core and the GUI.
- `flower-docs-share-ui-webapp-{{version}}.jar` from the [download portal](/docs/flowerdocs/install/prerequisites#download), checked against its `.sha256` file (see [Verification of downloaded application integrity](/docs/flowerdocs/install/prerequisites#verification-of-downloaded-application-integrity)).

## Installation process

In this section, `${APP_HOME}` is the folder in which the Share UI is deployed.

- Place `flower-docs-share-ui-webapp-{{version}}.jar` in the `${APP_HOME}` folder.
- Add the `share-ui.properties` configuration file to `${APP_HOME}`.

The Share UI reads `share-ui.properties` from its working directory, so start it from `${APP_HOME}`.

## Configuration

The following `share-ui.properties` connects the Share UI to Core, the rendition server and Redis:

```properties
ws.url=http://<core>:8081/core/rest
flower.password=ENC(<system administrator password>)
share.token.secret=ENC(<signing key>)
arender.server.rendition.hosts=http://<document service broker>:8761
spring.data.redis.host=<redis>
spring.data.redis.port=6379
```

### General

| Name                             | Type     | Description                                                                                                                                                                                                                                  |
| -------------------------------- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `share.port`                     | Integer  | Port of the application (default: `8083`)                                                                                                                                                                                                    |
| `share.context`                  | String   | Context path of the application (default: `/shareUI`)                                                                                                                                                                                        |
| `ws.url`                         | String   | **FlowerDocs Core** REST URL (default: `http://localhost:8081/core/rest`)                                                                                                                                                                    |
| `flower.user`                    | String   | System administrator account the Share UI uses to call **FlowerDocs Core** (default: `system`)                                                                                                                                               |
| `flower.password`                | String   | Password of this account, which can be given as `ENC(...)`. Required                                                                                                                                                                         |
| `secret`                         | String   | Secret that decrypts the `ENC(...)` values, see [Secrets](/docs/flowerdocs/config/core/securite/secrets)                                                                                                                                     |
| `share.token.secret`             | String   | Key that checks the share links Core signs (environment variable `SHARE_TOKEN_SECRET`). Required, given as `ENC(...)`: a plain-text value stops the startup. Once decrypted, it is at least 32 bytes long and the same key as Core's |
| `arender.server.rendition.hosts` | String   | URL of the ARender document service broker (default: `http://localhost:8761`)                                                                                                                                                                |
| `share.ui.session.timeout`       | Duration | Time a recipient session lasts without a request (default: `1800s`)                                                                                                                                                                          |
| `share.management.port`          | Integer  | Internal port of the health check (default: `9083`)                                                                                                                                                                                          |

### Logging

| Name                 | Type   | Description                                                                 |
| -------------------- | ------ | --------------------------------------------------------------------------- |
| `logging.file.name`  | String | Log file path and name (default: `flowerdocs-shareUI.log`, in the working directory) |
| `logging.level.root` | String | Log level: `WARN`, `ERROR`, `INFO`, `DEBUG`                                 |

### Redis

| Name                     | Type    | Description                            |
| ------------------------ | ------- | -------------------------------------- |
| `spring.data.redis.host` | String  | Redis host name (default: `localhost`) |
| `spring.data.redis.port` | Integer | Redis listening port (default: `6379`) |

Recipient sessions are kept in Redis, so any instance can serve any request. Redis takes the same `spring.data.redis.*` properties as in [Core configuration](/docs/flowerdocs/install/config/core-config#redis). The session is held in the `SHARE_SESSION` cookie, which the browser only sends over HTTPS.

## Launch

### Manual launch

From `${APP_HOME}`:

```bash
java -jar flower-docs-share-ui-webapp-{{version}}.jar
```

### Installation in service

#### Linux

The Share UI is installed as a Linux `systemd` service, as Core and the GUI (see [Launch](/docs/flowerdocs/install/start)). In this section, the JAR and `share-ui.properties` are placed in the `/opt/flowerdocs` folder.

#### Service systemd

Create the `share-ui.service` file in the `/etc/systemd/system` directory:

```service
[Unit]
Description=flowerdocs-share-ui

[Service]
WorkingDirectory=/opt/flowerdocs
EnvironmentFile=-/opt/flowerdocs/flower-docs-share-ui-webapp-{{version}}.conf
ExecStart=/bin/bash -c 'exec java ${JAVA_OPTS} -jar /opt/flowerdocs/flower-docs-share-ui-webapp-{{version}}.jar ${RUN_ARGS}'
User=flowerdocs
Restart=always

[Install]
WantedBy=multi-user.target
```

#### Environment file

The `JAVA_OPTS` (JVM options) and `RUN_ARGS` (application arguments) variables are defined in `/opt/flowerdocs/flower-docs-share-ui-webapp-{{version}}.conf`:

```properties
JAVA_OPTS="-Xmx768m"
RUN_ARGS=""
```

#### Boot start

Reload the `systemd` configuration, then have the service started at boot:

```bash
systemctl daemon-reload
systemctl enable share-ui.service
```

#### Commands

```bash
systemctl start share-ui.service
```

Other standard commands are also supported: `status`, `stop` or `restart`.

### Check

Once started, the log shows the Core, rendition and Redis addresses the Share UI uses, in lines starting with `Share UI`. The status endpoint answers `UP` on the management port, from the server itself:

```bash
curl http://localhost:9083/actuator/status
```

### Docker

The image `docker.uxopian.com/release/flower-docs-share-ui:{{version}}` takes the same properties as environment variables, publishes port `8083` and checks its own status on the management port. The `share-ui` profile of `flowerdocs-stack.yml` starts it (see [Docker](/docs/flowerdocs/install/docker)).

## Reverse proxy

- Publish the `/shareUI` path (the value of `share.context`) over HTTPS, on a domain recipients can reach.
- Pass the visitor's address in the `X-Forwarded-For` header: the identification limits count failures per visitor address, so without it every visitor behind the proxy shares one count.
- Do not publish the management port (`share.management.port`).
- Do not make the ARender rendition server reachable from a browser: the Share UI serves the shared documents itself.

The Share UI reads `X-Forwarded-For` and `X-Forwarded-Proto` only from a proxy on a private address, such as `10.x`, `172.16-31.x`, `192.168.x` or loopback. For a proxy on another address, list it in `server.tomcat.remoteip.internal-proxies` (a regular expression) in `share-ui.properties`. When failures are still counted against a proxy's address, the Share UI logs a warning about it once an hour.

For example, with nginx in front of a Share UI reached at `share-ui:8083`:

```nginx
location /shareUI/ {
    proxy_pass http://share-ui:8083/shareUI/;
    proxy_set_header Host $host;
    proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    proxy_set_header X-Forwarded-Proto $scheme;
}
```

## Identification limits

A recipient identifies before opening a share. Too many failed identifications block the visitor's address on the share, then revoke the share:

| Name                                            | Type     | Description                                                                                                                              |
| ----------------------------------------------- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `share.ui.identification.max-failures`          | Integer  | Failed identifications from one address, within `failure-window`, that block this address on the share (default: `5`)                  |
| `share.ui.identification.failure-window`        | Duration | Period over which the failures of one address are counted (default: `15m`)                                                              |
| `share.ui.identification.block-duration`        | Duration | Time an address stays blocked on the share (default: `15m`)                                                                              |
| `share.ui.identification.max-blocks`            | Integer  | Blocks on one share, within `block-window`, that revoke the share (default: `3`)                                                         |
| `share.ui.identification.block-window`          | Duration | Period over which the blocks and the failures of one share are counted (default: `24h`)                                                  |
| `share.ui.identification.max-share-failures`    | Integer  | Failed identifications on one share, from any address, within `block-window`, that revoke the share (default: `30`)                     |

Every value must be positive. An IPv6 address counts as its `/64` network.

## FlowerDocs Core

Set `share.token.secret` in `core.properties` as described in [External sharing](/docs/flowerdocs/config/core/external-sharing). Each application can encrypt it with its own `secret`, as long as the decrypted keys are the same on both sides.

## FlowerDocs GUI

The GUI builds the share links from `gui.properties`:

```properties
gui.external.share.ui.url=/shareUI
```

| Name                        | Type   | Description                                                                                                                                                                                 |
| --------------------------- | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `gui.external.share.ui.url` | String | Address of the Share UI in the share links (default: `/shareUI`). A path is resolved on the domain the user is on, and must match `share.context`. A complete URL, such as `https://share.example.com/shareUI`, is used as it is |


### Per scope

A path such as `/shareUI` follows the domain each user is on, which suits scopes reached on their own domain. When the Share UI of a scope is at another address, set it for that scope in one of its `GUIConfiguration` documents (see [GUI configuration](/docs/flowerdocs/config/gui/getting-started)):

```xml
<bean id="externalShareConfiguration" class="com.flower.docs.gui.client.share.ExternalShareConfiguration">
  <property name="uiUrl" value="https://share.example.com/shareUI" />
</bean>
```

## ARender

The Share UI opens the shared documents through the ARender provider of **FlowerDocs Core**, which Core serves while `arender.provider.enabled` is `true` (default: `true`). Declare Core as the `flowerdocs` provider in the configuration of the document service broker:

```properties
arender.security.provider-token.header=token
arender.security.provider-token.provider=flowerdocs
registry.providers.flowerdocs.base-url=http://<core>:8081/core/rest/arender/provider
registry.providers.flowerdocs.whitelisted-params=fdDocId,fdFileId,fdVersionId,fdTmpFileId,scope,shareId
```
