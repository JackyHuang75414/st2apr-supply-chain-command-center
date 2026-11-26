# Supply Chain Command Center — Solvana Pharma

**Course:** ST2APR — Advanced Programming, 2026-27 (EFREI Paris)
**Project type:** Joint Information Systems Modeling (ISM) + Advanced Programming team project
**Deadline:** 20 January 2027, 23:59 (final repository and all deliverables)

> A real-time supply chain command center for a fictional pharmaceutical distributor:
> one trustworthy view of stock per site and per batch, a recommended way to ship every
> order, end-to-end batch traceability (including recalls), and proactive alerts.

## Team

| Member | GitHub | Role |
|---|---|---|
| Yuhao Huang | [@JackyHuang75414](https://github.com/JackyHuang75414) | TBD |
| _to be completed_ | | |

## Table of contents

- [Context](#context)
- [Scope](#scope)
- [Architecture and tech stack](#architecture-and-tech-stack)
- [Repository layout](#repository-layout)
- [Getting started](#getting-started)
- [Documentation](#documentation)
- [Deadlines](#deadlines)

## Context

Solvana Pharma does not manufacture medicines: it receives them from a handful of
suppliers, stores them in regional distribution centres (some temperature-controlled),
and delivers them to pharmacies, hospitals and — through an online prescription channel —
to patients. Every unit carries a batch number and an expiry date.

Today stock and orders live in a patchwork of tools and spreadsheets, online and
in-pharmacy demand are reconciled only at the end of the day, transport is decided by
phone and e-mail, and expiry dates are tracked site by site. The result: no single
trustworthy view of stock, avoidable waste, and no fast way to trace a batch when a
quality problem appears.

The Information Systems Modeling students produced the design (use cases, sequence
diagrams, class model, HMI prototypes). Our role is the **development team**: implement
that design faithfully, challenge it where it is incomplete or ambiguous, and justify
every technical choice.

## Scope

### Mandatory features

| # | Feature | Summary |
|---|---|---|
| F1 | Users, roles and access | Five profiles (Administrator, Regional Planner, Pharmacist / Site Manager, Regulatory / Quality Officer, Supplier / Carrier Partner), each restricted to its role and site or region; the Administrator manages accounts and reference data (sites, products, batches, suppliers, transport options). |
| F2 | Stock visibility | One always-current view of stock per site and per batch (quantity, expiry date, status), stock movements, plus a minimal dashboard with 3–4 indicators chosen and justified by the team. |
| F3 | Shipment management | Every order planned and followed with a recommended transport option balancing cost, delivery time and cold chain, drawing first on the stock closest to expiry; sites and suppliers can consult their orders and incoming deliveries. |
| F4 | Batch traceability and recall | Trace a batch across the whole network, list every site that received it, handle a quality issue, trigger a network-wide recall. |
| F5 | Proactive alerts | Timely notifications about low stock and batches nearing expiry, with thresholds defined and documented by the team. |
| F6 | Retiring the old tracking tool | Retire the legacy tool while proving the reports and processes that still depend on it keep working. |

### Optional features (bonus)

A bonus is awarded when a **set of 3** optional features is fully implemented. Candidates
from the brief: smart replenishment, a single shared stock pool across channels, review
and adjustment of the transport recommendation, cold-chain monitoring, AI-assisted
forecasting and a conversational assistant, environmental-footprint indicator per
shipment, simulation mode, multilingual interface, restricted external partner access.

## Architecture and tech stack

| Layer | Choice | Note |
|---|---|---|
| Backend | **Spring Boot (imposed)** | REST API with the layered architecture practised in the workshop: controller → service → repository, business rules outside the controllers. |
| Frontend | Free | Any framework or language, as long as it consumes our API. |
| Database, tooling, delivery, hosting | Free | Justify and prove relevance and consistency of every choice (see the design change log in `Report.md`). |

Backend expectations from the course: RESTful resources with plural nouns and correct
HTTP verbs and status codes, a layered structure, centralised error handling with custom
exceptions, input validation at the entrance, no stack trace ever sent to a client, Clean
Code and S.O.L.I.D. where applicable (and an explanation where not).

## Repository layout

```
supply-chain-command-center/
├── README.md            # this file
├── Report.md            # graded report (deliverable 8.1) — to be written
├── docs/
│   ├── design/          # ISM design package: use cases, sequence diagrams, class model, HMI
│   └── architecture/    # architecture diagram and design change log
├── backend/             # Spring Boot REST API (to be scaffolded)
└── frontend/            # web client (to be scaffolded)
```

## Getting started

_To be completed once the backend module is scaffolded._

## Documentation

| Document | Location |
|---|---|
| Graded report | [`Report.md`](Report.md) |
| ISM design package | [`docs/design/`](docs/design/) |
| Architecture and design change log | [`docs/architecture/`](docs/architecture/) |

## Deadlines

| Milestone | Date |
|---|---|
| Spring Boot MCT (individual, end of S3) | — |
| Intermediate repository (solo workshop) | 26 November 2026, 23:59 |
| Final repository and all deliverables | **20 January 2027, 23:59** |
| Final defences (jury) | Session 8, schedule on Moodle |

## Working agreement

- English for interactions, documents and video.
- The repository stays **public and accessible to the teacher at all times** — he may check it at random.
- AI may help us learn: analysis, debugging, HTML/CSS/JS/TS, test scenarios. It must **not** generate our backend project code (controllers, services, repositories, entities, business logic).
