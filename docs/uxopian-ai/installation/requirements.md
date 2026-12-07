---
title: Requirements
sidebar_label: Requirements
sidebar_position: 1
last_update:
  date: '2026-03-26T16:37:56.929Z'
  author: CI/CD Bot
content_hash: ccefa8dced17f9bdfa24ac1bed5cd8f2bae038558300f774cc600797f57dfe85
---

Uxopian AI consists of two services: **uxopian-ai** (the AI backend) and **uxopian-gateway** (the routing and authentication layer). Both must be deployed and reachable from each other.

```mermaid
flowchart TD
    A[Check infrastructure capacity] --> B[Obtain registry credentials]
    B --> C[Prepare OpenSearch 3.6.0]
    C --> D[Obtain LLM provider API key]
    D --> E{Choose deployment model}
    E -->|Container runtime available| F[Kubernetes or Docker Compose]
    E -->|No container runtime| G[Bare JAR on Java 21+]
```

*Figure: Prerequisite checklist before choosing a deployment model.*

## Infrastructure

| Component | Minimum | Notes |
|---|---|---|
| uxopian-ai | 512 Mi RAM, 0.5 CPU | JVM heap: `-Xmx768m -Xms512m` |
| uxopian-gateway | 256 Mi RAM | JVM heap: `-Xmx256m -Xms256m` |
| OpenSearch | 1 Gi RAM (single node) | Version `3.6.0` required |
| Java | 21 or later | Required for bare JAR deployment only. Container images ship their own Temurin 25 runtime. |

For multi-replica deployments, both services use Hazelcast for session state distribution. See [Kubernetes deployment](./kubernetes.mdx) for cluster configuration.

## Java runtime

Both services are compiled for Java 21 bytecode, which is the **minimum** supported runtime, not a pinned version. Any later JDK runs them.

| Deployment model | Java on the host | Runtime actually used |
|---|---|---|
| Kubernetes / Docker Compose | Not required | Temurin 25 (LTS), embedded in the container images |
| Bare archive | Required, 21 or later | The JDK installed on the host |

On Java 24 and later, start the JARs with `--enable-native-access=ALL-UNNAMED`. Without it the JVM emits restricted native access warnings for the dependencies that call native code. The container images already apply this flag. See [Bare archive](./java.md).

## OpenSearch

OpenSearch `3.6.0` is the supported version. uxopian-ai connects to OpenSearch on port `9200` by default. The index is created automatically on first startup.

For production, allocate at least 1 Gi heap to OpenSearch and configure persistent volumes for the data directory.

## Optional components

| Component | Needed for |
|---|---|
| ARender (rendition broker) | Rendering documents in the [human review screen](../how_to/human_in_the_loop_review.md), reading non-PDF files with the document tools, OCR |
| uxopian-code-sandbox | Running [code modules](../how_to/code_modules.md). Without it the feature is off |
| A writable shared folder | The filesystem file connector and request attachments kept with `persist` |
| FlowerDocs 2026 | The [FlowerDocs integration](../how_to/integrate_with_flowerdocs.mdx). Earlier FlowerDocs versions proxy through Zuul, which buffers streamed answers until they time out |

## Image registry access

Container images are distributed through one registry:

| Registry | Access | Images |
|---|---|---|
| `docker.uxopian.com/release` | Access token, requested through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59); see [Registry access](../getting_started/registry_access.md) | `uxopian-ai`, `uxopian-gateway`, FlowerDocs and ARender images |

For Kubernetes deployments, create an image pull secret named `regcred` pointing to the registry you use. See [Kubernetes deployment](./kubernetes.mdx).

## LLM provider

At least one LLM provider API key (or a reachable local model server, such as Ollama) is required. Supported providers: OpenAI, Anthropic, Azure OpenAI, AWS Bedrock, Google Gemini, Mistral AI, HuggingFace, Ollama and NuExtract — see [LLM providers](../understanding/llm_providers.md), the reference list. The provider and model are configured at runtime — no rebuild is needed to switch.

## Network

- uxopian-gateway must be reachable from user browsers on its configured port (default `8085`).
- uxopian-ai must be reachable from uxopian-gateway (internal network, not exposed externally).
- uxopian-ai must be able to reach OpenSearch and any external service used by plugins (ARender DSB, FlowerDocs core).
