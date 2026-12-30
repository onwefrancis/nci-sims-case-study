# NCI SIMS — Case Study

**A production inventory, batch-expiry and regulatory-compliance platform for a licensed
pharmaceutical distributor.** Designed and built end-to-end by
**[Onwe Francis Chiemerie](https://github.com/onwefrancis)** — Lead Systems Architect,
Product Owner and Principal Builder.

This repository is a **case study, not the source code**: it describes what the system does,
how it is put together, and what was measured. No credentials, no customer records and no
production data live here.

---

## The problem

A pharmaceutical distributor does not simply count stock. Every unit it holds carries three
obligations that ordinary inventory software ignores:

1. **Shelf life.** Stock is not interchangeable — the carton that expires in three weeks and the
   carton that expires in three years are the same product and different risks. Issuing the wrong
   one destroys value; issuing an expired one is a health incident.
2. **Regulatory registration.** A product may only be sold while its NAFDAC registration is live.
   A lapse has to stop a dispatch, and someone has to be able to authorise an exception — on the
   record, with a reason, and with a second signature.
3. **Recall traceability.** When a batch is recalled, the question is not "how much do we have
   left" but "which sales, transfers and stores did this batch reach".

NCI SIMS was built for a group running three subsidiaries and seven production warehouses, where
those three obligations meet in the same warehouse at the same time — and where the staff doing
the work are standing at a shelf with a phone, not sitting at a desk.

---

## Architecture

One deployment, one origin: a React SPA and a Django REST API served together from Vercel, with
PostgreSQL on Supabase. The API is the only thing that touches the database, and it is the only
thing that does stock arithmetic.

```mermaid
flowchart TB
    subgraph users["People"]
        U1["Central warehouse<br/>receiving · dispatch"]
        U2["Retail and subsidiary stores<br/>dispensing · transfers"]
        U3["Management · auditor<br/>reports · approvals"]
    end

    subgraph vercel["Vercel — a single deployment, a single origin"]
        SPA["React + TypeScript SPA<br/>Vite build · strict TS"]
        API["Django 6 REST API<br/>role-based access · 2FA on approvals<br/>one stock service layer"]
        PRINT["A4 print renderer<br/>one letterhead for every document"]
    end

    subgraph supabase["Supabase"]
        PG[("PostgreSQL<br/>transaction pooler :6543 for requests<br/>direct connection :5432 for migrations")]
    end

    subgraph external["External services"]
        WA["Meta WhatsApp Cloud API"]
        RIMS["NAFDAC registry feed (RIMS)"]
    end

    U1 --> SPA
    U2 --> SPA
    U3 --> SPA
    SPA --> API
    SPA --> PRINT
    API --> PG
    API --> RIMS
    API --> WA
    CRON["Weekly cron<br/>Monday 08:00 WAT digest"] --> API
```

A few consequences of that shape, deliberately chosen:

- **Stock arithmetic lives in one place.** Receiving, dispensing, transfers, counts, disposal and
  reversals all go through the same service layer, so a quantity can only change one way. A
  bug in stock is a bug in one module, not in eleven screens.
- **Serverless for real.** Every request is a new client, so the database connection is forced
  short-lived (`CONN_MAX_AGE=0`, server-side cursors disabled) and the app connects through the
  transaction pooler. Migrations take the direct connection, which is what makes deploys
  zero-downtime instead of connection storms.
- **The API is the gate.** Printing, reporting and the WhatsApp digest all read the same
  permission-checked endpoints that the screens read. There is no second path to the data.

---

## The system at work

### Executive overview

![NCI SIMS executive dashboard](screenshots/dashboard.png)

One screen for the group position across subsidiaries: stock value, goods in and out, running-low
products, batches inside the 90-day expiry window, and the items that need a decision today. The
amber banner is the two-factor prompt — the same policy that guards approvals.

### Arrival Gate — the decision before the stock is posted

![Arrival Gate check on a goods received note](screenshots/arrival-gate.png)

Receiving is where bad stock enters a building. Before a goods-received note can be posted, the
Arrival Gate checks every line against shelf-life policy and quantity ordered, and gives the line
one of three verdicts: **passed**, **flagged** (decision needed), or **blocked** (cannot post).
Short deliveries, short expiry and missing documentation are caught here rather than discovered at
a shelf three months later. A blocked line can only move forward through a recorded waiver, with
the reason and the person attached.

### FEFO enforcement on dispatch

![FEFO recommended batch on a dispatch](screenshots/fefo-dispatch.png)

First-expiry-first-out is not a report — it is the default the dispatch form opens on. The system
names the batch that should leave next, states the remaining shelf life and where it is held, and
keeps the rest of the store's lots one click away for the exceptions that genuinely exist.

### WhatsApp Hub — the report that reaches people

![WhatsApp Hub and the executive digest preview](screenshots/whatsapp-hub.png)

Management rarely logs in. The same digest that the scheduler sends on Monday morning can be
previewed, scoped and sent from the hub — dispatches and revenue, receipts and arrivals, cash
expiring within six months, low-stock reorder alerts and pending approvals, rendered the way it
will arrive in the chat.

### Executive stock report, on the universal letterhead

![Executive Stock Report printed on the letterhead](screenshots/executive-stock-report.png)

Every printable document — executive reports, goods-received notes, waybills, statements, stock
cards, disposal and recall notices — is rendered by one letterhead component, so paper is
consistent by construction rather than by discipline. The sheet carries its own provenance: who
prepared it, what the ledger said at the moment it was printed, and the reminder that the ledger,
not the paper, remains the authority.

> Captured against a seeded demonstration dataset, not the client's live books.

---

## What is inside the platform

The system is **18 modules** across **three subsidiaries**, covering:

| Group | Modules |
|---|---|
| Inventory | Stock records · stock ledger · products & pricing · batches & expiry · warehouses · goods received notes · stock transfers · stock adjustments · dispatches |
| Compliance | Arrival Gate · QA quarantine & hold · NAFDAC batch recall · RIMS registration gate · stock audit · velocity & restock |
| Operations | Sales & dispensing · suppliers & customers · floor scanner · reports & printing · WhatsApp Hub & scheduled digest · users, roles & two-factor |

Every module reads and writes the same ledger, which is why the reports can be trusted: the
stock card, the valuation and the expiry exposure are views of one record, not three
reconciliations.

---

## Engineering decisions worth naming

- **One stock service layer.** All quantity changes run through transactional service functions
  that validate before they write, so a failed movement leaves no partial ledger entries.
- **The registration gate has a governed escape hatch.** A dispatch against a product whose
  registration has lapsed is refused — unless an authorised approver countersigns an override with
  a reason. That override requires an approver role *and* a second factor, and it is written onto
  the transaction permanently.
- **FEFO, honoured end to end.** Transfers without a named batch draw from lots in expiry order
  and settle per lot; a short receipt takes the lost units off the specific lot they left, so the
  shelf, the batch and the product total always agree.
- **Recall is a state, not a document.** Marking a batch recalled follows it into every downstream
  sale, transfer and report, and produces the trace that answers "where did this batch go".
- **Paper and screen from the same truth.** Every printable document renders from the API response
  the screen renders from.
- **Failure answers are an answer.** Negative paths return a specific 4xx with a message a
  warehouse clerk can act on — never a stack trace, never a silent success.

---

## Verified quality

| Measure | Result |
|---|---|
| Automated backend tests | **806** Django tests, all passing |
| Browser acceptance gates | **442** Playwright gates across desktop and mobile viewports |
| Database migrations | 35 migrations, applied on every deploy, **zero-downtime** |
| Frontend type safety | Strict TypeScript build, no `any` escape hatches in app code |
| Security & integrity audit | **8 findings** — 6 fixed with named regression tests, 2 verified already correct |
| Interface coverage | 1280 / 1024 / 768 / 390 / 320 px, print, and no-JS boot states |
| Staff enablement | 28-slide visual training guide captured from the running app |

The browser gates are not smoke tests: they assert render, acceptance flows, recovery from a
failed boot, network policy, draft persistence, layout at every breakpoint, and URL behaviour —
the same things a person would check by hand, run on every pull request.

The security and integrity audit was adversarial: each finding was written as an executable probe
against the deployed branch *before* any fix, and a fix was only accepted if the probe failed
before it and passed after. The six real defects — a movement that could be born approved, expired
stock sold through a batch-less fallback, an unqualified countersignature, a short receipt
desyncing batch from shelf, a split-transfer reversal touching lots it should not, and a 500 on a
batch-less adjustment — are now regression-locked.

---

## Delivery credits

| Role | Person |
|---|---|
| **Lead Systems Architect, Product Owner & Principal Builder — ~90% of delivery** | **[Onwe Francis Chiemerie](https://github.com/onwefrancis)** ([@onwefrancis](https://github.com/onwefrancis)) — V2 architecture; the 18-module inventory and compliance platform; the Arrival Gate; FEFO enforcement; NAFDAC Batch Recall; the RIMS integration; the Universal Print Letterhead system; the WhatsApp Hub and Monday cron automation; CI/QA hardening (806 backend tests, 442 browser gates); the 28-slide Staff Visual Training Guide |
| **Repository & Cloud Infrastructure Host** | **[Ajibola](https://github.com/aj1bo1a)** ([@aj1bo1a](https://github.com/aj1bo1a)) — initial repository provisioning and the GitHub / Vercel / Supabase hosting setup |

---

## Scope & confidentiality

This repository intentionally contains **no source code, no credentials, no API keys, no database
connection strings and no customer, supplier or patient records.** The screenshots were captured
against a seeded demonstration dataset. The client's live system, its data and its commercial
figures are not published here.

If you want to talk about the architecture, the delivery approach or a similar build:

- Lead architect: [@onwefrancis](https://github.com/onwefrancis) — open an issue on this
  repository.

---

<sub>NCI SIMS — Stock Inventory Management System. Case study prepared by Onwe Francis Chiemerie.
Architecture, metrics and screenshots describe the system as delivered; no client data is
reproduced.</sub>
