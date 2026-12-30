---
title: Bare archive
sidebar_label: Bare archive
sidebar_position: 4
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
content_hash: f84d501253ae2b7d3bc65001e392edb7db3dcfb659dc88ba31eb9f468fdc6913
---

Running uxopian-ai and uxopian-gateway without Docker or Kubernetes, from their complete package ZIPs. Suitable for environments where a container runtime is not available.

```mermaid
flowchart TD
    A[Download uxopian-ai ZIP] --> B[Extract and configure config/]
    C[Download uxopian-gateway ZIP] --> D[Adapt the shipped application.yml]
    B --> E[Edit config/ YAML files]
    E --> F[Start uxopian-ai<br/>java -jar ai-standalone-&lt;version&gt;.jar]
    D --> G[Start uxopian-gateway<br/>java -jar bff-standalone-&lt;version&gt;.jar]
    F --> H[Verify /actuator/health]
    G --> H
```

*Figure: Bare archive deployment steps for both services.*

## Prerequisites

- Java 21 or later (Java 25 recommended — it is the runtime embedded in the official container images)
- OpenSearch `3.6.0` reachable on the host network
- LLM provider API key
- The uxopian-ai and uxopian-gateway package ZIPs below, available on request through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59)

## uxopian-ai

### Package contents

Releases publish a self-contained ZIP named `ai-standalone-<version>-complete-package.zip`:

```text
ai-standalone-2026.1.0/
  ai-standalone-2026.1.0.jar   ← Spring Boot fat JAR
  application.yaml                  ← Spring config (imports ./config/* files)
  config/
    application.yml
    llm-clients-config.yml          ← LLM provider and model configuration
    llm-clients-config.yml.example
    prompts.yml
    opensearch.yml
    metrics.yml
    hazelcast.yml
    mcp-server.yml
  plugins/
    flowerdocs-2026.1.0.jar     ← FlowerDocs integration
    alfresco-2026.1.0.jar       ← Alfresco integration
    filenet-2026.1.0.jar        ← FileNet integration
    arender-2026.1.0.jar        ← ARender integration
    files-2026.1.0.jar          ← File tools
    interaction-2026.1.0.jar    ← Interactive choices tools
    common-2026.1.0.jar         ← Shared tools (text chunking, etc.)
  llm-clients/
    llm-clients-2026.1.0.jar
```

The `plugins/` directory is scanned at runtime by `IntegrationLoader`. Only the JARs present at startup are activated. Remove plugin JARs for integrations you do not use.

:::tip[Download]
`ai-standalone-2026.1.0-complete-package.zip`: available on request through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59).
:::

### Configure LLM provider

Edit `config/llm-clients-config.yml`. At minimum, set the default provider and model, and provide the API key reference:

```yaml
llm:
  default:
    provider: openai
    model: gpt-4.1
    base-prompt: basePrompt
  context: 10

openai:
  api-key: sk-your-key
  model-name: gpt-4.1
  timeout: 120s
```

### Configure YAML files

Edit the files in `config/` directly — `.env` files are not supported in bare archive deployments.

**`config/opensearch.yml`** — OpenSearch connection:

```yaml
opensearch:
  host: localhost
  port: 9200
  scheme: http
```

**`config/application.yml`** — application URL and context path:

```yaml
app:
  base-url: https://your-domain.example.com

server:
  servlet:
    context-path: /gui/gateway/uxopian-ai
  port: 8080
```

### Set the internal authentication secret

`INTERNAL_AUTH_JWT_SECRET` is required, in every profile: ai-standalone refuses to start without it. Set the same value, 32 bytes or more, on the gateway, which signs the `X-Gateway-Auth` assertion that ai-standalone verifies.

```bash
export INTERNAL_AUTH_JWT_SECRET="$(openssl rand -base64 48)"
```

### Set your own encryption key

Stored LLM provider secrets, and the user token kept with a running plan, are encrypted with `APP_SECURITY_SECRET_KEY` (Base64 of 16, 24 or 32 bytes). **Set your own before the first start.** The service starts without it, but then encrypts with a built-in key that is public, and logs a warning:

```bash
export APP_SECURITY_SECRET_KEY="$(openssl rand -base64 32)"
```

Generate the key once, keep it, and set the same value at every start: another key cannot read what this one encrypted.

:::warning[Installation that already ran without its own key]
Its stored secrets are encrypted with the built-in key: with only a new key, the service cannot read them. Ask Uxopian support for the former key and set it as `APP_SECURITY_PREVIOUS_SECRET_KEY` at the same time as your own. It is only read: each secret is encrypted again with your key on its next save.
:::

### Optional features

| Feature | Setting |
|---|---|
| Filesystem connector, `persist` attachments | `FILECONNECTOR_FILESYSTEM_ROOT`, a folder the application user can read and write. The service stops at startup otherwise. `FILECONNECTOR_FILESYSTEM_ALLOWEDEXTENSIONS` narrows the default `pdf,png,jpg,jpeg,tif,tiff` |
| Review screen, rendition | `RENDITION_BASE_URL`, the ARender service. uxopian-ai relays `/rendition/` to it |
| [Code modules](../how_to/code_modules.md) | `code-sandbox.url` and `code-sandbox.secret` (environment `CODESANDBOX_URL`, `CODESANDBOX_SECRET`) |
| Single node, no multicast on the network | `HAZELCAST_MULTICAST_ENABLED=false` |

### Start

From the extraction directory:

```bash
java --enable-native-access=ALL-UNNAMED -Xmx768m -Xms512m -jar ai-standalone-2026.1.0.jar
```

The service starts on port `8080` by default. Override with `UXOPIAN_AI_PORT`.

On Temurin 25, add `-XX:-UseBASE64Intrinsics` to the command (CVE-2026-114938, an out-of-bounds write in the Base64 decoding intrinsic, with no fixed Temurin build at the time of 2026.1.0), as the Docker images do. Do the same for the gateway.

When upgrading from 2026.0.0, the upgrade is in place: see [Upgrading from 2026.0.0](./kubernetes.mdx#upgrading-from-202600) for the few points to check. When upgrading from 2026.0.0-ft5, follow [Upgrading from 2026.0.0-ft5](./kubernetes.mdx#upgrading-from-202600-ft5) for what to do with your data: no automatic migration is provided, so your data must be transferred.

---

## uxopian-gateway

### Package contents

The gateway ZIP named `standalone-<version>-complete-package.zip` extracts into a versioned root directory containing the JAR, a starter `application.yml`, and its authentication provider plugins:

```
uxopian-gateway-<version>/
  bff-standalone-<version>.jar       ← Spring Boot fat JAR
  application.yml                    ← Starter config: security defaults, sample routes for
                                        every backend (FlowerDocs, Alfresco, FileNet) — trim
                                        it down to the routes you actually need
  provider/
    flowerdocs-provider.jar           ← FlowerDocs JWT auth provider
    fast2-provider.jar                ← Fast2 JWT auth provider
    alfresco-provider.jar             ← Alfresco JWT auth provider
    filenet-provider.jar              ← FileNet ICN-signed JWT auth provider
    development-provider.jar          ← Dev mock provider (no real auth)
```

Providers are scanned from the `provider/` directory at runtime by `AuthProviderLoader`. Remove provider JARs that are not needed.

:::tip[Download]
`standalone-2026.1.0-complete-package.zip`: available on request through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59).
:::

### Configure routes

The shipped `application.yml` already declares one route per backend integration (FlowerDocs, Alfresco, FileNet), each with matching HTTP and WebSocket entries and the standard security rules pre-filled. Delete the routes for backends you don't use and adjust `uri` to your uxopian-ai host — the shipped file points at `http://ai-standalone-service:8080` (a Kubernetes-style hostname), which won't resolve on a bare-metal host:

```yaml
app:
  routes:
    - id: uxopian-ai
      uri: http://localhost:8080
      prefix: /gui/gateway/uxopian-ai/
      path: /gui/gateway/uxopian-ai/**
      provider: FlowerDocsProvider
      security:
        - path: /.well-known/**
          public: true
        - path: /assets/**
          public: true
        - path: /actuator/health
          public: true
        - path: /prompt/**
          roles: ["ADMIN"]
        - path: /goal/**
          roles: ["ADMIN"]
        - path: /prompt-statistics
          roles: ["ADMIN"]
    - id: uxopian-ai-ws
      uri: ws://localhost:8080
      path: /gui/gateway/uxopian-ai/ws/**
      prefix: /gui/gateway/uxopian-ai/ws/
      security:
        - path: /**
          public: true
server:
  port: 8085
```

For other authentication providers, replace `FlowerDocsProvider` with the appropriate provider name. See [Authentication and gateway](../understanding/authentication.md) and, if you need to serve several tenants of the same provider type, [Configuration reference — named provider instances](../reference/configuration.md#named-provider-instances-appproviders).

### Start

Export the same `INTERNAL_AUTH_JWT_SECRET` as ai-standalone in the gateway's environment first.

```bash
java --enable-native-access=ALL-UNNAMED -Xmx256m -Xms256m \
  -jar bff-standalone-<version>.jar \
  --spring.config.location=./application.yml
```

---

## Configuration reference (uxopian-ai)

| Setting | YAML property | File |
|---|---|---|
| OpenSearch hostname | `opensearch.host` | `config/opensearch.yml` |
| OpenSearch port | `opensearch.port` | `config/opensearch.yml` |
| Public URL | `app.base-url` | `config/application.yml` |
| Context path | `server.servlet.context-path` | `config/application.yml` |
| HTTP port | `server.port` | `config/application.yml` |
| Default LLM provider | `llm.default.provider` | `config/llm-clients-config.yml` |
| Default model | `llm.default.model` | `config/llm-clients-config.yml` |
| Default prompt | `llm.default.base-prompt` | `config/llm-clients-config.yml` |
| Conversation context size | `llm.context.size` (environment `LLM_CONTEXT_SIZE`) | `config/llm-clients-config.yml` (the shipped `llm.context` line is not read; use the environment variable) |
| OpenAI API key | `openai.api-key` | `config/llm-clients-config.yml` |
| Anthropic API key | `anthropic.api-key` | `config/llm-clients-config.yml` |
| Google Gemini API key | `gemini.api-key` | `config/llm-clients-config.yml` |
| Azure OpenAI API key | `azure.openai.api-key` | `config/llm-clients-config.yml` |
| Plugins directory path | `PLUGINS_ROOT_PATH` env var | system environment |

## Verify

```bash
curl http://localhost:8085/gui/gateway/uxopian-ai/actuator/health
```

Expected:

```json
{"status":"UP"}
```
