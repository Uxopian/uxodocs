---
title: Uxopian AI overview
sidebar_label: Overview
sidebar_position: 0
last_update:
  date: '2026-03-26T16:37:56.929Z'
  author: CI/CD Bot
content_hash: 4cfc0a0d29a234bc1ab7bc8954fa296ddc8d8dc60ca563d59ce3e623f3a2c188
---

Uxopian AI is a framework for embedding AI assistants inside legacy enterprise applications. It is designed for content management and document-centric systems. It does not replace the host application. It adds a conversational interface, connects to multiple LLM providers, and exposes tools the LLM can call to operate on enterprise data.

## Who this documentation is for

| Audience | Entry point |
|---|---|
| System administrator deploying the stack | [Quickstart with Docker Compose](./quickstart.mdx) |
| Integration developer embedding the chat UI | [Embed in a web application](../how_to/embed_in_web_application.md) |
| Integration developer embedding the context-aware panel | [Embed Quick Prompt](../how_to/embed_quick_prompt.mdx) |
| Solution architect evaluating the system | [System architecture](../understanding/architecture.md) |
| ARender integrator | [Integrate with ARender](../how_to/integrate_with_arender.mdx) |
| Alfresco integrator | [Integrate with Alfresco](../how_to/integrate_with_alfresco.mdx) |
| FlowerDocs integrator | [Integrate with FlowerDocs](../how_to/integrate_with_flowerdocs.mdx) |
| Prompt or assistant developer | [Prompts and templating](../understanding/prompts_and_templating.md) |
| Gateway / route configuration | [Configure gateway routes](../how_to/configure_gateway_routes.md) |

## Choose your installation mode

For a **test or evaluation environment, use Docker Compose**: it is the path the quickstarts follow, and it starts OpenSearch, uxopian-ai and uxopian-gateway with one command. Use the bare archive only on hosts that have no container runtime.

| Mode | Use it when | What you need to download | Start here |
|---|---|---|---|
| **Docker Compose** (recommended default) | Test, evaluation or single-host deployment, with Docker available | An example package from [Downloads](./downloads.mdx), and the container images from a registry | [Quickstart with Docker Compose](./quickstart.mdx), then [Docker Compose](../installation/docker.md) for a real authentication provider |
| **Kubernetes (Helm)** | Production cluster, several replicas | The Helm charts, and the container images from a registry | [Kubernetes (Helm)](../installation/kubernetes.mdx) |
| **Bare archive** (Java ZIP) | Only when the host has no container runtime | The uxopian-ai and uxopian-gateway package ZIPs, available on request (see [Downloads](./downloads.mdx#bare-archive-packages)) | [Bare archive](../installation/java.md) |

Container images for Uxopian AI, FlowerDocs and ARender come from one registry, `docker.uxopian.com/release`, with an access token requested through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59). The bare-archive ZIPs are available on request through the same portal. See [Registry access](./registry_access.md), and check [Requirements](../installation/requirements.md) before you start.

## System components

```mermaid
graph TD
    Browser["Browser / Host App"]
    GW["uxopian-gateway<br/>(Spring Cloud Gateway)"]
    AI["uxopian-ai<br/>(Spring Boot)"]
    OS["OpenSearch 3.x"]
    HZ["Hazelcast 5.x<br/>(session cache)"]
    LLM["LLM Provider<br/>(external)"]
    Plugins["Plugins dir<br/>integration JARs"]

    Browser -->|"HTTPS"| GW
    GW -->|"Forwards authenticated requests"| AI
    GW --- HZ
    AI -->|"Reads/writes data"| OS
    AI -->|"Calls model API"| LLM
    AI -->|"Loads at startup"| Plugins
```

*Figure: High-level component topology.*

### uxopian-ai

The primary application. Java 21, Spring Boot (reactive WebFlux stack). Handles all business logic: conversations, requests, prompt rendering, tool execution, LLM calls, and the REST/WebSocket API.

### uxopian-gateway

Spring Cloud Gateway acting as a reverse proxy. The only public entry point. Authenticates every request using a configurable `AuthProvider` and forwards identity headers to uxopian-ai. uxopian-ai must never be exposed directly to browsers.

### OpenSearch

Primary persistence store. Stores conversations, requests, prompts, LLM provider configurations, and usage metrics. All data is tenant-scoped.

### Hazelcast

Distributed in-memory cache used by the gateway for session token caching. Configured via `hazelcast.yml`.

## Supported LLM providers

Nine providers are supported out of the box:

| Provider | Key identifier |
|---|---|
| OpenAI | `openai` |
| Anthropic | `anthropic` |
| Azure OpenAI | `azure-openai` |
| AWS Bedrock | `bedrock` |
| Google Gemini | `gemini` |
| Mistral AI | `mistral-ai` |
| HuggingFace | `huggingface` |
| Ollama | `ollama` |
| NuExtract (document extraction, no streaming) | `nu-extract` |

See [LLM providers](../understanding/llm_providers.md) for configuration details.

## Integration paths

Three integration paths are available:

- **Generic web application**: load the JavaScript and CSS bundles from the gateway's `/api/web-components/chat/script` and `/api/web-components/chat/style` endpoints, call `window.createChat()`. See [Embed in a web application](../how_to/embed_in_web_application.md).
- **Quick Prompt context-aware panel**: embed the [Quick Prompt](../understanding/quick_prompt.md) panel, which follows the user's navigation and offers context-relevant prompts. See [Embed Quick Prompt](../how_to/embed_quick_prompt.mdx).
- **ARender document viewer**: adds an AI menu to the ARender top panel. Documents are accessed via the ARender DSB API. See [Integrate with ARender](../how_to/integrate_with_arender.mdx).
- **FlowerDocs ECM**: embeds the chat panel via FlowerDocs scope files. Uses `FlowerDocsProvider` in the gateway. See [Integrate with FlowerDocs](../how_to/integrate_with_flowerdocs.mdx).

## Extension mechanisms

- **Custom tool plugins**: write a `@ToolService` class, package as a shaded JAR, drop in `plugins/`. The LLM can then call those methods as tools.
- **Custom ServiceHelpers**: write a `@HelperService` class, expose it as a named expression object in Thymeleaf prompt templates.
- **Custom auth providers**: implement the `AuthProvider` interface in the gateway to support any identity system.
- **Prompt customization**: define global prompts in `prompts.yml`, or manage them live via the Admin API.

## Key concepts

| Concept | Description |
|---|---|
| Tenant | Primary isolation unit. All data is scoped to a tenant ID. |
| Conversation | A chat session. Contains a sequence of Requests. |
| Request | A single LLM round-trip: inputs, rendered prompt, response, token usage. |
| Prompt | A named Thymeleaf template defining a role and content, versioned with a draft → publish lifecycle. |
| Script | Admin-managed front-end JavaScript, security-scanned and served to authenticated users. |
| Plugin | A shaded JAR in `plugins/` loaded at startup by `IntegrationLoader`. |

## Next steps

1. Follow [Quickstart with Docker Compose](./quickstart.mdx) to run a local stack.
2. Read [System architecture](../understanding/architecture.md) for the full component diagram and request flow.
3. Read [Authentication and gateway](../understanding/authentication.md) before any deployment.
