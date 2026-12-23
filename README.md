# Matthew Robin

**Senior Full Stack & IT Systems Consultant** — San Francisco Bay Area

I build the systems small organizations actually run on: staff CRMs, scheduling and intake pipelines, automated reporting, and the networks those tools sit on. Previously a software engineer at YouTube and Google.

Most small and mid-size organizations do not have a broken software problem or a broken network problem. They have both, from different vendors, and nobody who owns the whole picture. That is the gap I work in: diagnose the infrastructure, ship the application, and leave staff able to operate it.

---

## What I take on

**Custom internal systems** — Client and case management, intake and scheduling pipelines, staff portals, document workflows, and the reporting that funders and owners ask for. Django/DRF, Vue, React, TypeScript, Postgres.

**Legacy network and infrastructure** — Ubiquiti and Meraki deployment, VLAN and subnet cleanup, DNS/DHCP, endpoint rollout, and connectivity in older wired buildings that were never documented.

**Reporting automation** — Replacing the spreadsheet-and-copy-paste cycle with scheduled jobs that produce the file someone actually has to submit.

---

## Proof of work

### [Client Services Management System](https://github.com/mrobin88/mhhClient) — production, Mission Hiring Hall

A staff application that runs the daily operations of a San Francisco workforce nonprofit: client intake, case notes, class scheduling and rosters, document collection, SMS outreach, and funder reporting.

- 22 Django models across 59 migrations, 85 API routes, 54 Vue 3 components, 196 backend tests
- Multi-program data model covering Pit Stop, CityBuild, CAPSA, and security guard card training
- SSN and identity fields stored with application-level encryption, not just database access control
- Public kiosk check-in, worker time punch, and incident reporting for field staff
- SMS campaigns with administrator approval before anything sends, plus an inbound reply webhook
- Report packages generated as print-ready PDFs and CSVs: impact, client outcomes, workforce inventory, manager operations, Pit Stop hours, missing-document audits

The organization had been tracking this work on paper tally sheets and disconnected spreadsheets. It now has one system of record, and staff were given documentation to run it without me.

### [Build Connect](https://github.com/mrobin88/CityBuildConnect) — construction hiring network

A two-sided hiring platform for the trades: worker profiles with verified certifications and work portfolios, employer job postings, an application pipeline from interested through hired, and messaging that stays locked until both sides opt in.

Next.js 14 App Router, 13 Prisma models, 26 API routes, NextAuth, Postgres, Azure Blob Storage, transactional email with verification and password reset. Deployed to Azure App Service with a documented, repeatable pipeline.

### [CheckIn](https://github.com/mrobin88/checkin-app) — location-based social app

React 18, TypeScript, and Supabase with realtime data, MapLibre maps over OpenStreetMap, geohash-based proximity, and anti-spoof location checks. Installable PWA, roughly 6,800 lines of application code, built end to end.

### [TaskAsk](https://taskask.app) — internal request tracking, live product

A ticketing product for small teams who need request tracking without a Jira implementation project. Django REST backend, React frontend, Azure Static Web Apps and App Service, Slack slash-command intake, public request links for people outside the organization, and a no-signup demo sandbox.

---

## Background

**Software Engineer, YouTube** — internal tooling and partner-facing reporting on Google's internal stack. Designed a dynamic reporting email covering live chat, stickers, Shorts, and engagement that supported global creator programs across roughly 50,000 large partner channels.

**Software Engineer, Google** — built and operated data pipelines that automated server resource allocation across a global fleet, including capacity trading and reliability work on a mission-critical provisioning service.

**IT & Systems Consultant, Mission Language and Vocational School** — technology operations for a multi-organization community workspace: endpoint deployment, identity, DNS/DHCP and subnet repair, Ubiquiti and Meraki infrastructure, plus internal client portal development.

**IT Specialist, Peer Resources** — technology operations for an education nonprofit with no internal engineering team.

---

## Stack

`Python` `Django` `Django REST Framework` `TypeScript` `React` `Vue 3` `Next.js` `Node.js`
`PostgreSQL` `Supabase` `Azure` `Docker` `Ubiquiti` `Meraki` `GitHub Actions`

---

## Working together

Available for fixed-scope projects and ongoing consulting engagements with Bay Area organizations: medical and dental practices, law firms, construction and trades companies, and local agencies.

Typical engagement starts with a short paid assessment: what is actually broken, what it costs you per month, and what a fix looks like in scope and price. No retainer required to get that answer.

- Email: ratthewrobin@gmail.com
- LinkedIn: [in/matthew-robin](https://www.linkedin.com/in/matthew-robin)
