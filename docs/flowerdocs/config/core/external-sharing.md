---
title: External sharing
sidebar_position: 6
description: Configure the signing key and the default duration of external shares in FlowerDocs Core
---

External sharing needs two settings of FlowerDocs Core, set in the `core.properties` file.

| Property                                   | Default | Description                                                                                                                                                                                                                                                       |
| ------------------------------------------ | ------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `share.token.secret`                       | none    | Signing key of the shares (environment variable `SHARE_TOKEN_SECRET`). Required to create a share, otherwise the creation fails with the error `F00836`. The value must be given as `ENC(...)`: a plain-text value stops the startup. Once decrypted, it must be the same key as the one of the Share UI. |
| `features.internal.share.default.duration` | `30`    | Number of days a share lasts when its creator picks none, from `1` to `90`. When the property is absent or its value is not usable, `30` days apply. A share lasts at most `90` days.                                                                           |

To encrypt the value of `share.token.secret`, see [Secrets](/docs/flowerdocs/config/core/securite/secrets).
