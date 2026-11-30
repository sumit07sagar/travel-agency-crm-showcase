# Travel Agency CRM — from ad click to issued ticket

A custom CRM built for **Metairfare**, an online travel agency selling flights
across Meta, Google and TikTok ad campaigns. It replaces the usual pile of
spreadsheets, inbox rules and WhatsApp threads with one system that follows a
lead from the ad click through to an issued ticket — and then keeps the
relationship warm for the next trip.

This repository is a **showcase**. It describes the system and the decisions
behind it. The source lives in a private repository.

![Capture, route, work, close, retain](loop.jpg)

---

## The problem it solves

An agency running paid acquisition has a specific failure mode. Leads arrive
faster than anyone can call them, they land in five different places, and
nobody can say which campaign actually paid for itself. Agents work from
memory. A quote given on Tuesday is gone by Friday.

The loop the CRM closes:

**Capture** → every enquiry lands in one queue with its attribution attached
**Route** → it is assigned to an agent, with an owner and a status from minute one
**Work** → quotes, holds, follow-ups and passenger details live on the record
**Close** → the booking is priced, the ticket is issued, the margin is recorded
**Retain** → the customer stays in the system for the next trip

---

## What it does

**Lead capture with attribution intact.** Website forms and WhatsApp click-outs
write into a dedicated leads table that keeps `gclid`, landing page, referrer
and the WhatsApp number that was clicked. When someone asks which campaign
produced a sale, the answer is in the record rather than in a reconstruction.

**A pipeline, not an inbox.** Enquiries move through New → Quoted → Hold →
Sold → Lost. Every one has an assigned agent; unassigned work is visible as
its own queue rather than quietly rotting.

**Bookings and ticketing.** Multi-segment and multi-city itineraries, PNR
creation, passenger records, suppliers, payment proof, invoices and ticket
issue — with topline, cost and gross profit margin computed server-side so the
number cannot be talked into being something else.

**Abandoned-booking recovery.** Bookings that stall get their own queue,
reminder emails and comment history, so a half-finished sale is a task rather
than a loss.

**Reporting that answers business questions.** Daily and rolling-quarter GPM,
status mix, top routes by margin, agent leaderboard, conversion funnel, and a
birthday list for re-engagement.

**Roles that hold.** Agent, manager and admin scopes are enforced on the
server through a permission layer, not hidden in the interface. An agent sees
their own book; a manager sees everything plus reports.

---

## How it is built

| Layer | Choice | Why |
|---|---|---|
| API | Laravel 11, PHP 8.2 | The agency already ran Laravel; the booking engine was reused rather than rewritten |
| Front end | React 18 + Vite, React Router | A single-page back office replacing ~7 separate legacy screens with one filtered list |
| Database | MySQL | Existing data, migrated in place |
| Auth | JWT (`tymon/jwt-auth`) | Already in use for the customer-facing API; extended to staff |
| Permissions | `spatie/laravel-permission` | Role and permission scoping enforced server-side |
| Exports | `maatwebsite/excel`, `laravel-dompdf` | Customer exports and PDF invoices |

The front end talks to the API through a documented contract with stable
request and response shapes — lists return `{ data, meta }`, single records
return `{ data }`, errors return `{ error: { code, message, fields } }`. That
contract was written **before** the rewrite began, which is what made it
possible to replace the legacy screens incrementally instead of in one risky
cutover.

### Three repositories

| Repository | Contents |
|---|---|
| CRM API | Laravel back office: leads, agents, bookings, ticketing, reports |
| CRM front end | React + Vite single-page app for staff |
| Public site | Laravel marketing site: route pages, SEO, enquiry capture |

---

## Design decisions worth naming

**Attribution is a column, not a report.** Storing `gclid`, landing page and
referrer on the lead row itself means campaign performance is a query, not a
reconciliation project across three tools.

**Margin is computed server-side.** GPM is derived from topline and cost on
the server. No client-side arithmetic, no editable total.

**A new table instead of a bent one.** The web-leads table was added as an
isolated table rather than overloading the existing enquiries table — new
capture could ship without risking the data the business already ran on.

**The legacy app kept running throughout.** The React back office was built
against the same API the old Blade screens used, so the two coexisted while
screens moved across one at a time.

---

## Status

In production, used daily by the agency's sales team, and actively developed.

**Recent releases (Nov 2026)**
- Retention: an upcoming-birthdays list with one-click wish emails.
- Agent alerts for customers with missing details.
- A marketing dashboard with lead-source analytics for admins.
- A Web Leads → Bookings hand-off with lead status kept in sync with the booking.
- **Ad platforms wired to the CRM:** Google Ads and Meta Ads receive Website Lead, Qualified Lead and Booking Sold events with values, and Meta builds lookalikes from sold customers.
- **AI auto-calling:** every new lead is called within minutes, agent first with an AI voice agent as backup.

**November 2026 outcome:** 402 leads (+107% month on month), cost per lead −33%, 78% of ad leads moved into Bookings.

Delivery runs on a shared tracker: **185 work items logged, 159 shipped (86%)**.

---

*Built by [Growth100X](https://growth100x.com). If you run a travel agency, a
clinic or any business where leads arrive from ads and have to be worked by
people, this is the shape of system I build.* Contact: [sumit@growth100x.in](mailto:sumit@growth100x.in)
