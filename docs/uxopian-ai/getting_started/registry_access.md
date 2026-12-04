---
title: Registry access
sidebar_label: Registry access
sidebar_position: 6
last_update:
  date: '2026-08-06T14:32:17.232Z'
  author: CI/CD Bot
content_hash: ee1e4944ef69aa010456bea3082d9aa803eeccb952cf8c6cd8fd5b7ec28b49b6
---

Uxopian AI, FlowerDocs and ARender container images are distributed through a single registry: `docker.uxopian.com/release`. You log in to it with an access token.

## Get an access token

Request a token by opening a ticket on the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59). FlowerDocs and ARender packages are also available on the [Uxopian download portal](https://downloads.uxopian.com).

## Log in

```bash
docker login docker.uxopian.com -u release -p <your-token>
```

After successful authentication, Docker stores your credentials locally. You do not need to log in again until the token expires or you log out.

### Using the token in CI/CD

For automated environments, pass the token through an environment variable instead of the command line:

```bash
echo "$UXOPIAN_REGISTRY_TOKEN" | docker login docker.uxopian.com \
  --username release \
  --password-stdin
```

## Images

| Image | Full name |
|---|---|
| uxopian-ai | `docker.uxopian.com/release/uxopian-ai:<version>` |
| uxopian-gateway | `docker.uxopian.com/release/uxopian-gateway:<version>` |

### Verify access

```bash
docker pull docker.uxopian.com/release/uxopian-ai:2026.1.0
docker pull docker.uxopian.com/release/uxopian-gateway:2026.1.0
```

If the pull succeeds, your token is valid.

## Use the release registry in Docker Compose

The example compose files build each Uxopian AI image name from the `REGISTRY` variable (`${REGISTRY}/uxopian-ai:${UXOPIAN_VERSION}`). Set it in the `.env` file next to `uxopian-ai-stack.yml`:

```bash
REGISTRY=docker.uxopian.com/release
```

Compose then pulls `docker.uxopian.com/release/uxopian-ai:2026.1.0` and `docker.uxopian.com/release/uxopian-gateway:2026.1.0`.

## Bare-archive packages

The Java ZIP packages for hosts without a container runtime are not container images. They are available on request through the [Uxopian support portal](https://arondor.atlassian.net/servicedesk/customer/portal/59). See [Downloads](./downloads.mdx#bare-archive-packages).

---

## Current version

The current release version is `2026.1.0`. The Docker Compose examples use `${UXOPIAN_VERSION:-2026.1.0}` as the version variable.

## Related pages

- [Quickstart with Docker Compose](./quickstart.mdx)
- [Downloads](./downloads.mdx)
