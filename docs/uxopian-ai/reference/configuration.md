---
title: Configuration file reference
sidebar_label: Configuration files
sidebar_position: 1
last_update:
  date: '2026-08-04T06:50:53.969Z'
  author: CI/CD Bot
content_hash: c10a745118309819f672f03d9b80cbde57030f8a0e7fa33c14141ed7e4cab1c2
---

All configuration files for uxopian-ai are placed in the `./config/` directory on the host, mounted to `/app/config` inside the container. The application imports them at startup via `application.yaml`. This page documents every configuration key in every file.

## application.yml

Controls the base URL, server port, Spring profiles, and tool settings.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `app.base-url` | `APP_BASE_URL` | (empty) | Public base URL for the application (used in generated links) |
| `server.port` | `UXOPIAN_AI_PORT` | `8080` | HTTP port uxopian-ai listens on |
| `server.servlet.context-path` | `CONTEXT_PATH` | (empty) | Optional servlet context path prefix |
| `tools.enabled` | `TOOLS_ENABLED` | `true` | Set to `false` to disable all tool execution |
| `plugins.root.path` | `PLUGINS_ROOT_PATH` | `plugins/` | Directory scanned at startup for plugin JARs |
| `plugins.tools.enabled-tags` | `PLUGINS_TOOLS_ENABLED_TAGS` | `flowerdocs,files,interaction` | Since 2026.0.0-ft5, this no longer gates which tools get *registered* at startup — every `@ToolService` in every plugin JAR present in `plugins/` is always registered. It now only seeds the default tool-tag whitelist on an auto-created [usage profile](../admin/managing_applications.md) (empty = `allowAllTools`). See [Plugin system](../understanding/plugin_system.md#filtering-tools-by-tag). |
| `spring.profiles.active` | `SPRING_PROFILES_ACTIVE` | (empty) | Active Spring profiles. Add `dev` to disable auth. |
| `app.security.secret-key` | `APP_SECURITY_SECRET_KEY` | (built-in key) | AES key that encrypts the stored LLM provider secrets and, since 2026.1.0, the user token kept with a plan run. Base64 of 16, 24 or 32 bytes (`openssl rand -base64 32`); since 2026.1.0 any other value stops the startup. Unset, a built-in key is used and a warning is logged: that key is public, always set your own before the first start. Every replica must use the same key |
| `app.security.previous-secret-key` | `APP_SECURITY_PREVIOUS_SECRET_KEY` | (empty) | Since 2026.1.0. The former key, still accepted for decryption; values are encrypted again with the new key on their next save. On an installation that already ran without its own key, set the built-in key here when you set yours: ask Uxopian support for it |

Example:

```yaml
app:
  base-url: ${APP_BASE_URL:}

server:
  port: ${UXOPIAN_AI_PORT:8080}

tools:
  enabled: ${TOOLS_ENABLED:true}
```

### Gateway-signed request authentication

Since 2026.0.0-ft5, requests can carry a gateway-issued `X-Gateway-Auth` assertion instead of bare `X-User-*` headers.

:::danger[The secret is mandatory since 2026.0.0]
`internal-auth.jwt.secret` is required in **every** profile, `dev` included: `ai-standalone` **refuses to start** without it. Before, a missing secret simply switched verification off and let any caller choose its tenant and roles with bare `X-User-*` headers. Every non-Helm deployment (Docker, plain Java, Compose) must now set `INTERNAL_AUTH_JWT_SECRET` (at least 32 bytes) on `ai-standalone` **and** on the gateway, with the same value. The Helm chart already required it; it also accepts an existing Secret through `appConfig.internalAuth.existingSecret` (the Secret must carry the key `INTERNAL_AUTH_JWT_SECRET`). With the `dev` profile the assertion itself is still not verified.
:::

An assertion without an `exp` claim is refused (`401`). The official gateway always sets one (30 s lifetime by default), so only hand-made tokens are affected.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `internal-auth.jwt.secret` | `INTERNAL_AUTH_JWT_SECRET` | (none — **required**) | HS256 shared secret, **at least 32 bytes**, must be **byte-for-byte identical** to the gateway's own `internal-auth.jwt.secret`. Generate with `openssl rand -base64 48`. |
| `internal-auth.jwt.issuer` | `INTERNAL_AUTH_JWT_ISSUER` | `uxopian-gateway-internal` | Expected `iss` claim on the incoming assertion. |
| `internal-auth.jwt.clock-skew-seconds` | `INTERNAL_AUTH_JWT_CLOCK_SKEW_SECONDS` | `5` | Allowed clock drift when validating the assertion's expiry. |

Rotating the secret requires rolling both services close together — expect `401` responses between the two rollouts until both are running the new value.

## opensearch.yml

OpenSearch connection settings.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `opensearch.host` | `OPENSEARCH_HOST` | `localhost` | OpenSearch host |
| `opensearch.port` | `OPENSEARCH_PORT` | `9200` | OpenSearch port |
| `opensearch.scheme` | `OPENSEARCH_SCHEME` | `http` | Connection scheme (`http` or `https`) |
| `opensearch.username` | `OPENSEARCH_USERNAME` | (empty) | Username for authenticated OpenSearch |
| `opensearch.password` | `OPENSEARCH_PASSWORD` | (empty) | Password for authenticated OpenSearch |
| `opensearch.index-prefix` | `OPENSEARCH_INDEX_PREFIX` | `uxopian-ai` | Prefix used in index names: `{tenant}-{prefix}-{base}` |
| `opensearch.index.auto-expand-replicas` | `OPENSEARCH_INDEX_AUTO_EXPAND_REPLICAS` | `0-1` | Since 2026.1.0. `auto_expand_replicas` of the indices created from now on: no replica on a single node, one as soon as a second node joins. Empty: one fixed replica. Existing indices keep their settings |
| `opensearch.max-connections` | `OPENSEARCH_MAX_CONNECTIONS` | `100` | Since 2026.1.0. Size of the connection pool to OpenSearch (`0`: the client library's pool of 10) |
| `opensearch.index-shards` | `OPENSEARCH_INDEX_SHARDS` | (empty) | Since 2026.1.0. Shards per index, applied when the index is created, e.g. `plan_run_nodes=3,plan_runs=3` |
| `opensearch.async-translog-indexes` | `OPENSEARCH_ASYNC_TRANSLOG_INDEXES` | (empty) | Since 2026.1.0. Indices written with an asynchronous translog, faster at the cost of the last second of writes on a crash. Suggested for heavy plan use: `plan_runs,plan_run_nodes` |
| `opensearch.async-translog-sync-interval` | — | `1s` | Since 2026.1.0. Sync interval of those indices |

Example:

```yaml
opensearch:
  host: ${OPENSEARCH_HOST:localhost}
  port: ${OPENSEARCH_PORT:9200}
  scheme: ${OPENSEARCH_SCHEME:http}
  username: ${OPENSEARCH_USERNAME:}
  password: ${OPENSEARCH_PASSWORD:}
```

:::note[Removed in 2026.0.0]
`opensearch.force-refresh-index` (`OPENSEARCH_FORCE_REFRESH_INDEX`) no longer exists. If it is still set in your files or Helm values (`appConfig.openSearch.forceRefresh`), it is harmless but does nothing.
:::

## llm-clients-config.yml

LLM provider configurations, default provider/model, and context size.

### Default LLM settings

| Key | Env variable | Default | Description |
|---|---|---|---|
| `llm.default.provider` | `LLM_DEFAULT_PROVIDER` | `openai` | Provider written into the [usage profile](../admin/managing_applications.md) that is auto-created for a connection provider that has none. It is **not** a fallback at call time: a call whose prompt and usage profile name no provider fails. |
| `llm.default.model` | `LLM_DEFAULT_MODEL` | `gpt-5.1` | Model configuration written into that auto-created usage profile: an `llmModelConfName`, not a model id. If these two properties are unset, the profile takes the tenant's first LLM provider configuration and its default model. |
| `llm.default.base-prompt` | `LLM_DEFAULT_PROMPT` | `basePrompt` | Default base prompt ID. A usage profile's own `prompt` **replaces** it for the calls of that profile (one base prompt per call); a missing or unpublished profile prompt falls back to this one, with a warning. Agents get no base prompt. |
| `llm.context.size` | `LLM_CONTEXT_SIZE` | `10` | Number of previous requests included in each LLM call |
| `llm.debug.enabled` | `LLM_DEBUG` | `false` | Enable verbose LLM request/response logging |
| `llm.inline.max-size` | — | `5MB` | Largest inline `base64` file accepted in a request. Beyond it: `413 PAYLOAD_TOO_LARGE`, nothing is stored. |
| `llm.document.max-size` | — | `20MB` | Largest file or document sent to a model; it also sets the multipart `max-file-size` (the whole multipart request is capped at 100 MB). A model or provider can lower it with `maxDocumentSizeMb`. Beyond it: `422 DOCUMENT_TOO_LARGE`. |
| `llm.files.retention` | — | `1d` | How long the files sent with a request (inline contents and attachments converted to PDF) are kept so that a retry can send them again. A nightly job purges older files and marks their contents `expired`. `0` keeps nothing. Files sent with `persist: true` are not concerned. |

The three `llm.inline.max-size`, `llm.document.max-size` and `llm.files.retention` keys have no environment variable of their own in the shipped files; set them in `application.yml`, or through Spring's relaxed binding (`LLM_FILES_RETENTION=2d`).

Whether a model reads documents is a flag on the model itself, `documentSupported` (default `false`), set in the model parameters of the LLM provider in the admin UI.

### Provider configuration structure

```yaml
llm:
  provider:
    globals:
      - provider: <provider-id>
        defaultLlmModelConfName: <model-conf-name>
        globalConf:
          apiSecret: <api-key>
          endpointUrl: <provider-url>
          temperature: <float>
          timeout: <duration>
          maxRetries: <int>
          extras:
            <provider-specific-key>: <value>
        llModelConfs:
          - llmModelConfName: <name>
            modelName: <actual-model-name>
            multiModalSupported: <bool>
            functionCallSupported: <bool>
```

### Supported provider identifiers

`openai`, `anthropic`, `azure-openai`, `bedrock`, `gemini`, `mistral-ai`, `huggingface`, `ollama`, `nu-extract`

### Provider-specific extras

| Provider | Extra keys | Description |
|---|---|---|
| `bedrock` | `AwsRegion`, `AwsAccessKey`, `AwsSessionToken` | AWS credentials and region |
| `nu-extract` | `project`, `output`, `rasterizationDPI`, `enableThinking`, `thinkingTokenBudget`, `loopDetection` | NuExtract runs on the NuMind platform — see [NuExtract](#nuextract) below. |

Azure OpenAI (`azure-openai`) does not use extras. The `modelName` field is passed as the deployment name.

#### NuExtract

Since 2026.0.0, a NuExtract model that receives a PDF runs a structured extraction job on the NuMind platform (endpoint `https://bbox.nuextract.ai`, which is also the default in the shipped example). The legacy call (`https://nuextract.ai/api/projects/`) is removed, together with the `modelId` extra and the `model-id` key: set the endpoint to `https://bbox.nuextract.ai`, drop `modelId`, and either set the `project` extra or start the prompt with the JSON template.

| Extra | Description |
|---|---|
| `project` | Id of the NuMind project (starting with `sprj_`); its template and instructions replace the message's. Empty: the message carries the template, as JSON at its very start (e.g. `{"invoiceNumber":"string","total":"number"}`), optionally followed by instructions. |
| `output` | `values`, `positions` or `values-and-positions` (default). With `positions` alone a localization failure is raised; otherwise the values are returned without positions. |
| `rasterizationDPI` | Resolution the pages are read at: automatic, or 1 to 600. |
| `enableThinking` | `true` or `false`: let the model reason before answering. |
| `thinkingTokenBudget` | Most tokens the model may reason with when thinking is enabled. |
| `loopDetection` | `true` or `false`: stop the model when it repeats itself. |

```yaml
nu-extract:
  api-key: ${NUEXTRACT_API_KEY:}
  base-url: https://bbox.nuextract.ai
  model-name: nuextract
  supported-models:
    - modelName: nuextract
      extras:
        project: sprj_your-numind-project-id
```

The answer is JSON, `{ "result": { ... }, "localization": { ... } }`. The provider does not stream: `POST /api/v1/requests/stream` with a NuExtract model answers `422`; use `POST /api/v1/requests`. A message without a document only tests the key (this is what the admin "test" does). The model temperature, seed and maximum tokens are sent to the job.

### Tenant overrides

```yaml
llm:
  provider:
    tenants:
      - tenantId: <tenant-id>
        mergeStrategy: MERGE   # MERGE | OVERWRITE | CREATE_IF_MISSING
        providers:
          - provider: <provider-id>
            globalConf:
              apiSecret: <tenant-specific-key>
```

## prompts.yml

Prompt template definitions.

:::note
Prompts live only as versioned documents in OpenSearch (see [Managing prompts](../admin/managing_prompts.md)); base prompts are seeded once, at tenant creation, from `prompts.globals` below.
:::

| Key | Description |
|---|---|
| `prompts.globals` | List of global prompt definitions (see structure below) |

### Prompt definition structure

```yaml
- id: <unique-id>
  role: SYSTEM | USER | ASSISTANT
  content: |
    Thymeleaf template content...
    [[${variable}]]
  requiresMultiModalModel: false
  requiresFunctionCallingModel: false
  reasoningDisabled: false
  defaultLlmProvider: ""       # provider that answers this prompt (else the usage profile's)
  defaultLlmModel: ""          # model that answers this prompt (else the usage profile's)
```

## metrics.yml

Micrometer metrics and actuator configuration.

| Key | Description |
|---|---|
| `management.elastic.metrics.export.enabled` | Enable/disable OpenSearch metrics export (default: `true`) |
| `management.elastic.metrics.export.host` | OpenSearch URL for metrics. Default reads from `opensearch.*` properties. |
| `management.elastic.metrics.export.index` | Index name for metrics (default: `micrometer-metrics`) |
| `management.elastic.metrics.export.auto-create-index` | Auto-create metrics index (default: `true`) |
| `management.endpoints.web.exposure.include` | Exposed actuator endpoints. Default: `health,info` — `/actuator/loggers` was removed from exposure in 2026.0.0-ft5, and `management.endpoint.loggers.enabled` is `false` as defense-in-depth. See [Upgrade notes](/release-note/uxopian-ai/release-note-2026.0.0-ft5#-upgrade-notes). |
| `management.metrics.uxopian-ai.enable` | Enable custom uxopian-ai metrics (default: `true`) |
| `management.metrics.enable.*` | Standard metric groups disabled by default: `application`, `tomcat`, `logback`, `jvm`, `system`, `http`, `process`, `disk`, `executor` |

## hazelcast.yml

Hazelcast cluster configuration. Used for the session cache and, since 2026.1.0, to pass plan run signals and wake-ups between the uxopian-ai replicas: the replicas of one deployment must form one cluster.

Since 2026.0.0, Hazelcast **auto-detection is always disabled**: only the explicit mechanisms below (Kubernetes discovery, or multicast when enabled) are used. A deployment that silently relied on auto-detection — for instance a Docker network without multicast and without Kubernetes mode — no longer forms a cluster. Set `HAZELCAST_MULTICAST_ENABLED=false` for single-node or Docker Compose setups on a shared network, so that a node never tries to join the cluster of another `uxopian-ai`.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `hazelcast.cluster-name` | — | `uxopian-ai-cluster` | Hazelcast cluster name |
| `hazelcast.multicast.enabled` | `HAZELCAST_MULTICAST_ENABLED` | `true` | Multicast discovery. Only applies in local (non-Kubernetes) mode. |
| `hazelcast.kubernetes.enabled` | `HAZELCAST_KUBERNETES_ENABLED` | `false` | Enable Kubernetes service discovery |
| `hazelcast.kubernetes.service-dns` | `HAZELCAST_KUBERNETES_SERVICE_DNS` | `ai-standalone-headless` | Kubernetes headless service DNS name |
| `hazelcast.kubernetes.namespace` | `HAZELCAST_KUBERNETES_NAMESPACE` | `default` | Kubernetes namespace for discovery |

## File connector, review tasks and rendition

Properties of `application.yml` (or any file imported by it) for the file connectors, the human review task queue and the ARender relay.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `file-connector.filesystem.root` | `FILECONNECTOR_FILESYSTEM_ROOT` | (unset — connector off) | Root folder of the filesystem file connector. Files live under `<root>/<tenant>/`. Absolute paths, `..`, hidden segments, disallowed extensions and symbolic links that leave the root are refused. The application **fails to start** if the root is not a folder, or is not readable and writable by the application user. Without it, `persist: true` is refused with `422 FILE_STORAGE_UNAVAILABLE`. |
| `file-connector.filesystem.allowed-extensions` | `FILECONNECTOR_FILESYSTEM_ALLOWEDEXTENSIONS` | `pdf,png,jpg,jpeg,tif,tiff` | Extensions the filesystem connector accepts (comma-separated). |
| `task.reservation-seconds` | — | `900` | How long a reservation on a review [task](./rest_api.md#tasks--apiv1tasks) lasts. |
| `task.max-payload-bytes` | — | `262144` | Largest task payload (`413` beyond). |
| `rendition.base-url` | `RENDITION_BASE_URL` | (unset) | ARender base URL. `uxopian-ai` relays it at `<app>/rendition/` behind the same gateway authentication, so the review screen needs no direct browser access to ARender. |
| `file-connector.filesystem.rendition-root` | `FILECONNECTOR_FILESYSTEM_RENDITIONROOT` | (unset) | Since 2026.1.0. Folder where the ARender rendition broker mounts the same documents. Set, ARender reads `<rendition-root>/<tenant>/<path>` instead of receiving an upload, and uxopian-ai falls back to the upload when ARender refuses. See [Let ARender read the documents from a shared folder](../how_to/human_in_the_loop_review.md#let-arender-read-the-documents-from-a-shared-folder) |

With Helm, set `fileConnector.filesystem.existingClaim` (a PersistentVolumeClaim), `mountPath` (default `/data/documents`), `allowedExtensions` and `renditionRoot`: the chart mounts the claim and sets the environment variables. Without a claim nothing is mounted and `persist` stays disabled.

Since 2026.1.0, `rendition.base-url` is the default ARender: a gateway route can replace it for its requests with the `ARENDER_ENDPOINT` attribute, and `ws.url` (`FD_WS_URL`) with `FLOWERDOCS_ENDPOINT`. See [Per-client routes](../how_to/configure_gateway_routes.md#per-client-routes-host-and-attributes).

## Agentic plan engine

Properties of the [plan](../understanding/agentic_plans.md) engine, under `agentic.*`, since 2026.1.0. None is in the shipped `application.yml`: add the ones you change. As environment variables, write them in upper case without dashes, for example `AGENTIC_ROLE` or `AGENTIC_RUNVALIDITYMINUTES`.

| Key | Default | Description |
|---|---|---|
| `agentic.role` | `both` | `both`, `broker` (serves the API, runs no node) or `worker` (runs nodes, answers `404` on `/api/**`, runs no scheduled job). Every role uses the same image |
| `agentic.slots` | `1024` | Nodes a replica runs at once. Also caps its concurrent LLM calls |
| `agentic.pickup-interval-millis` | `2000` | How often a worker looks for nodes to run when no wake-up arrives |
| `agentic.node-reservation-millis` | `60000` | Lease a worker holds on a node before another may take it over |
| `agentic.node-timeout-seconds` | `900` | Longest time a node may run |
| `agentic.max-node-output-bytes` | `1048576` | Largest node output |
| `agentic.node-token-limit` | `1000000` | Input and output tokens an agent's tool loop may use |
| `agentic.run-validity-minutes` | `1440` | How long a run may last when its plan sets no validity. `0`: runs never expire |
| `agentic.fan-out-max-parallel-elements` | `32` | Elements of a fan-out run at once when the node sets no value |
| `agentic.conversation-wait-seconds` | `300` | How long a conversation waits for a plan it called as a tool |
| `agentic.signal-reconcile-interval-millis` | `30000` | How often a replica checks the signals it may have missed |
| `agentic.save-interval-millis` | `2` | Delay between two batches of node writes |
| `agentic.save-queue-capacity` | `50` | Node writes batched together |
| `agentic.finished-children-window-millis` | `20` | Window in which finished fan-out elements are counted together |
| `agentic.run-flags-ttl-millis` | `3000` | How long a replica trusts the run state it cached. `0` turns the cache and the wake-up hints off |
| `agentic.run-cache-size` | `500` | Runs kept in that cache |
| `agentic.ready-hints-enabled` | `true` | Wake workers through Hazelcast when a node becomes ready |

:::caution[Removed in 2026.1.0]
`agent.execution.reservation-millis`, `agent.execution.pickup-interval-millis` and `agent.execution.supervisor-enabled` are ignored. Use `agentic.node-reservation-millis` and `agentic.pickup-interval-millis`.
:::

The replicas of one deployment must form one Hazelcast cluster and run in the same time zone.

## code-sandbox

[Code modules](./rest_api.md#code-modules--apiv1admincode-modules) run JavaScript in a separate **uxopian-code-sandbox** service. The feature is opt-in: with no `code-sandbox.url`, the sandbox is off and no code tool is offered. The domains a module may reach are configured on the sandbox side (`code-sandbox.network.allowed-domains` there), not per module.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `code-sandbox.url` | `CODESANDBOX_URL` | (unset — sandbox off) | Base URL of uxopian-code-sandbox. |
| `code-sandbox.secret` | `CODESANDBOX_SECRET` | (unset) | Shared secret used to call the sandbox. |
| `code-sandbox.caller-name` | `CODESANDBOX_CALLERNAME` | `uxopian-ai` | Caller name presented to the sandbox. |
| `code-sandbox.capability-profile` | `CODESANDBOX_CAPABILITYPROFILE` | `uxoai` | Sandbox capability profile the code runs with. |
| `code-sandbox.max-active-sessions` | `CODESANDBOX_MAXACTIVESESSIONS` | `16` | Executions allowed at once; one more fails immediately, asking to try again later. |

The environment variable names follow Spring's relaxed binding of the property names; the shipped `application.yml` does not declare them.

## alfresco

Configuration for the Alfresco plugin. Since 2026.0.0-ft5, its tools are always registered when the JAR is present in `plugins/`; whether they're exposed to a given caller is controlled by that caller's [usage profile](../admin/managing_applications.md) tool/tag whitelist, not by `plugins.tools.enabled-tags`.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `alfresco.base-url` | `ALFRESCO_BASE_URL` | (empty) | Alfresco REST API v1 base URL. Required when the plugin is enabled. |
| `alfresco.legacy-base-url` | `ALFRESCO_LEGACY_BASE_URL` | (auto-derived) | Base URL for Alfresco legacy Web Script endpoints (`/alfresco/s/…`). Auto-derived from `base-url` when not set: if `base-url` contains `/alfresco-api`, it is replaced with `/alfresco`; if `base-url` ends with `/api`, the suffix becomes `/s`; otherwise `/s` is appended. Override only if the auto-derivation does not match your deployment layout. |
| `alfresco.cmm-enabled` | `ALFRESCO_CMM_ENABLED` | `false` | Enable Alfresco Custom Content Model lookup. When disabled, the LLM sees only the fallback `cm:*` system properties. |
| `alfresco.common-system-properties` | — | `cm:name`, `cm:title`, `cm:description`, `cm:created`, `cm:modified`, `cm:creator`, `cm:modifier` | List of system properties (name, label, description, indexable, allowed values) surfaced to the LLM when CMM is disabled. Override if your tenant uses a different default schema. |

Example:

```yaml
alfresco:
  base-url: ${ALFRESCO_BASE_URL:}
  # legacy-base-url is auto-derived from base-url — set only if the derivation is wrong
  # legacy-base-url: ${ALFRESCO_LEGACY_BASE_URL:}
  cmm-enabled: ${ALFRESCO_CMM_ENABLED:false}
  # common-system-properties: (defaults shipped with the plugin)
```

See [Integrate with Alfresco](../how_to/integrate_with_alfresco.mdx) for deployment steps.

## filenet

Configuration for the FileNet plugin. Since 2026.0.0-ft5, its tools are always registered when the JAR is present in `plugins/`; whether they're exposed to a given caller is controlled by that caller's [usage profile](../admin/managing_applications.md) tool/tag whitelist, not by `plugins.tools.enabled-tags`.

There is no object store setting: the object store is the tenant, resolved per request by the ICN plugin and carried in its JWT — see [How the tenant is resolved](../how_to/integrate_with_filenet.mdx#how-the-tenant-is-resolved).

| Key | Env variable | Default | Description |
|---|---|---|---|
| `filenet.ce-api-url` | — | (empty) | Content Engine Web Services (CEWS) endpoint, e.g. `http://<ce-host>:<port>/wsi/FNCEWS40MTOM/`. Required when the plugin is enabled. |
| `filenet.oidc-realm` | `FILENET_OIDC_REALM` | (empty) | Name of the OIDC/OAuth provider trust registered on the Content Platform Engine via ACCE. Every CE call is authenticated as the current caller (via `OpenTokenCredentials`), not a shared service account — see [Integrate with FileNet](../how_to/integrate_with_filenet.mdx#04-configure-oidc-trust-on-the-content-platform-engine). Required. |
| `filenet.common-system-properties` | — | `DocumentTitle`, `DateCreated`, `DateLastModified`, `Creator`, `LastModifier`, `MajorVersionNumber`, `MimeType` | List of properties (name, title, dataType, multiValued, allowedValues) surfaced to the LLM as the searchable/readable data model. Override if your object store uses a different default schema. |
| `filenet.writable-properties` | — | (empty) | List of properties (same structure as above) intended to be writable by the LLM. Configured but **not yet wired to a callable tool** — there is currently no LLM-callable way to update a FileNet document property. |

Example:

```yaml
filenet:
  ce-api-url: ${FILENET_CE_API_URL:}
  oidc-realm: ${FILENET_OIDC_REALM:}
  # common-system-properties: (defaults shipped with the plugin)
  # writable-properties:
  #   - name: DocumentTitle
  #     title: Document Title
  #     dataType: "xs:string"
  #     multiValued: false
```

The IBM Content Engine Java API dependencies (`com.filenet:jace`, `com.filenet:p8cel10n`) required to build this plugin are proprietary and not on Maven Central: they are resolved from the Uxopian Maven repository, available on request through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59).

See [Integrate with FileNet](../how_to/integrate_with_filenet.mdx) for deployment steps, including the ICN plugin and the gateway's `FileNetProvider` JWT settings.

## mcp-server.yml

MCP (Model Context Protocol) boot-time configuration. Starting with 2026.0.0-ft3, MCP connections are typically managed through the admin UI ([Managing MCP servers](../admin/managing_mcp_servers.md)) rather than this file; the shipped `mcp-server.yml` is commented out.

```yaml
# mcp:
#   client:
#     name: uxopian-ai-mcp-server
#     log-requests: true
#   sse:
#     url: ${MCP_SSE_URL:http://localhost:8081/uxopian/ai/sse}
```

| Key | Env variable | Description |
|---|---|---|
| `mcp.sse.url` | `MCP_SSE_URL` | Legacy boot-time MCP SSE endpoint URL. Prefer the admin UI for runtime management. |
| `mcp.client.name` | — | MCP client name presented to the server. |

## script-scan.yml

Configuration for the LLM-based security scan applied to admin-managed scripts (see [Managing scripts](../admin/managing_scripts.md)). Added in 2026.0.0-ft4. The file is imported optionally, so its absence is non-fatal; without a configured provider, scripts can still be created, edited, and force-published, but the **Scan & publish** action is unavailable.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `script.scan.llm-provider-id` | `SCRIPT_SCAN_LLM_PROVIDER` | (empty) | ID of a configured LLM provider used to run the scan. Required to enable scanning. |
| `script.scan.llm-model` | `SCRIPT_SCAN_LLM_MODEL` | (empty) | Model used for the scan; falls back to the provider's default model when blank. |
| `script.scan.prompt` | — | (built-in) | The security-review prompt sent to the model. Override to customize the scan policy. |

Example:

```yaml
script:
  scan:
    llm-provider-id: ${SCRIPT_SCAN_LLM_PROVIDER:}
    llm-model: ${SCRIPT_SCAN_LLM_MODEL:}
    # prompt: (built-in security-review prompt; override to customize)
```

## gateway-application.yaml

Gateway (uxopian-gateway) configuration.

| Key | Description |
|---|---|
| `server.port` | Gateway listening port (default: `8085`) |
| `app.gateway.provider-header` | Header carrying the provider ID for multi-provider setups |
| `app.routes[].id` | Route identifier (used in logs) |
| `app.routes[].uri` | Backend service URI (e.g., `http://uxopian-ai:8080`) |
| `app.routes[].path` | Ant path pattern — incoming requests must match this to activate the route |
| `app.routes[].prefix` | Base prefix prepended to all security rule paths for matching against incoming requests |
| `app.routes[].rewritePath` | Comma-separated `regex, replacement` — rewrites the request path **before** forwarding to the backend. Uses Java named capture groups (`(?<name>...)`), referenced as `$\{name}` in the replacement. |
| `app.routes[].provider` | AuthProvider bean name — either a built-in singleton (`DevProvider`, `FlowerDocsProvider`, `Fast2Provider`, `AlfrescoProvider`, `FileNetProvider`) or a name declared under `app.providers` below |
| `app.routes[].host` | Since gateway 2026.1.0. Pattern of the request's `Host` header (`.` separated, `*.example.com`). Empty: any host |
| `app.routes[].attributes` | Since gateway 2026.1.0. Flat map of strings signed into the `X-Gateway-Auth` assertion (claim `attrs`). uxopian-ai reads `FLOWERDOCS_ENDPOINT` and `ARENDER_ENDPOINT`. At most 16 entries, keys up to 64 characters, values up to 512; checked at startup |
| `app.routes[].login-url` | Since gateway 2026.1.0. Where a browser that is not authenticated is sent (`302`). API calls still get `401` |
| `app.routes[].login-redirect-param` | Since gateway 2026.1.0. Query parameter of `login-url` that receives the path to come back to |
| `app.routes[].security[].path` | Path pattern for security rule (relative — combined with `prefix` at startup) |
| `app.routes[].security[].public` | If `true`, no authentication required for this path |
| `app.routes[].security[].roles` | List of required roles for this path |

YAML anchors (`&ANCHOR` / `*alias`) can be used to share URI and security rule definitions across multiple routes. Define anchors at the root level (before `app:`).

See [Configure gateway routes](../how_to/configure_gateway_routes.md) for a step-by-step guide to deriving `path`, `prefix`, and `rewritePath` values, debug logging instructions, and a full FlowerDocs example.

#### The gateway's own endpoints (`app.security`)

`app.routes[].security[]` rules only apply within their own route's path — they never cover paths the gateway serves itself (`/actuator/**`, and nothing else, since routes are the only other traffic). A top-level `app.security` list configures those gateway-owned paths:

| Key | Description |
|---|---|
| `app.security[].path` | Path pattern, matched as-is (no route `prefix` involved) |
| `app.security[].public` | If `true`, no authentication required |
| `app.security[].roles` | List of required roles |

Without this, `/actuator/health` falls through to "authenticated" by default — which 401s the Kubernetes liveness/readiness probe and crash-loops the pod. The shipped `application.yml` sets:

```yaml
app:
  security:
    - path: "/actuator/health"
      public: true
    - path: "/actuator/**"
      roles: ["ADMIN"]
```

#### Named provider instances (`app.providers`)

Since 2026.0.0-ft5, a provider type that ships an `AuthProviderFactory` (currently `Fast2Provider`, `AlfrescoProvider`, and `FileNetProvider`) can be instantiated **more than once**, under an operator-chosen name — for example, to serve two separate FileNet tenants from one gateway. Omitting `app.providers` entirely keeps the previous single-instance-per-type behavior; this is purely additive.

| Key | Description |
|---|---|
| `app.providers.<name>.type` | One of the provider types above that supports named instances |
| `app.providers.<name>.config.*` | Arbitrary key/value configuration passed to that provider type's factory (same keys as the type's own dedicated config block) |

Config keys mirror each provider's own dedicated block, kebab-cased: `public-key` / `issuer` / `tenant-id` / `clock-skew-seconds` for `FileNetProvider`, `share-url` / `tenant-id` / `cache-ttl-minutes` for `AlfrescoProvider`, `public-key-url` / `tenant-id` for `Fast2Provider` (since gateway 2026.1.0 and 2026.0.1, the Fast2 tenant comes from the `tenantId` claim of the token, and `tenant-id` is only used for tokens without it). These are the **gateway's** JWT-validation settings — not to be confused with `uxopian-ai`'s own FileNet connector settings (`filenet.ce-api-url`, `filenet.oidc-realm`, configured on the `ai-standalone` side, see [Integrate with FileNet](../how_to/integrate_with_filenet.mdx#03-configure-the-filenet-connection)).

```yaml
app:
  providers:
    filenet-tenant-a:
      type: FileNetProvider
      config:
        public-key: /path/to/tenant-a-icn-plugin-public-key.pem
        issuer: icn-plugin
        tenant-id: tenant-a-fallback
    filenet-tenant-b:
      type: FileNetProvider
      config:
        public-key: /path/to/tenant-b-icn-plugin-public-key.pem
        issuer: icn-plugin
        tenant-id: tenant-b-fallback
  routes:
    - id: filenet-a
      provider: filenet-tenant-a
      # ...
    - id: filenet-b
      provider: filenet-tenant-b
      # ...
```

The instance name must not collide with a built-in provider bean name. Failing to declare `type`, referencing a type with no `AuthProviderFactory`, or a factory error at startup all fail fast with a clear message.

#### CORS (`app.cors`)

Since 2026.0.0-ft5, cross-origin access is controlled by the gateway itself.

| Key | Description |
|---|---|
| `app.cors.allowed-origins` | List of allowed origins for cross-origin requests. Empty (the default) allows none — set this explicitly if a browser client on a different origin must reach the gateway. |

#### Gateway-signed internal auth (`internal-auth.jwt`)

Since 2026.0.0-ft5, the gateway can sign every proxied request so uxopian-ai no longer has to trust bare `X-User-*` headers from whatever reaches it — see [uxopian-ai's `internal-auth.jwt.secret`](#gateway-signed-request-authentication), which must match exactly.

| Key | Env variable | Default | Description |
|---|---|---|---|
| `internal-auth.jwt.secret` | `INTERNAL_AUTH_JWT_SECRET` | (empty) | HS256 shared secret, **at least 32 bytes**. **Required in practice**: `uxopian-ai` will not start without its own copy, and it refuses every request that does not carry an assertion signed with it. The gateway itself starts when it is unset, without any warning, but then signs nothing, so every forwarded request ends in `401`. Set the same value on both services. |
| `internal-auth.jwt.issuer` | `INTERNAL_AUTH_JWT_ISSUER` | `uxopian-gateway-internal` | `iss` claim stamped on the issued assertion. |
| `internal-auth.jwt.ttl-seconds` | `INTERNAL_AUTH_JWT_TTL_SECONDS` | `30` | Assertion lifetime. |

Public paths get signed too, not just authenticated ones: any request the gateway forwards for a path marked `public` in `app.security`/`app.routes[].security[]` still carries a signed `X-Gateway-Auth` assertion when a secret is configured — an anonymous one (no `sub`/`tenantId`, just the `provider` claim). Any `X-Gateway-Auth` the client itself supplied is stripped and replaced first, never appended to.

## Related pages

- [Environment variables reference](./environment_variables.md)
- [Multi-tenancy](../understanding/multi_tenancy.md)
- [LLM providers](../understanding/llm_providers.md)
- [Prompts and templating](../understanding/prompts_and_templating.md)
- [Managing LLM providers in the admin UI](../admin/managing_llm_providers.md)
- [Managing prompts in the admin UI](../admin/managing_prompts.md)
- [Monitoring statistics](../admin/monitoring_statistics.md)
