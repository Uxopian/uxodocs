---
title: Logo
sidebar_position: 15
description: Set the banner logo of the FlowerDocs GUI and the logos managed from the administration console.
---

## Banner logo of the GUI

The logo displayed in the top banner of the FlowerDocs GUI and on the lock screen is set by the `gui.client.app.logo` property. Its default value is `images/uxopian_logo.png`. The value is the URL of an image: a path relative to the GUI, or an absolute URL.

### For the instance

Set the property in the `gui.properties` file, then restart FlowerDocs GUI:

```properties
gui.client.app.logo=images/my_logo.png
```

### For a scope

Override the `appInfo` bean in a `GUIConfiguration` document of the scope, see [GUI configuration](/docs/flowerdocs/config/gui/getting-started). The `logoURL` property takes the value of the logo:

```xml
<bean id="appInfo" class="com.flower.docs.gui.client.layout.ApplicationInfo">
    <property name="logoURL" value="https://example.com/my_logo.png" />
</bean>
```

The logo can also be the content of a FlowerDocs document, read through the REST service: replace `docId` with the identifier of the document.

```xml
<property name="logoURL" value="./rest/documents/docId/files/content?index=0" />
```

:::info
The sign-in page of the GUI does not use this property.
:::

## Logo administration

Administrators set the logos of a scope in the _Administration > Display > Logo_ section of the administration console. The section is available to the `ADMIN` and `FUNCTIONAL_ADMIN` roles.

:::warning[Only the Share pages logo is displayed]
Only the logo of type **Share pages** is displayed today: it appears on the login page and in the interface that the recipients of a share see. Logos of type **Login page** and **Top banner** can be saved but are not used yet. The banner of the FlowerDocs GUI still shows the logo defined by `gui.client.app.logo`, see [Banner logo of the GUI](/docs/flowerdocs/config/gui/logo#banner-logo-of-the-gui).
:::

When the scope has no logo of type **Share pages**, the recipients see the Uxopian logo.

### Add a logo

1. Open _Administration > Display > Logo_.
1. Create a logo and choose its image. The logo takes the name of the image file.
1. Select the types of the logo. A logo can have several types.
1. Save.

A preview of the image is displayed next to the form.

### Logo types

The type of a logo is set by its `LogoType` tag.

| Type | Label | Displayed today |
| :--- | :--- | :--- |
| `SHARE` | Share pages | Yes |
| `LOGIN` | Login page | No |
| `BANNER` | Top banner | No |

If several logos have the same type, the newest one is used.

### Accepted formats

The image of a logo is a PNG, JPEG or SVG file. Any other file is refused with an error message when it is chosen.

### Requirements

A logo is a document of the `Logo` class, provided by the default scope template. When the scope has no `Logo` class, the section displays a message saying so: add the class to the scope, for example by deploying the default scope template.

The access rights of the logos are defined by the `acl-logo-administration` ACL of the default scope template: every user can read the logos, and only the `FUNCTIONAL_ADMIN` role can create, modify and delete them.
