---
title: Icons
sidebar_position: 1
description: Modify component icons in JavaScript
date: "2000-02-01"
last_update:
  date: '2026-01-26T14:16:25.927Z'
  author: CI/CD Bot
content_hash: b39bed82f4e7843a854baa0607c4b162b517a369bbcd64254394ebc94c19df8d
---

:::info
Each component category has its own icon in **FlowerDocs GUI**. For tasks, the icon can be defined by class, to provide a different icon for each user step.
:::

## Icon Resolver

In certain situations, it may be necessary to define an icon based on a component's tags.
To do this, you can define an _Icon Resolver_ to define the icon to be applied to a component.
Several _Icon Resolvers_ can be defined. Each of them must answer for every component, including when it defines no icon: the icon is applied once all of them have answered, and the first value answered is used.

_Icon Resolvers_ are used to resolve a component's icon when it is displayed in **FlowerDocs GUI**.

## Recording

An _Icon Resolver_ can be registered using the function `registerComponentIconResolver(resolver,tags)` exposed by `JSAPI.get().getHelperFactory()`.
The `resolver` parameter corresponds to a function accepting two parameters:

- `component`: the component whose icon is to be defined
- `callback`: object whose `onSuccess()` function must be called **once per component**, when the icon calculation has been completed. When the _Icon Resolver_ defines no icon for the component, call `onSuccess()` with no value, with `null` or with an empty string: the default icon of the component is shown. Only the first call counts: a later call for the same component is ignored and reported as a warning in the browser console.

An _Icon Resolver_ that throws an error is treated as defining no icon, and the error is reported as a warning in the browser console.

The `tags` parameter corresponds to the list of tags according to which the icon will be resolved.
<br/>
**Example:** To define an icon of type _loupe_ for all components of class `IncomingMail`, it is possible to register an _Icon Resolver_ such as :

```javascript
JSAPI.get().getHelperFactory().registerComponentIconResolver(function(component, callback){
  if(component.getClassId() == 'IncomingMail'){
    callback.onSuccess('fa fa-search');
  }else{
    callback.onSuccess(null);
  }
});
```

<br/>
**Example:** To define a _loupe_ type icon for all components with the tag value `TypeCourrier` equal to `Order` and the `Status` equal to `TODO`, it is possible to register a _Icon Resolver_ such as :

```javascript
JSAPI.get().getHelperFactory().registerComponentIconResolver(function (component, callback) {
	if (component.getTagValue('MailType') == 'Order' && component.getTagValue('Status') == 'TODO') {
		callback.onSuccess('fa fa-search');
	} else {
		callback.onSuccess(null);
	}}, 'MailType', 'Status');
```
