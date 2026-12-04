---
viewer: classic
title: Kubernetes Helm
last_update:
  date: '2026-04-17T14:38:23.664Z'
  author: CI/CD Bot
slug: /installation/kubernetes-helm
sidebar_position: 2
content_hash: 10055d992107a75014a7f20727220ad02a9264b770ca74165453a33a5353b9d0
---

# Kubernetes Helm

ARender provides Helm charts for deploying to Kubernetes. The chart creates deployments for all ARender services, with support for autoscaling, persistent storage, ingress, and Hazelcast clustering.

## Prerequisites

- Kubernetes 1.24+
- Helm 3.x
- A storage class supporting ReadWriteMany (for the shared tmp volume)
- Access to the Uxopian Helm repository
- Docker registry authentication: run `docker login docker.uxopian.com -u release -p <your-token>` and create a Kubernetes image pull secret (see [Installation](#installation))

## Chart structure

The `arender` parent chart (v0.4.0) contains two sub-charts:

- **rendition**: deploys the Document Service Broker, converter, renderer, and text handler
- **viewer**: deploys the UI application

Each sub-chart can also be installed standalone.

## Registry authentication

ARender images are hosted on the Uxopian registry `docker.uxopian.com/release`. Request an access token through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59), then authenticate before pulling images:

```bash
docker login docker.uxopian.com -u release -p <your-token>
```

For Kubernetes, create an image pull secret so that nodes can pull the images:

```bash
kubectl create secret docker-registry arender-registry \
  --docker-server=docker.uxopian.com \
  --docker-username=release \
  --docker-password=<your-token> \
  --namespace arender
```

Then reference it in your Helm values:

```yaml title="values.yaml"
global:
  imagePullSecrets:
    - name: arender-registry
```

## Installation

```bash
# Add the Helm repository (URL and credentials available on request through the Uxopian support portal)
helm repo add arondor <uxopian-helm-repository-url> --username <your_user> --password <your_password>
helm repo update

# Install with default values
helm install arender arender/arender \
  --namespace arender \
  --create-namespace

# Install with custom values
helm install arender arender/arender \
  --namespace arender \
  --create-namespace \
  -f my-values.yaml
```

## Key configuration values

### Global

```yaml title="values.yaml"
global:
  imagePullSecrets: []
  arenderVersion: "{{version}}"
```

The `arenderVersion` sets the image tag for all ARender containers.

### Rendition services

```yaml title="values.yaml"
rendition:
  broker:
    replicaCount: 1
    autoscale:
      enabled: false
      maxReplicas: 3
      cpuLimit: 80
    image:
      repository: docker.uxopian.com/release/arender-document-service-broker
      pullPolicy: IfNotPresent
  converter:
    replicaCount: 1
    autoscale:
      enabled: false
      maxReplicas: 3
      cpuLimit: 80
    image:
      repository: docker.uxopian.com/release/arender-document-converter

  handler:
    replicaCount: 1
    autoscale:
      enabled: false
      maxReplicas: 3
      cpuLimit: 80
    image:
      repository: docker.uxopian.com/release/arender-document-text-handler

  renderer:
    replicaCount: 1
    autoscale:
      enabled: false
      maxReplicas: 3
      cpuLimit: 80
    image:
      repository: docker.uxopian.com/release/arender-document-renderer-pdfowl
```

Resources are not set by default. Set them according to your workload:

```yaml title="values.yaml"
rendition:
  broker:
    resources:
      limits:
        cpu: 1000m
        memory: 2048Mi
      requests:
        cpu: 500m
        memory: 1024Mi
  converter:
    resources:
      limits:
        cpu: 4000m
        memory: 2048Mi
      requests:
        cpu: 250m
        memory: 1024Mi
  handler:
    resources:
      limits:
        cpu: 1000m
        memory: 2Gi
      requests:
        cpu: 250m
        memory: 1Gi
  renderer:
    resources:
      limits:
        cpu: 1200m
        memory: 2048Mi
      requests:
        cpu: 425m
        memory: 1024Mi
```

### Viewer

```yaml title="values.yaml"
viewer:
  replicaCount: 1
  autoscale:
    enabled: false
    maxReplicas: 1
    cpuLimit: 80
  image:
    repository: docker.uxopian.com/release/arender-ui-springboot
  rendition:
    hosts: []    # List of rendition broker URLs
  profiles:
    - name: arender
      content: ""
```

### Storage

```yaml title="values.yaml"
rendition:
  sharedTmpFolder:
    create: true
    claimName: ""
    storage:
      className: longhorn    # Must support ReadWriteMany
      size: 50Gi
    accessModes: "ReadWriteMany"
```

### Logging

```yaml title="values.yaml"
rendition:
  logging:
    default:
      consoleOnly: false
      logLevels:
        business: info      # trace, debug, info, warn, error
        technical: warn
      display:
        date: true
        podName: true
    persistance:
      enabled: false
      storage:
        size: 1Gi
      accessModes: "ReadWriteMany"
```

### Ingress

```yaml title="values.yaml"
rendition:
  broker:
    ingress:
      enabled: false
      annotations:
        cert-manager.io/cluster-issuer: letsencrypt-prod
      className: nginx

viewer:
  ingress:
    enabled: false
    annotations: {}
    hosts:
      - host: arender.example.com
        paths: []
    tls: []
```

## Services and ports

| Deployment | Service port | Service type |
|-----------|-------------|--------------|
| Viewer | 80 | ClusterIP |
| Document Service Broker | 8761 | ClusterIP |
| Document Converter | 19999 | ClusterIP |
| Document Renderer | 9091 | ClusterIP |
| Document Text Handler | 8899 | ClusterIP |
| Hazelcast | 5701 | ClusterIP |

## Hazelcast clustering

Hazelcast is configured for all charts. The service exposes port 5701 for inter-node communication.

Clustering is enabled for the viewer when `viewer.replicaCount` is 2 or more or `viewer.autoscale.enabled` is `true`, and for the Document Service Broker when `rendition.broker.replicaCount` is 2 or more or `rendition.broker.autoscale.enabled` is `true`.

## Health probes

All services have configurable liveness and readiness probes:

| Service | Liveness delay | Readiness delay | Period |
|---------|---------------|-----------------|--------|
| Document Service Broker | 30s | 60s | 15s |
| Document Converter | 30s | 60s | 15s |
| Document Renderer | 30s | 60s | 15s |
| Document Text Handler | 30s | 60s | 15s |
| Viewer | 30s | 60s | 30s/60s |

## Extra configuration

Each service supports injecting additional configuration via `config.file.extraConfig`:

```yaml title="values.yaml"
rendition:
  broker:
    config:
      file:
        extraConfig: |
          # Additional Spring properties here
          authorized.urls=https://example.com/
```

## Upgrade

```bash
helm upgrade arender arender/arender \
  --namespace arender \
  -f my-values.yaml
```

The deployments use the default `RollingUpdate` strategy: new pods start while the old ones are still running. This is fine as long as both versions embed the same Hazelcast minor version.

:::warning Upgrades that change the Hazelcast minor version
A Hazelcast member cannot join a cluster of another minor version. ARender 2026.4.0 moves from Hazelcast 5.5 to 5.7, so when clustering is enabled for the viewer or the broker, a rolling upgrade from 2026.3.x leaves the new pods restarting in a loop.

Stop the old pods before upgrading:

```bash
kubectl get deployments --namespace arender
kubectl scale deployment <viewer-deployment> <broker-deployment> --replicas=0 --namespace arender
helm upgrade arender arender/arender \
  --namespace arender \
  -f my-values.yaml
```

`helm upgrade` restores the replica count set in your values. The HTTP sessions and the document cache held in Hazelcast are lost: users reopen their documents.
:::

## Next steps

- [Docker Compose](./docker-compose.md)
- [REST API reference](../reference/rest-api/broker-api.md)
