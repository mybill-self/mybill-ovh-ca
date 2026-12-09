# OVHcloud Canada for MyBill

OVHcloud dedicated servers and VPS on the Canada / US API (ovh.ca).

This is the official OVHcloud Canada infrastructure provider for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- OVHcloud Canada website: https://www.ovhcloud.com

## Server types

OVHcloud Canada supports dedicated servers and VPS through MyBill.

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **OVHcloud Canada** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the OVHcloud Canada credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Application Key | text | Yes |
| Application Secret | password | Yes |
| Consumer Key | password | Yes |

- **Application Key** — Shown on the OVHcloud token page after you create the keys.
- **Application Secret** — Shown only once. Stored encrypted.
- **Consumer Key** — Stored encrypted. Leave as-is to keep the saved value.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-ovh-ca/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
