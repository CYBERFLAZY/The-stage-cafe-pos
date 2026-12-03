# The Stage Cafe & Cake Bar — URY POS setup pack

## Requested order types
Enable these five URY Order Types:
1. **Dine In** — customer details are optional; choose a dining table (Table 1–20, Ram, Varenda).
2. **Take Away** — customer name and mobile number required.
3. **Pickup** — customer name and mobile number required.
4. **Delivery** — customer name, mobile number and delivery address required.
5. **PickMe** — customer name, mobile number and delivery address or PickMe order reference required. Configure PickMe as an aggregator with its own customer profile, selling price list and payment mode.

For every order type except Dine In, collect customer details before confirming the order. For PickMe, also record the PickMe order ID/reference where available.

## Files in this setup folder
- `the_stage_configuration.json` — restaurant, devices, printer and order-type setup specification.
- `tables.csv` — Table 1–20, Ram and Varenda.
- `order_types.csv` — order types and customer-detail requirements.
- `menu_import_template.csv` — blank menu template; fill in actual item names and prices.

## Important implementation note
The uploaded URY V2 ZIP is ERPNext/Frappe source code, not a standalone HTML app or a preconfigured database. The configuration files in this folder are setup instructions/templates; they do not automatically create database records or enforce required customer fields.

The upstream URY `SETUP.md` says order types are dynamic: add them in the **URY Order Type** list and they populate POS/KDS order-type controls. It also documents branch Aggregator Settings (Customer, Selling Price List, Mode of Payment) and Take Away order flow with customer details. Configure and test each order type in the live ERPNext/URY site. If the UI does not provide a mandatory-field rule for Pickup/Delivery/PickMe, a developer must add validation before live use.

## Server installation
URY requires an ERPNext/Frappe bench and site. Follow the included upstream `ury-version-2/INSTALLATION.md` and `SETUP.md`. A Windows 10 desktop is not automatically a supported native Frappe Bench target; choose a supported server deployment method first.

## Printer and devices
- Server: Windows 10 desktop (deployment approach still needs selection).
- Order taking: Android phone.
- Printers: Saga WP-A1, 80 mm, Wi-Fi/network. Compatibility and print method must be verified on the actual network.
- URY V2 feature notes describe V2 as desktop/cashier oriented; the upstream docs identify `/urypos/Table` for mobile order-taking.

## Before going live
Test each of the five order types, required customer fields, kitchen KOT routing, 80 mm bill printing, payment modes and backups. Never use real customer data in test orders.
