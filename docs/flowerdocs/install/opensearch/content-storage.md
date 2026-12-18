---
title: Content storage
sidebar_position: 4
description: Manage document content storage
date: "2003-03-28T13:20:01+02:00"
last_update:
  date: '2026-01-26T13:36:00.326Z'
  author: CI/CD Bot
content_hash: 1f7e1a40a4294c51bc4230eb4471ec9e7705ae5986246d28d0f6e8c1f34bc59f
---

import Tabs from '@theme/Tabs';
import TabItem from '@theme/TabItem';

The OpenSearch connector provides two types of storage for document content (or files).

## File system

This connector enables files to be stored on a file system considered local by the JVM (local, NFS, etc.).
The directory used can be configured:

<Tabs>
  <TabItem value="linux" label="Linux">

```yaml
file.dir=/opt/FlowerDocs/Files/
```

  </TabItem>
</Tabs>


## Amazon S3 and S3-compatible storage

The S3 connector stores document content in Amazon S3 or in any S3-compatible object storage. It is enabled in `core.properties`:

```properties
core.services.file.dao=s3
```

### Connection

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s3.region` | String | Region of the storage, used to sign the requests. With an S3-compatible storage, set the region its provider documents (default: `eu-central-1`) |
| `s3.endpoint` | URL | Endpoint of an S3-compatible storage, for example `https://s3.fr-par.scw.cloud`. Leave it empty for Amazon S3 (default: empty) |
| `s3.force.path.style` | Boolean | `true` addresses a bucket as `<endpoint>/<bucket>` instead of `<bucket>.<endpoint>`, for a storage that does not support virtual-hosted-style access. Only read when `s3.endpoint` is set (default: empty, virtual-hosted-style) |

### Credentials

The connector reads the access key pair from an AWS credentials file, or uses the role of the AWS instance. It has no property for the keys themselves and ignores the `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` environment variables.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s3.configFilePath` | String | Path of the credentials file. When empty, the `.aws/credentials` file of the home directory of the user running FlowerDocs Core is read (default: empty) |
| `s3.profile` | String | Profile of the credentials file to use (default: `default`) |
| `s3.instanceProfile` | Boolean | `true` uses the role of the AWS instance instead of a credentials file. Ignored when `s3.configFilePath` is set (default: `false`) |

The credentials file has the AWS format:

```ini
[default]
aws_access_key_id=<access key>
aws_secret_access_key=<secret key>
```

### Buckets

FlowerDocs Core does not create buckets: create them before starting it.

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s3.bucket.scoped` | Boolean | `true` uses one bucket per scope, `false` one bucket shared by all the scopes (default: `true`) |
| `s3.bucket.suffix` | String | Suffix of the scope buckets: the bucket of a scope is `<scope in lowercase>-<suffix>`. Only read when `s3.bucket.scoped=true` (default: `flower-docs`) |
| `s3.bucketName` | String | Name of the shared bucket. Only read when `s3.bucket.scoped=false` (default: `default`) |

In both cases, object keys start with the scope:

| Content | Object key |
| ------- | ---------- |
| Document files | `<scope>/<xx>/<yy>/<file id>` |
| Temporary files | `<scope>/tmp/<xx>/<yy>/<file id>` |
| Export files | `<scope>/exports/<xx>/<yy>/<file id>` |

`<xx>` is made of the last two characters of the file identifier and `<yy>` of the two characters before them.

FlowerDocs file encryption cannot be used with S3: use the encryption of the storage, as described in [Files](/docs/flowerdocs/config/core/securite/files).

### Client

| Name | Type | Description |
| ---- | ---- | ----------- |
| `s3.max.connections` | Integer | Maximum number of open HTTP connections (default: `150`) |
| `s3.connection.timeout` | Integer | Maximum time in milliseconds of one attempt of a request (default: `30000`) |
| `s3.socket.timeout` | Integer | Maximum time in milliseconds of a request, retries included, and of a read or write on the connection (default: `100000`) |
| `s3.max.error.retry` | Integer | Maximum number of attempts of a request, the first one included (default: `2`) |

### Example

A shared bucket on an S3-compatible storage:

```properties
core.services.file.dao=s3
s3.endpoint=https://s3.fr-par.scw.cloud
s3.region=fr-par
s3.bucket.scoped=false
s3.bucketName=flowerdocs
s3.configFilePath=/opt/FlowerDocs/conf/s3-credentials
```

For Amazon S3, leave out `s3.endpoint` and set the AWS region.
