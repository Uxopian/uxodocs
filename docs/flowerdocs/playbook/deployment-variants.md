---
title: Deployment Variants
sidebar_label: Deployment Variants
sidebar_position: 1
description: Where and how to run FlowerDocs, from a single evaluation machine to a managed platform, and how one platform serves many scopes.
---

# Deployment Variants

:::tip[TL;DR]
- **On-premise JARs:** one machine per component, run as `systemd` services. Run by the customer's IT team, or by the integrator for them.
- **Docker Compose on one machine:** for development and evaluation only, not for production; the fastest way to try FlowerDocs. Run by the customer's IT team or the integrator.
- **Kubernetes:** FlowerDocs, ARender and Uxopian AI each deploy with a Helm chart; OpenSearch and Redis stay outside the cluster. Run by the customer's IT team or the integrator.
- **Your own cloud account:** Option 1 or Option 3 in your AWS, Azure or Google Cloud tenant, self-managed by your team or the integrator.
- **FlowerSaaS:** a managed platform run by an infrastructure / SaaS operator (a Uxopian partner or the integrator), with Uxopian supplying the software and support.
- **Multi-tenancy:** one platform and one OpenSearch serve many scopes; each scope gets its own indexes, data model and directory configuration.
:::

<div align="center">
<img src="/img/flowerdocs-playbook/deployment-cover.png" alt="The five FlowerDocs deployment options side by side: on-premise JARs, Docker Compose, Kubernetes, your own cloud account and FlowerSaaS, with who operates each one" width="820" />
</div>

Decide how FlowerDocs will run before you design the first scope. The choice drives who operates the platform, how upgrades happen, and how many customers or business units one installation can serve. FlowerDocs runs in five deployment shapes. This article walks through each one, then explains the multi-tenancy model that matters most to teams evaluating FlowerDocs and to integrators planning deployments for several customers.

Every shape runs the same building blocks (see [Before getting started](/docs/flowerdocs/install/getting-started)):

- **FlowerDocs Core**, the ECM engine and its REST services
- **FlowerDocs GUI**, the web interface
- **ARender HMI** and the **ARender Rendition Server**, for document viewing
- **OpenSearch** ({{osVersion}}) for metadata and search, **Redis** ({{redisVersion}}) for caches and the asynchronous processing queue
- A **content store** for the files themselves: a file system (local or NFS) or Amazon S3
- An **LDAP directory** for users and groups

What changes from one shape to the next is who runs these components, and where. The diagrams below use four actors: **customer users** (business users working in the FlowerDocs GUI), the **integrator** (the team that installs and configures FlowerDocs), **Uxopian** (the vendor, which supplies the software and support) and the **infrastructure / SaaS operator** (whoever runs the machines: the customer's IT team when the customer hosts the platform itself, or a Uxopian partner or the integrator).

## Option 1: On-premise with executable JARs

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-on-premise-jars.png" alt="Option 1: FlowerDocs GUI, FlowerDocs Core, ARender HMI and ARender Rendition on separate machines inside the enterprise network, with OpenSearch, Redis, the LDAP directory and the content store; customer users reach the GUI, the integrator administers Core, Uxopian supplies the JARs, and the customer IT team or the integrator operates the machines" style={{width:'100%',height:'auto',display:'block'}} />
</div>

FlowerDocs GUI, FlowerDocs Core and ARender HMI ship as executable JARs (`flower-docs-gui-webapp`, `flower-docs-core-webapp`, `arondor-arender-hmi-spring-boot`), each configured by a properties file in its own directory. They are installed as Linux `systemd` services, the only service model that is tested and supported. The supported and qualified operating system is Amazon Linux 2023; other Linux distributions work if they can install the required JDK ({{javaVersion}} LTS).

The [prerequisites](/docs/flowerdocs/install/prerequisites#sizing) state that FlowerDocs GUI, FlowerDocs Core and ARender HMI must be installed on **separate machines**, and recommend isolating ARender Rendition, Redis and OpenSearch on their own machines as well. A production layout is therefore a set of machines, one per component, rather than one large machine.

This is the shape for teams that do not run containers, or that work in restricted networks where pulling images from a registry is not an option. Every file comes from the [Uxopian download portal](https://downloads.uxopian.com) and can be checked against its `.sha256` file before it is copied inside the perimeter. The cost is operational: your IT team, or the integrator for you, installs, patches and upgrades each JVM and each third-party component.

See [Installation process](/docs/flowerdocs/install/install-process) and [Launch](/docs/flowerdocs/install/start).

## Option 2: Docker Compose on one machine (development and evaluation only)

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-docker-compose.png" alt="Option 2, for development and evaluation only: one machine running the flowerdocs-stack.yml containers (FlowerDocs GUI on port 8080, FlowerDocs Core on port 8081, ARender HMI, OpenSearch, Redis, OpenLDAP and the one-shot CLM) on the flowerdocs-net network, the arender-stack.yml ARender Rendition container, and an optional Uxopian AI stack joining flowerdocs-net; images are pulled from docker.uxopian.com/release" style={{width:'100%',height:'auto',display:'block'}} />
</div>

:::caution[Development and testing only]
Docker Compose is for development, testing and evaluation only. It is not supported for production. For production, use [on-premise JARs on machines](#option-1-on-premise-with-executable-jars), [Kubernetes with the Helm charts](#option-3-kubernetes), [your own cloud account](#option-4-in-your-own-cloud-account) or [FlowerSaaS](#option-5-flowersaas-a-managed-platform).
:::

Docker Compose is the fastest way to get a working FlowerDocs. The `flower-templates` package, downloaded from the [Uxopian download portal](https://downloads.uxopian.com), contains a `docker` folder with two Compose stacks:

- `arender-stack.yml` starts ARender Rendition.
- `flowerdocs-stack.yml` starts FlowerDocs Core, FlowerDocs GUI and ARender HMI, together with **OpenSearch, Redis and OpenLDAP**.

The images are pulled from `docker.uxopian.com/release`, with an access token requested through a ticket on the Uxopian support portal. Once Core is up, the CLM container creates a first scope from the `default-scope` template, and you log in to the GUI on port 8080.

On one machine, this gives a complete development, evaluation or demo platform. For production, use Option 1, 3, 4 or 5: the Docker page itself says to configure OpenSearch, Redis and OpenLDAP per their own product documentation for production use, and to change `token.key` and `system.admin.password` before any non-development use.

See [Docker installation](/docs/flowerdocs/install/docker).

## Option 3: Kubernetes

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-kubernetes.png" alt="Option 3: a Kubernetes cluster running the FlowerDocs Helm chart (FlowerDocs GUI, FlowerDocs Core, ARender HMI and the CLM job), the ARender Helm chart (rendition and viewer) and the optional Uxopian AI Helm charts (ai-standalone and gateway-service), with OpenSearch and Redis run as external services outside the cluster" style={{width:'100%',height:'auto',display:'block'}} />
</div>

For teams that already run Kubernetes, FlowerDocs, ARender and Uxopian AI all deploy with Helm charts:

- **FlowerDocs** ships a Helm chart that deploys FlowerDocs Core, FlowerDocs GUI, ARender HMI and the CLM job, from the container images on the Uxopian registry (`flower-docs-core`, `flower-docs-gui`, `flower-docs-arender-hmi`, `flower-docs-clm`). The chart is not yet documented on this site: request the chart and its values from Uxopian through a ticket on the Uxopian support portal.
- **ARender** ships a Helm chart (an `arender` parent chart with `rendition` and `viewer` sub-charts), with autoscaling, persistent storage, ingress and Hazelcast clustering. See [ARender Kubernetes Helm](/docs/arender/installation/kubernetes-helm).
- **Uxopian AI**, if you add it, ships two Helm charts: `ai-standalone` for the AI backend and `gateway-service` for the routing and authentication layer. See [Uxopian AI on Kubernetes](/docs/uxopian-ai/installation/kubernetes).

OpenSearch and Redis run as external services rather than inside the cluster.

:::note[ARender HMI behind a load balancer]
When you run several ARender HMI instances for high availability, enable session affinity on each HMI. Hazelcast in ARender HMI is not functional with FlowerDocs and must not be activated. See [Installation process](/docs/flowerdocs/install/install-process#arender-hmi).
:::

## Option 4: In your own cloud account

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-own-cloud.png" alt="Option 4: a customer cloud account on AWS, Azure or Google Cloud running either machines as in Option 1 or managed Kubernetes as in Option 3, with content on a file system or Amazon S3; the customer's cloud team or the integrator operates it" style={{width:'100%',height:'auto',display:'block'}} />
</div>

FlowerDocs can run in your own AWS, Azure or Google Cloud account. This is **self-managed**, not SaaS: you choose the region and own the infrastructure, and your cloud team (or the integrator for you) operates it, using either of the two shapes above:

- **Machines**, following Option 1. On AWS, Amazon Linux 2023 is the qualified operating system.
- **Managed Kubernetes**, following Option 3, with OpenSearch and Redis run as external services.

For content storage, FlowerDocs Core supports two connectors (see [Content storage](/docs/flowerdocs/install/opensearch/content-storage)):

- **File system**: any directory the JVM sees as local, including an NFS mount. This works on every cloud.
- **Amazon S3**: set `core.services.file.dao=s3` and the region. Credentials come from an AWS credentials file or, on EC2, from the instance role (`s3.instanceProfile=true`). All scopes can share one bucket with `s3.bucket.scoped=false`.

Pick this shape when data residency, network isolation or existing cloud contracts mean the platform must live in your tenant.

## Option 5: FlowerSaaS, a managed platform

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-flowersaas.png" alt="Option 5: FlowerSaaS, a managed FlowerDocs platform run by an infrastructure / SaaS operator (a Uxopian partner or the integrator), with Uxopian supplying the software and support; customer users reach the GUI in a browser, customer systems call the Core REST API, and the integrator configures scopes, data model, workflows and integrations" style={{width:'100%',height:'auto',display:'block'}} />
</div>

An infrastructure / SaaS operator runs the platform for you: a Uxopian partner or the integrator. Uxopian supplies the software, the regular updates to the latest FlowerDocs versions, and product support. You get a managed FlowerDocs with monitoring and support under an SLA. Your team works on the business side (scopes, data model, workflows, integrations) and does not install, patch or upgrade anything.

Contact Uxopian for availability, hosting region and service terms.

## Multi-tenancy: one platform, many scopes

<div style={{margin:'1.5rem 0'}}>
<img src="/img/flowerdocs-playbook/deployment-multi-tenancy.png" alt="Multi-tenancy: one shared FlowerDocs platform (Core and GUI, job engine, platform properties) serves Scope A, Scope B and further scopes, each with its own data model, authentication and directory configuration and caches; one OpenSearch cluster holds a separate index set per scope, so a new scope adds indexes, not a new cluster" style={{width:'100%',height:'auto',display:'block'}} />
</div>

A [scope](/docs/flowerdocs/concepts/scope) is FlowerDocs' unit of isolation: it separates the data and configuration of different customers or businesses while they use the same platform. Users pick it with the `scope` URL parameter (`/gui?scope=...`), and access to it is controlled by the scope's own access control list.

A new scope does **not** create a new OpenSearch cluster. It creates new indexes in the same OpenSearch. The managed SaaS runs a single OpenSearch for all of its scopes.

| Isolated per scope | Shared by all scopes |
|---|---|
| OpenSearch indexes | The infrastructure: one cluster for N scopes |
| Business data model: classes, tags, workflows | Platform properties: viewer, URLs, log levels |
| Authentication and directory configuration | The global job engine for asynchronous operations |
| Caches | |

### Why this matters for an integrator

If you serve several small customers, each one needs its own data, its own users and its own data model, but none of them justifies a dedicated platform. Scopes give you exactly that split:

- **One platform to run.** One set of machines, one OpenSearch, one Redis, one monitoring setup, whatever the number of customers.
- **One upgrade.** Upgrading FlowerDocs upgrades every tenant at once, instead of N separate upgrade projects.
- **Isolated tenants.** Each customer gets its own indexes, data model, directory configuration and access control. A new customer is a new scope, created with the [CLM](/docs/flowerdocs/install/clm) from a template, not a new installation.

The trade-off sits in the shared column. Platform properties and the job engine are common to every scope, so a customer who needs a different viewer setup, different URLs or a different release schedule from the others is better served by a platform of its own. Size the shared infrastructure for the combined load of all tenants.

## Sizing starting points

The [prerequisites](/docs/flowerdocs/install/prerequisites#sizing) give these minimums. The real architecture depends on the estimated load, mainly the number of concurrent users and the number of documents viewed.

| Component | vCPU | RAM | Note |
|---|---|---|---|
| **FlowerDocs** | 2 | 4 GB | FlowerDocs GUI, FlowerDocs Core and ARender HMI must be installed on separate machines. |
| **ARender Rendition Server** | 4 | 8 GB | Strongly linked to the typology and number of documents viewed. |

If you add Uxopian AI, its [requirements](/docs/uxopian-ai/installation/requirements) list these minimums:

| Component | Minimum | Notes |
|---|---|---|
| uxopian-ai | 512 Mi RAM, 0.5 CPU | JVM heap `-Xmx768m -Xms512m` |
| uxopian-gateway | 256 Mi RAM | JVM heap `-Xmx256m -Xms256m` |
| OpenSearch | 1 Gi RAM (single node) | Version 3.6.0 required |

The FlowerDocs integration of Uxopian AI requires FlowerDocs 2026.

## Quick comparison

| Factor | On-prem JARs | Docker Compose | Kubernetes | Your own cloud | FlowerSaaS |
|---|---|---|---|---|---|
| **Setup effort** | High | Low | High | Medium to high | Low |
| **Who operates it** | Your IT, or the integrator | Your IT, or the integrator | Your IT, or the integrator | Your cloud team, or the integrator | SaaS operator: a Uxopian partner or the integrator |
| **Scaling** | Add machines by hand | One machine | Replicas, autoscaling for ARender | Machines or managed Kubernetes | Managed by the SaaS operator |
| **Upgrades** | Per JAR, per machine | Change image tags | Helm charts (FlowerDocs, ARender, Uxopian AI) and image tags | As the underlying shape | Done for you |
| **Production** | Yes | No | Yes | Yes | Yes |
| **Best for** | No containers, restricted networks | Development and evaluation only: demos, POCs | Teams with a Kubernetes platform; charts and values from Uxopian | Data residency in your tenant | Teams that want no infrastructure |

## Key takeaway

Use Docker Compose for development and evaluation only, never for production. Then pick the production shape (Option 1, 3, 4 or 5) by who should operate the platform: your own team or the integrator, on premises or in your cloud, or a SaaS operator (a Uxopian partner or the integrator) through FlowerSaaS. Whatever the shape, plan in scopes, not in installations. One well-sized platform can host many isolated tenants, and that, more than the choice of machines or containers, is what keeps a multi-customer deployment affordable to run and upgrade.
