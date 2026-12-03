---
title: Registry access
sidebar_label: Registry access
sidebar_position: 6
last_update:
  date: '2026-08-06T14:32:17.232Z'
  author: CI/CD Bot
content_hash: ee1e4944ef69aa010456bea3082d9aa803eeccb952cf8c6cd8fd5b7ec28b49b6
---

Uxopian AI images are available from two Docker registries: the Arondor Artifactory registry for releases, and a preview channel on Cloudsmith.

## Which registry to use

| Registry | Purpose | Access | Used by default by |
|---|---|---|---|
| `artifactory.arondor.cloud:5001` | Release images: `uxopian-ai`, `uxopian-gateway`, and the ARender images | Credentials required (`docker login`) | **All example Docker Compose files** (`${REGISTRY:-artifactory.arondor.cloud:5001}`) |
| `docker.uxopian.com/preview` | Preview channel: `uxopian-ai`, `uxopian-gateway` | See [Cloudsmith preview registry](#cloudsmith-preview-registry) | No example: the Docker Compose and ARender examples carry it only as commented-out image lines |

If you follow the [Quickstart](./quickstart.mdx) without changing the compose file, you need Artifactory credentials. The ARender images used by the ARender example are only on Artifactory.

The bare-archive package ZIPs (see [Downloads](./downloads.mdx#bare-archive-packages)) are not container images: they are downloaded over HTTPS from the Artifactory `arondor-release` repository, with the same credentials.

## Cloudsmith preview registry

The Cloudsmith registry at `docker.uxopian.com` hosts preview releases under the `/preview/` repository path.

### Images

| Image | Full name |
|---|---|
| uxopian-ai | `docker.uxopian.com/preview/uxopian-ai:VERSION` |
| uxopian-gateway | `docker.uxopian.com/preview/uxopian-gateway:VERSION` |

### Pull an image

```bash
docker pull docker.uxopian.com/preview/uxopian-ai:2026.1.0
docker pull docker.uxopian.com/preview/uxopian-gateway:2026.1.0
```

If the pull is refused with `401 Unauthorized` or `pull access denied`, the channel requires authentication for your account. Log in with the credentials you were given, then pull again:

```bash
docker login docker.uxopian.com
```

If you have no credentials for this registry, use the [Artifactory registry](#artifactory-private-registry) instead.

### Use Cloudsmith images in Docker Compose

The Docker Compose examples include commented-out image lines for the Cloudsmith registry. To switch from Artifactory to Cloudsmith, edit `uxopian-ai-stack.yml` and swap the active image line for each service:

```yaml
# Comment out the Artifactory line:
# image: ${REGISTRY:-artifactory.arondor.cloud:5001}/uxopian-ai:${UXOPIAN_VERSION:-2026.1.0}
# Uncomment the Cloudsmith line:
image: docker.uxopian.com/preview/uxopian-ai:${UXOPIAN_VERSION:-2026.1.0}
```

Repeat for `uxopian-gateway`. The `REGISTRY` variable does not apply to Cloudsmith images because the image path includes the `/preview/` repository segment.

---

## Artifactory private registry

The Arondor Artifactory registry at `artifactory.arondor.cloud:5001` hosts enterprise releases. Access requires credentials provided by Arondor.

### Log in

Run the following command and enter your credentials when prompted:

```bash
docker login artifactory.arondor.cloud:5001
```

Contact your Arondor representative if you do not have credentials.

After successful authentication, Docker stores your credentials locally. You will not need to log in again until the credentials expire or you log out.

### Using credentials in CI/CD

For automated environments, pass credentials via environment variables:

```bash
echo "$REGISTRY_PASSWORD" | docker login artifactory.arondor.cloud:5001 \
  --username "$REGISTRY_USERNAME" \
  --password-stdin
```

### Verify access

```bash
docker pull artifactory.arondor.cloud:5001/uxopian-gateway:2026.1.0
```

If the pull succeeds, your credentials are correct.

### Images

| Image | Full name |
|---|---|
| uxopian-ai | `artifactory.arondor.cloud:5001/uxopian-ai:VERSION` |
| uxopian-gateway | `artifactory.arondor.cloud:5001/uxopian-gateway:VERSION` |

The Docker Compose examples use `${REGISTRY:-artifactory.arondor.cloud:5001}` as the default registry. Set `REGISTRY=artifactory.arondor.cloud:5001` in your `.env` file to make this explicit.

---

## Current version

The current release version is `2026.1.0`. The Docker Compose examples use `${UXOPIAN_VERSION:-2026.1.0}` as the version variable.

## Related pages

- [Quickstart with Docker Compose](./quickstart.mdx)
- [Downloads](./downloads.mdx)
