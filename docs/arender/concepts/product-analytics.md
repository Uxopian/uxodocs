---
viewer: classic
title: Product analytics
slug: /concepts/product-analytics
sidebar_position: 7
---

# Product analytics

ARender includes a Product Analytics feature powered by Mixpanel, which helps the Uxopian team understand how ARender is used in real-world deployments. It has been part of ARender since version 2023.5.0. The feature is enabled by default and can be disabled with a single configuration property.

## Why product analytics

The goal of product analytics is to help the Uxopian team:

- Gain insight into how features are actually used.
- Identify the most and least used functionalities.
- Prioritize enhancements and new developments on the product roadmap.

This keeps ARender aligned with real user needs and improves the experience for everyone.

## Privacy and compliance

Product analytics is **compliant with local data protection laws** and respects user privacy:

- All data is stored in Europe, ensuring compliance with data protection regulations.
- No document contents, annotations, or metadata are transmitted.
- The collected data is limited to feature usage metrics only.

Sensitive information never leaves your environment.

## What data is collected

The metrics tracked by the feature are grouped as follows.

### Document usage

- **Consultations** — one event per consultation, from the moment a document opens until the user moves on to another one. It reports the MIME type, the number of documents and pages, the time taken to show the document, the time spent viewing it, the pages viewed, and how many times each feature below was used during the consultation.

### Annotations

- **Annotation CRUD** — the number of annotations created, updated, and deleted, along with their types.
- **Repeat annotation mode** — usage of the repeat annotation feature.

### Navigation and interaction

- **Lasso** — usage of the lasso feature.
- **Text search** — usage of the text search feature.
- **Page rotation** — usage of the rotation feature.
- **Document zoom** — usage of the zoom feature.
- **Fullscreen mode** — usage of the fullscreen feature.

### Document manipulation

- **Document builder** — usage of the Document Builder feature.
- **Document comparison** — usage of the Comparison feature.

### Export and output

- **PDF printing** — usage of the Print feature.
- **Document download** — usage of the download feature.
- **Image filtering** — usage of the image filter feature.

### Sampling

Since 2026.4.0, a consultation in which the user used at least one feature is always reported. A consultation in which the user only read the document is reported once in ten, drawn at random for each consultation. Each event carries its sampling rate, so the number of consultations can still be estimated.

Entering full screen counts as a single use of the feature, and so does one image filter adjustment.

## How the data is used

The analytics are reviewed by the Uxopian team solely to improve the user experience:

- Understand how features are being used.
- Identify pain points or underused functionalities.
- Prioritize future updates and improvements.

No sensitive document data is ever exposed.

## Configuration

The viewer loads the Mixpanel SDK from the ARender server and sends the analytics to `https://api-eu.mixpanel.com`. That host is the only address the user's browser must reach: allow it in your proxy and, if you set a Content-Security-Policy, in its `connect-src` directive.

:::note
Before 2026.6.0, the viewer also downloaded the SDK from `https://cdn.mxpnl.com`, so two addresses had to be allowed: `https://cdn.mxpnl.com` for the SDK and `https://api-eu.mixpanel.com` for the analytics. With only the API host allowed, product analytics never started.
:::

To disable product analytics, set `arender.data.analytics.enabled` to `false`. Neither the SDK nor any event is then requested.

To send the analytics to your own Mixpanel project instead of the Uxopian one, set `arender.data.analytics.token` to the token of that project.

Since 2026.6.0, to send the analytics through a proxy or to another collector, set `arender.data.analytics.api.host` to its URL, for example `https://analytics-proxy.example.com`. The viewer then posts each event to `<host>/track/`, in the Mixpanel format (`data=` followed by the event in JSON). Leave it empty to use `https://api-eu.mixpanel.com`.

See [Viewer configuration](../reference/viewer-configuration.md#global-display) for the full list of properties.
