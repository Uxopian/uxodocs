---
viewer: classic
title: Docker Compose quickstart
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
slug: /quickstart/docker-compose
sidebar_position: 1
content_hash: a2c0f9778d5bfcce35f668d1e0af38c3a26ad1a3e1612011e721c98097737925
---

# Docker Compose quickstart

Get ARender running locally using Docker Compose. This guide takes about 5 minutes.

## Prerequisites

- Docker Engine 20.10+ and Docker Compose v2
- At least 8 GB of available RAM
- An access token for the Uxopian registry (`docker.uxopian.com/release`), requested through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59)

Log in to the Uxopian registry with your access token:

```bash
docker login docker.uxopian.com -u release -p <your-token>
```

If you do not have a token yet, open a ticket on the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59). All ARender artifacts — images, installers, Maven libraries and the npm package — are distributed through Cloudsmith; see [Repository access](../installation/repository-access.md) for the credentials of each repository.

## Start the services

Create a `docker-compose.yml` file:

```yaml title="docker-compose.yml"
services:
  ui:
    image: docker.uxopian.com/release/arender-ui-springboot:{{version}}
    environment:
      - "ARENDERSRV_ARENDER_SERVER_RENDITION_HOSTS=http://service-broker:8761/"
    ports:
      - 8080:8080

  service-broker:
    image: docker.uxopian.com/release/arender-document-service-broker:{{version}}
    environment:
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-CONVERTER=19999"
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-RENDERER=9091"
      - "DSB_KUBEPROVIDER_KUBE.HOSTS_DOCUMENT-TEXT-HANDLER=8899"
    ports:
      - 8761:8761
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

Start the stack:

```bash
docker compose up -d
```

## Verify the services

Wait about 30 seconds for all services to start, then check:

```bash
# Viewer health
curl http://localhost:8080/arendergwt/weather

# Rendition health — lists registered microservices
curl http://localhost:8761/health/records
```

## Open the viewer

Open your browser at [http://localhost:8080](http://localhost:8080).

ARender loads with a default sample document. You can now:

- Navigate pages using the thumbnail panel
- Zoom and rotate pages
- Add annotations (click the annotation toolbar)
- Search text with Ctrl+F

## Stop the services

```bash
docker compose down
```

To also remove the shared volume:

```bash
docker compose down -v
```

## Next steps

- [Open your first document](./first-document.md)
- [Docker Compose guide](../installation/docker-compose.md) for production configuration
- [Kubernetes Helm](../installation/kubernetes-helm.md)
