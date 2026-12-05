# Fuel station operations platform

A web platform that runs the daily operation of a fuel station in Bucaramanga, Colombia. Workers close their shifts from the phone, the system reconciles each shift against the fuel, gas and card-terminal systems, and the owner gets payroll prep, inventory, credit for companies with online payments, and a customer-service channel in one place. It is in production and people use it every day.

The real repo is private. The code and the data belong to the client, so this one tells the story and leaves the code, screenshots and numbers out.

| | |
|---|---|
| **Role** | Sole developer: requirements with the client, architecture, build, deploy and support |
| **Time** | 7 weeks since October 2026, 150+ commits |
| **Users** | Owner, pump staff, warehouse, office, credit clients and the public |
| **Status** | In production, deployed continuously |

## The problem

The station reconciled every shift by hand. At the end of a shift each worker handed in a paper slip with their numbers, and the owner typed them into an Excel sheet to compare against three systems: the fuel pump software, the gas provider's portal and the card terminal's portal.

That took hours every day, and the mistakes had real consequences. A shortfall calculated wrong became an unfair deduction from a worker's pay, or money lost that nobody noticed. Payroll hours lived on paper, supplier invoices never reached the inventory, certificates expired without warning and the credit ledger was a spreadsheet. Nothing recorded who entered what, or who corrected it.

## What I built

Two pieces: a web app in the cloud, and a robot on the station's PC that downloads the reports from the portals and sends them to the app.

```mermaid
flowchart LR
  W["Workers<br/>(phone)"] --> APP
  O["Owner<br/>(dashboard)"] --> APP
  C["Credit clients<br/>(portal, complaints form)"] --> APP
  APP["Web app<br/>Next.js on Vercel"] --> DB[("MongoDB Atlas")]
  R["Robot on the station PC<br/>Playwright"] -->|"API with its own key"| APP
  R --> P1["Fuel pump software"]
  R --> P2["Gas provider portal"]
  R --> P3["Card terminal portal"]
  BR["Bridge to SQL Server<br/>(inventory and credit ledger)"] -->|"batches over the API"| APP
  APP --> PAY["Wompi<br/>payments and webhooks"]
```

What it does:

1. **Shift close on the phone.** The worker logs in with their ID number, enters hours and the ticket numbers, counts cash by bill and signs with a finger. The app works out on the spot how much they owe and whether there is a shortfall, and asks for acceptance of a deduction only when money is actually missing. If the signal drops it keeps a draft and retries without duplicating.
2. **Automatic reconciliation.** Each shift is built from the closing time of every report and compared against what the worker entered and against the three external systems. The result says who needs to explain a difference and why, with the rule and the amount.
3. **Download robot.** It logs in to the portals, pulls the day's reports and hands them to the API. It runs on a schedule or when the owner asks from the dashboard, and if it fails the dashboard says so and says why.
4. **Owner dashboard.** What needs attention today, sales, shift control, payroll prep, mismatches, inventory, certificates, credit and complaints. It has quick search (Ctrl+K) and exports to Excel using the template the owner already used.
5. **Credit for companies.** Digital contract, payment tranches, interest, and a portal where the client sees their account and pays online.
6. **Public page and complaints form.** Daily fuel prices, services, location, and a petitions-complaints-claims form (PQRS) that returns a ticket number and the legal response deadline, with attachments for electronic invoicing.

## Decisions that mattered

**Never invent money.** The first rule of the system: if a report or a number is missing, no result is calculated. The screen shows what is missing and where it should come from. The reconciliation functions return "missing", not zero, because an invented zero ends as an unfair deduction.

**One formula, one place.** All the money logic (reconciliation, shift grouping, explanations, payroll) lives in pure TypeScript modules with no database and no framework. The screens, the Excel export and the tests all call the same code, so two screens can never disagree about the same day. Each new business rule is explained to the owner with an example, approved, and shipped with its tests. There are 31 check suites.

**The cloud never reaches into the station.** The station PC always makes the call: the robot delivers through an API with its own key, and the SQL Server bridge sends batches. No open ports, no internal systems exposed.

**Security for a shared phone.** Sessions are cookies signed with HMAC. A worker's session is short and closes itself when the shift is sent. Passwords and PINs are hashed with `scrypt`. Sensitive fields in the reports (ID numbers, card numbers) are dropped when the file is read. The complaints form has a per-IP limit and a honeypot field against bots. The Google service account signs its JWT with plain `node:crypto`, no library.

**Deploying with a client who is not technical.** Work happens on a development branch and goes live only when the owner approves. Every release runs through GitHub Actions (types, tests, lint and build) before it reaches Vercel, and if anything fails production stays as it was. Scripts that write data print what they would do first and only act with `--aplicar`.

**Surviving the external portals.** The portals change format, ask for a captcha or stop serving data. One of them moved to a new platform in the middle of the project. So the robot runs separately, manual file upload is always available, and every reader checks the file format before saving anything.

**Designed for the real user.** Buttons of at least 44 px and high contrast so they work in direct sun at the pump, plain-language text, empty states that say what to do, keyboard navigation and ARIA roles, and a layout that goes from a phone to an ultrawide screen.

**Working with AI agents.** For the big jobs I used Claude Code with several agents in parallel, each on different files, and a reviewer model that checked every delivery (diff, types, lint and a visual pass) before the commit. It made the work faster without loosening the quality gate.

## Stack

| Layer | Technology |
|---|---|
| **Frontend** | Next.js 16 (App Router, Server Components, Server Actions), React 19, TypeScript, Tailwind CSS 4 |
| **Backend** | Next.js route handlers and Server Actions, Node.js 22 |
| **Database** | MongoDB Atlas with the official driver; unique indexes to prevent duplicates under concurrency |
| **Automation** | Playwright robot on Windows, polling listener, scheduled tasks |
| **Integrations** | Read-only SQL Server (`mssql`), Google Drive and Sheets (service account), Wompi (payments and webhooks), SMTP and IMAP (`nodemailer`, `imapflow`), an MCP server so the owner can operate the system from an AI assistant |
| **Files** | Own readers for XLS/XLSX, CSV, ZIP and PDF (`xlsx`, `exceljs`, `fflate`, `unpdf`) |
| **Infrastructure** | Vercel, GitHub Actions, MongoDB Atlas |
| **Quality** | Strict TypeScript, ESLint, 31 check suites over pure logic, end-to-end tests with `mongodb-memory-server` |

## Results

- Reconciliation stopped being manual: the reports arrive on their own and the system builds and compares each shift.
- Every explanation request cites its source, the rule and the amount, so there is evidence where there used to be an argument.
- Shifts, payroll, inventory, certificates, credit and customer service are in one place.
- Every correction keeps the previous value, who made it and when.
- Infrastructure cost is close to zero, on the free tiers of Vercel and MongoDB Atlas.
- Delivery documentation is complete: manuals per type of user, architecture, business rules, security, operations and a handover record.

## About this repo

Nothing here is live code. The client's names, figures and data are left out on purpose. If you want to talk through any of the decisions above, the best place is [my GitHub profile](https://github.com/rvpacheco).
