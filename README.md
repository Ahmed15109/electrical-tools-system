<h1 align="center">Electrical Tools Management System</h1>

<p align="center">
  <strong>An Arabic, offline-first Windows app for an electrical-tools shop: stock, cash and installment sales, suppliers and the cash box in one place.</strong>
</p>

<p align="center">
  <img alt="Electron" src="https://img.shields.io/badge/Electron-33-47848F?logo=electron&logoColor=white" />
  <img alt="React 19" src="https://img.shields.io/badge/React-19-149ECA?logo=react&logoColor=white" />
  <img alt="Vite" src="https://img.shields.io/badge/Vite-8-646CFF?logo=vite&logoColor=white" />
  <img alt="Node.js" src="https://img.shields.io/badge/Node.js-Express%205-339933?logo=nodedotjs&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-Sequelize-003B57?logo=sqlite&logoColor=white" />
  <img alt="Arabic RTL" src="https://img.shields.io/badge/UI-Arabic%20RTL-146b49" />
</p>

<p align="center">
  <a href="#highlights">Highlights</a> ·
  <a href="#features">Features</a> ·
  <a href="#architecture">Architecture</a> ·
  <a href="#run-locally">Run locally</a> ·
  <a href="#next-steps">Next steps</a>
</p>

---

## Overview

Small shops often track stock, installment plans, customer debts, supplier balances and cash in notebooks or scattered spreadsheets. This desktop app keeps all of it in one local SQLite database and applies every sale, collection and purchase to stock and cash in the same transaction. It needs no internet connection and no server.

Designed and built by **Ahmed Abdelmonem**.

## Highlights

- **One business layer, two doors.** The same Node.js controllers serve the Electron app (through IPC) and a standalone Express API.
- **Exact money.** Amounts are stored as whole piastres and interest as basis points, with `BigInt` rounding, so installment plans always add up.
- **Nothing gets out of sync.** Sales, purchases, collections and supplier payments run in Sequelize transactions; cancelling a sale returns the stock, reverses the cash and keeps the record as cancelled.
- **Locked-down desktop shell.** Context isolation on, Node integration off in the renderer, and a preload bridge that exposes only a fixed list of operations.
- **Backups built in.** Manual backup and restore, plus automatic monthly backups with retention.

## Features

| Module | What it does |
|---|---|
| **Dashboard** | Customers, sales, cash balance, collections and overdue installments at a glance; recent activity; quick installment calculator |
| **Products** | Products, categories, prices and stock; stock goes down on sale, back up on cancellation, up on purchase |
| **Customers** | Search, profile, opening balance, phone and national-ID checks, transaction history and running statement |
| **Sales** | Cash or installments, down payment, interest and term, price override per sale, any business date, history filters |
| **Installments** | Schedules by customer and invoice; pending, partial, paid and overdue; full or partial collection; undo the last payment with a reason; Excel export |
| **Suppliers and purchases** | Multi-line purchase invoices, amount paid and balance, supplier payments, supplier statements as PDF |
| **Cash box** | One ledger of all money in and out by source, manual expenses and deposits, filters, and a balance check against the ledger |
| **Reports and backup** | A4 PDF statements, Excel export, backup and restore, automatic backups, guarded system reset |
| **Desktop** | Right-to-left Arabic UI, dark and light themes, splash screen, single running instance |

## Architecture

```mermaid
flowchart LR
    R["React renderer<br/>Arabic RTL"] --> P["Preload bridge<br/>fixed window.api"]
    P --> I["Electron IPC handlers"]
    E["Express routes<br/>(optional HTTP API)"] --> C
    I --> C["Node.js controllers<br/>business rules"]
    C --> S["Sequelize models<br/>transactions"]
    S --> D[("SQLite")]
    I --> F["Backup · files · PDF · settings"]
```

```mermaid
erDiagram
    CUSTOMER ||--o{ SALE : places
    CUSTOMER ||--o{ INSTALLMENT : owes
    CUSTOMER ||--o{ PAYMENT : makes
    SALE ||--o{ INSTALLMENT : schedules
    SALE ||--o{ PAYMENT : records
    INSTALLMENT ||--o{ PAYMENT : receives
    SUPPLIER ||--o{ PURCHASE : supplies
    PURCHASE ||--|{ PURCHASE_ITEM : contains
    PRODUCT ||--o{ PURCHASE_ITEM : references
    SUPPLIER ||--o{ SUPPLIER_PAYMENT : receives
    PURCHASE ||--o{ SUPPLIER_PAYMENT : settles
```

- **Ten models:** Customer, Product, Sale, Installment, Payment, SystemVault, Supplier, Purchase, PurchaseItem, SupplierPayment.
- **Where data lives:** `database.db` in the project folder during development; `%APPDATA%\system_app\database.db` in the installed app.
- **Deletes are guarded:** foreign keys use `RESTRICT`, and controllers refuse to delete products, customers or suppliers that have history.
- **Startup:** checks the database, runs idempotent schema checks, adds missing tables without `alter` or `force`, then runs `VACUUM`.

## Tech stack

| Layer | Technology |
|---|---|
| Desktop | Electron 33, Electron Forge with a Squirrel installer for Windows |
| Front end | React 19, React Router 7 (hash routing), Vite 8, Lucide icons, React Hot Toast |
| Back end | Node.js, Express 5 (optional HTTP adapter) |
| Data | Sequelize 6, SQLite 3, electron-store for settings |
| Export | Electron `printToPDF` for statements, SheetJS for Excel |

## Run locally

Requires Node.js 20.19+ or 22.12+ and Windows for the installer.

```bash
git clone https://github.com/Ahmed15109/electrical-tools-system.git
cd electrical-tools-system
npm ci
npm ci --prefix client

npm run app:dev      # starts Vite and opens the desktop app
```

Build the Windows installer (output goes to `out/`):

```bash
npm run app:build
```

Optional `.env` values: `PORT` for the standalone Express API (`npm run server`), and `RESET_SECRET` to change the confirmation code for a full system reset. Keep `.env` local.

> [!IMPORTANT]
> The app has no sign-in, and the Express API has no authentication and allows CORS. Use it on a trusted computer only, and never expose the API to a network.

## Project structure

```text
client/src/
  pages/         Business screens
  components/    Forms, tables and shared UI
  hooks/         Search, autocomplete and theme hooks
  services/      Renderer-to-IPC API adapter
src/
  controllers/   Business rules shared by IPC and Express
  models/        Sequelize models and associations
  ipc/           Data, backup, file and PDF handlers
  routes/        Express routes
  config/        Database path, startup checks and settings
  services/      Automatic backups
main.js          Electron main process
preload.js       Context-isolated bridge
server.js        Standalone Express API
```

## Next steps

- Automated tests: controller unit tests, SQLite integration tests, Electron end-to-end tests, and CI. Today only linting and the builds are checked.
- Versioned migrations instead of startup schema checks.
- Store sale lines in their own table while keeping the invoice snapshot.
- Optional sign-in, roles, audit history and database encryption for shops where several people share the computer. None of these exist today.
- Code signing and automatic updates.

## License and contact

`package.json` declares the ISC license; a full `LICENSE` file is not included yet.

**Ahmed Abdelmonem**: [GitHub](https://github.com/Ahmed15109) · [LinkedIn](https://www.linkedin.com/in/ahmed-abdelmonem-2a43b824a)
