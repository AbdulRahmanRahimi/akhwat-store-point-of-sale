# Akhwat Store: Offline Point of Sale & Stock System

> **Client project** · Built by **Abdul Rahman Rahimi** ([Rahimi Tech Solution](https://github.com/AbdulRahmanRahimi)) · The source code is private to the client.

An offline Windows point-of-sale and stock system for the store of **Akhwat Group**, a veterinary medicine manufacturer in Jalalabad, Afghanistan, where the company sells its finished goods to shops and other customers. Everything runs on one computer with an embedded database: no internet connection and no database server are needed.

It complements the company's [production and inventory system](https://github.com/AbdulRahmanRahimi/akhwat-group-production-inventory).

## Features

**The till**, a full-screen checkout for cashiers:

- **Sell**: scan a barcode or search, big item rows with + / −, a customer and a discount, then **Cash** or **On account**, and the receipt in one tap
- **Cash in one tap**: the total is shown big, with nothing to type and no change to work out. Tap the total to take less now and put the rest on the customer's account.
- **Price check**: scan an item to see its price, the stock that has not expired, and its batches with expiry dates
- **Today's receipts** and **customer payments** at the counter

**The back office**, for admins:

- **Dashboard**: today's and this month's sales, cash in, profit, customer balances, stock value, low stock, expiry and suppliers to pay
- **Products and stock** by batch, with expiry dates, receiving goods, adjustments and a full stock card per product
- **Customer accounts** with statements, payments and opening balances for debts from before the system
- **Customer incentives**: a percentage, a fixed amount or both, owed to the customer and paid out later, never printed on the receipt
- **Supplier accounts**: stock received goes on the supplier's account, with payments, credit, opening balances and statements
- **Returns** that go back to the batches the items came from
- **Expenses**: rent, electricity, salaries, transport and more
- **Reports**: sales, cost of goods, gross and net profit, by product, by day and by expense category
- **Profit partners**: the net profit is shared between two partners (70 % and 30 % to start), and every profit card shows each partner's part
- **Admin and cashier logins**, and a backup to a file

## Engineering highlights

- **Works fully offline.** An Electron desktop app with an embedded SQLite database and its own local API, installed with a normal Windows installer.
- **Two editions**: one for Windows 10/11 (64-bit), and one for older Windows 7 (32-bit) store computers that runs SQLite in WebAssembly.
- **Money is stored in whole cents**, with no floating point anywhere.
- **Stock is a ledger of movements.** On-hand stock is always calculated, never typed in. Sales take the **earliest expiry first** and never sell expired stock.
- **Profit uses the real cost of the batches sold**, and the two partners' parts always add up to the net profit exactly.
- **The database refuses** negative stock, edits or deletes of posted records, and totals that do not add up.
- **Automated business-rule tests** that run against the packaged app.

## Tech stack

| Layer | Tools |
|---|---|
| Desktop | Electron (Windows installer), with a Windows 7 32-bit edition |
| Frontend | React 19, Vite, Tailwind CSS 4, Radix UI, TanStack Query |
| Local API | Express 5 with zod validation, inside the desktop app |
| Database | SQLite (libSQL), and sql.js on Windows 7 |

---

Designed, built and deployed by **Abdul Rahman Rahimi**.
