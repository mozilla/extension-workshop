---
layout: sidebar
title: Updating your extension
description: Step-by-step guide on updating your Firefox extension. Submit new versions and make changes to your add-on on addons.mozilla.org (AMO).
permalink: /documentation/manage/updating-your-extension/
topic: Manage
tags: [update, manage, distribution]
contributors:
  [
    Wulf,
    rebloor,
    JayFields,
    andrewtruongmoz,
    jerrykrinock,
    rolfedh,
    wbamberg,
    kmaglione,
    Dhruv-xetsef,
  ]
last_updated_by: Dhruv-xetsef
date: 2026-12-25
---

<!-- Page Hero Banner -->

{% capture page_hero_banner_content %}

# Updating your extension

{% endcapture %}
{% include modules/page-hero.liquid,
	content: page_hero_banner_content
%}

<!-- END: Page Hero Banner -->

<!-- Content with Table of Contents Module -->

{% capture content_with_toc %}

Firefox supports automated updates to add-ons using JSON update manifests. Add-ons hosted on [addons.mozilla.org](https://addons.mozilla.org/) (AMO) automatically receive updates to new versions posted there. Other add-ons must specify the location of their update manifests.

::: note
You must host your update manifest file on a secure (HTTPS) server.
:::

A typical update manifest looks something like:

<!-- Syntax Highlighting -->
```json
{
  "addons": {
    "{abcd1234-1abc-1234-12ab-abcdef123456}": {
      "updates": [
        {
          "version": "0.1",
          "update_link": "https://example.com/addon-0.1.xpi"
        },
        {
          "version": "0.2",
          "update_link": "http://example.com/addon-0.2.xpi",
          "update_hash": "sha256:fe93c2156f05f20621df1723b0f39c8ab28cdbeec342efa95535d3abff932096"
        },
        {
          "version": "0.3",
          "update_link": "https://example.com/addon-0.3.xpi",
          "applications": {
            "gecko": { "strict_min_version": "44" }
          }
        }
      ]
    }
  }
}
```
<!-- END: Syntax Highlighting -->

{% endcapture %}
{% include modules/column-w-toc.liquid,
  id: ""
  content: content_with_toc
%}

{% capture content %}

## Enabling updates to your extension

If your extension is not hosted on AMO, you must specify the location of your update manifest in your extension. For extensions developed with WebExtension APIs, add this to your manifest:

```json
"browser_specific_settings": {
  "gecko": {
    "update_url": "https://example.com/updates.json"
  }
}
```

::: note
Once an extension is installed, Firefox continues using the `update_url` from the installed version to check for updates. If that update manifest becomes unavailable or you need to move it, existing installations cannot discover a new `update_url` on their own.

[Enterprise Policies](https://firefox-admin-docs.mozilla.org/reference/policies/extensionsettings/) can override an extension's `update_url`, providing a recovery path by redirecting update checks to a new update manifest so future versions can specify a new `update_url`.
:::

{% endcapture %}
{% include modules/one-column.liquid,
    id: "enable-update"
    content: content
%}

{% capture content %}

### Update URL placeholders

To pass information about an update check to your server, include placeholders in the `update_url` query string. Firefox replaces them before requesting the update manifest. They are optional. For example:

```json
"update_url": "https://example.com/updates.json?version=%ITEM_VERSION%&firefox=%APP_VERSION%&status=%ITEM_STATUS%&updateType=%UPDATE_TYPE%&compatMode=%COMPATIBILITY_MODE%"
```

<!-- Table -->

{% capture table %}

| Placeholder             | Value                                                                                                                                                                                                                                                                                                                                                                                         |
| ----------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `%REQ_VERSION%`         | The update request format version. The version is `2`.                                                                                                                                                                                                                                                                                                                                        |
| `%ITEM_ID%`             | The add-on ID.                                                                                                                                                                                                                                                                                                                                                                                |
| `%ITEM_VERSION%`        | The installed add-on version.                                                                                                                                                                                                                                                                                                                                                                 |
| `%ITEM_MAXAPPVERSION%`  | The add-on's maximum compatible Firefox version, if available.                                                                                                                                                                                                                                                                                                                                |
| `%ITEM_STATUS%`         | The status of the extension, either `userEnabled` or `userDisabled`, followed by any of `incompatible`, `blocklisted`, or `softblocked`, separated by commas.                                                                                                                                                                                                                                 |
| `%APP_ID%`              | The application ID for Firefox. This is `{ec8030f7-c20a-464f-9b0e-13a3a9e97384}` for desktop Firefox and `{aa3c5121-dab2-40e2-81ca-7ea25febc110}` for Firefox for Android.                                                                                                                                                                                                                    |
| `%APP_VERSION%`         | The Firefox version the update is for.                                                                                                                                                                                                                                                                                                                                                        |
| `%APP_OS%`              | The operating system Firefox was built for, such as `WINNT` (Windows), `Darwin` (macOS), `Linux`, or `Android`. It doesn't include the operating system version.                                                                                                                                                                                                                              |
| `%APP_ABI%`             | The processor architecture and compiler ABI of the Firefox build, such as `x86_64-msvc` (64-bit Windows) or `aarch64-gcc3` (ARM64 on macOS, Linux, or Android). Use it with `%APP_OS%` to identify the platform.                                                                                                                                                                              |
| `%APP_LOCALE%`          | The Firefox locale, expressed as a language tag such as `en-US`, `de`, or `pt-BR`.                                                                                                                                                                                                                                                                                                            |
| `%CURRENT_APP_VERSION%` | The version of Firefox the update check is made from.                                                                                                                                                                                                                                                                                                                                         |
| `%UPDATE_TYPE%`         | The reasons for the update check, expressed as a number combining these values:<br>• `1`: user-requested<br>• `2`: new Firefox version detected<br>• `3`: new Firefox version installed<br>• `16`: periodic check<br>• `17`: add-on being installed<br>• `32`: add-on compatibility check<br>• `64`: new add-on version check<br>For example, a periodic check for a new version sends `112`. |
| `%COMPATIBILITY_MODE%`  | The compatibility check mode, one of `normal`, `strict`, or `ignore`.                                                                                                                                                                                                                                                                                                                         |

{% endcapture %}
{% include modules/table.liquid,
	content: table
%}

<!-- END: Table -->

For example, when Firefox performs a periodic check for a new version of an enabled extension (combining `16`, `32`, and `64` for `%UPDATE_TYPE%`), the preceding `update_url` example is sent as:

```text
https://example.com/updates.json?version=1.2.3&firefox=140.0&status=userEnabled&updateType=112&compatMode=normal
```

{% endcapture %}
{% include modules/one-column.liquid,
    id: "update-url-placeholders"
    content: content
%}

{% capture content %}

## Manifest Structure

The manifest is a JSON file, with a top-level object literal. This object may have these properties:

<!-- Table -->

{% capture table %}

| Property | Type     | Description                                                                                                                                                                                                                                |
| -------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `addons` | `object` | An object containing one entry for each add-on to be updated. For each such entry, the name of the property must be the [add-on's ID](/documentation/develop/extensions-and-the-add-on-id/), and the value must be an <a href="#addon-objects">object describing the add-on</a> and its updates. |

{% endcapture %}
{% include modules/table.liquid,
	content: table
%}

<!-- END: Table -->

<section id="addon-objects"></section>

### Addon objects

`addons[*]`

Properties of the `addons` object must contain object literals, each describing an add-on to update. These objects may have the following properties:

<!-- Table -->

{% capture table %}

| Property  | Type               | Description                                                                                               |
| --------- | ------------------ | --------------------------------------------------------------------------------------------------------- |
| `updates` | `Array` (Optional) | An array containing zero or more <a href="#addons-updates">update description objects</a> for the add-on. |

{% endcapture %}
{% include modules/table.liquid,
	content: table
%}

<!-- END: Table -->

<section id="addons-updates"></section>

### Update objects

`addons[*].updates[*]`

Update description objects must be object literals. They may have the following properties:

<!-- Table -->

{% capture table %}

| Property                    | Type                              | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| --------------------------- | --------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `version`                   | `string`                          | The version number this update entry describes. If an update URL is specified, it must use this version. If any compatibility information is specified, it will override the compatibility information of any installed version with this version number.                                                                                                                                                                                                                                    |
| `update_link`               | `string` (Optional)               | A link to the XPI file containing this version of the add-on. This must be an HTTPS URL, or an `update_hash` must be provided to verify it.                                                                                                                                                                                                                                                                                                                                                  |
| `update_hash`               | `string` (Optional)               | A cryptographic hash of the file pointed to by `update_link`. This must be provided if `update_link` is not a secure URL. If present, this must be a string beginning with either `sha256:` or `sha512:`, followed by the hexadecimal-encoded hash of the matching type.                                                                                                                                                                                                                     |
| `update_info_url`           | `string` (Optional)               | A link to an HTML file containing information about the update.                                                                                                                                                                                                                                                                                                                                                                                                                              |
| `applications`              | `object` (Optional)               | An object containing browser-specific compatibility information. Each property must contain a <a href="#applications-object">applications object</a>. The only browser supported is `gecko`, which includes Firefox and all other browsers built on the same runtime. If this property is omitted, support for Gecko is assumed. Otherwise, if this property is defined, it must contain a `gecko` property, or the update entry is ignored. |

{% endcapture %}
{% include modules/table.liquid,
	content: table
%}

<!-- END: Table -->

<section id="applications-object"></section>

### Applications objects

`addons[*].updates[*].applications.gecko`

`applications` objects specify compatibility information for a specific browser. They must be object literals, and can have these properties:

<!-- Table -->

{% capture table %}

| Property               | Type                                  | Description                                                                                                     |
| ---------------------- | ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `strict_min_version`   | `string` (Optional) (default: 42.0a1) | The minimum version of the browser this add-on will run on.                                                 |
| `strict_max_version`   | `string` (Optional) (default: \*)     | The maximum version of the browser this add-on will run on.                                                 |
| `advisory_max_version` | `string` (Optional) (default: \*)     | The maximum version of the browser this add-on is likely to run on. This property is ignored in most cases. |

{% endcapture %}
{% include modules/table.liquid,
	content: table
%}

<!-- END: Table -->

{% endcapture %}
{% include modules/one-column.liquid,
    id: "manifest-structure"
    content: content
%}

{% capture content %}

## Testing Automatic Updating

By default, Firefox checks for updates every 86400 seconds (24 hours). If you want to test whether or not the updater is working for your extension, you should browse to `about:config` and change the value of `extensions.update.interval` from `86400` to `120`, which is apparently the minimum supported value. (If you set it to less than `120`, update checks will only occur every 2 minutes.) While you're in there, verify that `extensions.update.enabled` is set to its default value of `true`. Relaunch Firefox after making any changes.

If your extension does not update as expected, open the console: **Tools > Browser Tools > Browser Console**, filter for the name of your extension or update URL, and see if there are any errors logged. If you see an error indicating that the downloaded file hash … did not match provided hash …, look up for the previous `GET` of your extension. If it indicates that the download time was around zero milliseconds, for example `[HTTP/1.1 200 OK 0ms]`, Firefox may have used a cached download, which might be your prior version if you just recently uploaded a new version, and this may explain the hash mismatch.

{% endcapture %}
{% include modules/one-column.liquid,
  id: "testing-automatic-updating"
  content: content
%}

<!-- END: Content with Table of Contents -->


