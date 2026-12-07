# PayStation for MyBill

Cards, mobile wallets and internet banking in Bangladesh through PayStation, with IPN for successful payments.

This is the official PayStation payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- PayStation website: https://paystation.com.bd
- PayStation API documentation: https://paystation.com.bd/documentation

## What it does

- Signed webhook notifications

## Supported currencies

BDT

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **PayStation** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the PayStation credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant ID | text | Yes |
| Password | password | Yes |
| Gateway charge paid by | select | No |

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-paystation/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
