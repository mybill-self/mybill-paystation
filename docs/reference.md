# PayStation integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `paystation`
- Class: `Modules\PaymentGateways\Paystation\PaystationGateway`
- Installed path: `modules/payment-gateways/paystation/PaystationGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `merchant_id` (text), required — Merchant ID
- `password` (password), required — Password
- `pay_with_charge` (select) — Gateway charge paid by

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
