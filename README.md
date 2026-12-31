# Mobile Payroll

![Odoo 17.0](https://img.shields.io/badge/Odoo-17.0-714B67) ![License LGPL-3](https://img.shields.io/badge/license-LGPL--3-blue) ![Version 17.0.1.0.0](https://img.shields.io/badge/version-17.0.1.0.0-informational)

> Payslips of employees in the MobileDoo app (Odoo Enterprise payroll or OCA payroll).

Odoo 17 addon of [MobileDoo](https://github.com/MobileDoo) (`mobile_payroll`).

## Overview

Payslips in the MobileDoo app. Employees read their own confirmed payslips; payroll officers look up everybody's. The addon is
**optional**: install it once the company runs payroll in Odoo, with **Odoo Enterprise `hr_payroll`** or the free **OCA `payroll`**
(both keep payslips in `hr.payslip`). Without a payroll module it does nothing, and the `payroll` feature simply does not appear.

## Features

- **My payslips**: period, net pay, earnings and deductions, only for confirmed payslips (`done`, `paid`), never drafts or refunds.
- **All payslips** for payroll officers, filtered by year and searchable, under their normal Odoo rights.
- Detail lines in payslip order with their kind (`earning`, `deduction`, `gross`, `net`, `other`); company-cost lines (`COMP`) and lines
  that do not appear on the payslip are left out.
- **Push** "New payslip" when a payslip is confirmed. The amount is never part of the notification. A scheduled action runs every 15
  minutes; payslips that existed before the module was installed are not announced.

## Requirements

| | |
|---|---|
| Odoo | 17.0 (Community or Enterprise) |
| Odoo modules | `hr` |
| MobileDoo addons | [`mobile_connector`](https://github.com/MobileDoo/mobile_connector/tree/17.0) (same branch) |
| Client | the [MobileDoo](https://github.com/MobileDoo) app for Android and iPhone |

This branch targets **Odoo 17** only; use the branch of your Odoo version.

## Installation

```bash
git clone --branch 17.0 https://github.com/MobileDoo/mobile_payroll.git
git clone --branch 17.0 https://github.com/MobileDoo/mobile_connector.git
# add the cloned folders to addons_path in odoo.conf, then:
odoo -d <database> -i mobile_payroll --stop-after-init
```

The addon is the `mobile_payroll/` folder at the root of the repository, so the repository folder itself can go on `addons_path`.

`mobile_payroll` is **not** installed automatically: install it from *Apps* where the company needs it.

To upgrade after pulling a newer version: `odoo -d <database> -u mobile_payroll --stop-after-init`.

### Full installation guide

Step by step, from the modules to the phones: server configuration, rights, home screens per role, push notifications and an acceptance checklist. [Installation guide](https://mobiledoo.pages.dev/install/) ([PDF](https://mobiledoo.pages.dev/install/MobileDoo-00-Installation-Guide.pdf)), also in Vietnamese: [Hướng dẫn cài đặt](https://mobiledoo.pages.dev/install/vi/).

### User guide

How each person uses the app day to day, one chapter per role (employees, managers, salespeople, warehouse, drivers, field service, factory). For `mobile_payroll`, read chapter **3.1 Employees**: [User guide](https://mobiledoo.pages.dev/guide/#s3-1) ([PDF](https://mobiledoo.pages.dev/guide/MobileDoo-User-Guide.pdf)), also in Vietnamese: [Hướng dẫn sử dụng](https://mobiledoo.pages.dev/guide/vi/) ([PDF](https://mobiledoo.pages.dev/guide/MobileDoo-Huong-dan-su-dung.pdf)).

### Video guides

Short videos of the web and the mobile app, with English and Vietnamese subtitles, in the YouTube playlist [MobileDoo User guide](https://www.youtube.com/watch?v=KxSjWSjO9VM&list=PLKy9BYKGzR5w).

## Get the app and the guides

| Android | iPhone | Video guides | User guide |
|---|---|---|---|
| ![QR code of MobileDoo on Google Play](mobile_payroll/static/description/google-play-qr.png) | ![QR code of MobileDoo on the App Store](mobile_payroll/static/description/app-store-qr.png) | ![QR code of the video guides on YouTube](mobile_payroll/static/description/youtube-qr.png) | ![QR code of the MobileDoo user guide](mobile_payroll/static/description/user-guide-qr.png) |
| [MobileDoo on Google Play](https://play.google.com/store/apps/details?id=com.mobiledoo&hl=en) | [MobileDoo on the App Store](https://apps.apple.com/app/id6825443302) | [Playlist on YouTube](https://www.youtube.com/watch?v=KxSjWSjO9VM&list=PLKy9BYKGzR5w) | [User guide](https://mobiledoo.pages.dev/guide/) |

Scan a code with the camera of the phone, or open its link.

Open the app, scan the QR code of *Settings › Mobile* in Odoo (or type the server address) and sign in with your Odoo account.

## How it works

| Endpoint | Request | Response |
|---|---|---|
| `/payroll/list` | `{"scope": "mine" \| "all", "offset"?, "limit"?, "query"?, "year"?}` | `{records: [Payslip], total}` |
| `/payroll/get` | `{"id"}` | `Payslip` + `lines` + `gross` |

`Payslip`: `id`, `name`, `number`, `employee_id`, `date_from`, `date_to`, `state`, `state_label`, `net` (`null` when the payroll
system has no NET line) and `currency` (`symbol`, `position`, `decimals`).

Models: `mobile.payroll.service` (queries and serialisation) and `mobile.payroll.notice` (remembers which payslips were announced so a
payslip is pushed once).

### Capabilities

| Capability | Granted when |
|---|---|
| `view` | the user has a linked employee (and `hr.payslip` exists) |
| `manage` | the user is a payroll officer or manager (OCA or Enterprise groups) |

## Security

- Employees do not have read access to `hr.payslip` in either payroll system, so `mine` reads with `sudo()` **after** checking that
  the payslip belongs to the caller's employee; the ownership check lives in the search domain.
- `all` runs with the caller's own rights, so Odoo's record rules and companies apply.
- A payslip that does not exist and a payslip of somebody else both answer `403`, so nothing leaks.
- `mobile.payroll.notice` is restricted to system administrators.

## Contributing

Issues and pull requests are welcome. Open pull requests against the branch of the Odoo version you are fixing (this one is `17.0`) and
keep the change inside the `mobile_payroll/` folder.

These repositories are published from MobileDoo's development repository, which remains the source of truth. A merged pull request is
taken back there, and the branches of the other Odoo versions are updated by the maintainers, so a fix is usually welcome even if you can
only test it on one version. `README.md` and `LICENSE` are generated at each release; changes to them are not carried back.

## License

LGPL-3: see [LICENSE](LICENSE).
