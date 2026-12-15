---
viewer: classic
title: Docker Compose
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
slug: /installation/docker-compose
sidebar_position: 1
content_hash: a08c88f6b954a6e1c15ba7ca7c69c68c8d8a9e5648367a8fa35572686e596267
---

# Docker Compose

This guide covers deploying ARender with Docker Compose, including the Classic viewer and all rendition backend services.

## Services

A full Classic deployment requires five containers:

| Service | Image | Port | Purpose |
|---------|-------|------|---------|
| ui | arender-ui-springboot | 8080 | Classic viewer UI |
| Document Service Broker | arender-document-service-broker | 8761 | REST API gateway and orchestration |
| Document Converter | arender-document-converter | 19999 | Format conversion |
| Document Renderer | arender-document-renderer-pdfowl | 9091 | Page rendering |
| Document Text Handler | arender-document-text-handler | 8899 | Text extraction |

All images are available from the Uxopian registry `docker.uxopian.com/release`. Request an access token by opening a ticket on the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59). Packages are available on the [Uxopian download portal](https://downloads.uxopian.com).

## Prerequisites

Log in to the Uxopian registry with your access token before pulling images:

```bash
docker login docker.uxopian.com -u release -p <your-token>
```

All ARender artifacts — images, installers, Maven libraries and the npm package — are distributed through Cloudsmith. See [Repository access](./repository-access.md) for the registry, the credentials and the migration from Artifactory.

## Service discovery

In Docker Compose, the broker discovers microservices via static configuration. Each microservice is configured with environment variables that set its hostname and port (using the legacy `eureka.instance.*` property namespace). The broker polls each service's health endpoint to track availability. No Eureka server is involved.

## Full configuration

```yaml title="docker-compose.yml"
services:
  ui:
    image: docker.uxopian.com/release/arender-ui-springboot:{{version}}
    ports:
      - 8080:8080
    environment:
      - "ARENDERSRV_ARENDER_SERVER_RENDITION_HOSTS=http://service-broker:8761/"

  service-broker:
    image: docker.uxopian.com/release/arender-document-service-broker:{{version}}
    ports:
      - 8761:8761
    environment:
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-CONVERTER=19999"
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-RENDERER=9091"
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-TEXT-HANDLER=8899"
    volumes:
      - arender-tmp:/arender/tmp

  document-converter:
    image: docker.uxopian.com/release/arender-document-converter:{{version}}
    environment:
      - "DCV_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME=document-converter"
      - "DCV_APP_EUREKA_HOSTNAME=service-broker"
      - "DCV_APP_EUREKA_PORT=8761"
    volumes:
      - arender-tmp:/arender/tmp

  document-renderer:
    image: docker.uxopian.com/release/arender-document-renderer-pdfowl:{{version}}
    environment:
      - "DRN_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME=document-renderer"
      - "DRN_EUREKA_INSTANCE_HOSTNAME=service-broker"
      - "DRN_EUREKA_SERVER_PORT=8761"
    volumes:
      - arender-tmp:/arender/tmp

  document-text-handler:
    image: docker.uxopian.com/release/arender-document-text-handler:{{version}}
    environment:
      - "DTH_EUREKA_INSTANCE_METADATA.MAP_HOST.NAME=document-text-handler"
      - "DTH_EUREKA_INSTANCE_HOSTNAME=service-broker"
      - "DTH_EUREKA_SERVER_PORT=8761"
    volumes:
      - arender-tmp:/arender/tmp

volumes:
  arender-tmp:
```

The `ui` service runs the Classic viewer on port 8080. It connects to the service broker via `ARENDERSRV_ARENDER_SERVER_RENDITION_HOSTS`. The rendition backend services share a temporary volume for document processing.

## Environment variable conventions

All YAML configuration properties can be overridden via environment variables. Each service uses a dedicated prefix (`ARENDERSRV_` for the viewer, `DSB_`, `DCV_`, `DRN_`, `DTH_` for backend services). See [Environment variables](./environment-variables.md) for the full naming convention with examples.

## Shared volume

The `arender-tmp` volume must be accessible by all backend services (broker, converter, renderer, text handler). Documents are stored on this volume during processing. See [System architecture](../overview/architecture.md#shared-volume-constraints) for details.

## Next steps

- [Kubernetes Helm](./kubernetes-helm.md) for orchestrated deployments
- [Configuration system](./configuration-system.md) for property overrides
- [REST API reference](../reference/rest-api/broker-api.md)
