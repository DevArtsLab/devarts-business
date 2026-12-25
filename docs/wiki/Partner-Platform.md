# Partner Platform

> Status: **draft** (Linear DEV-180). Partner-facing one-pager.
> Maturity labels: **live** = in production; **pilot** = working, limited
> users; **building** = in development; **planned** = designed, not built.

## What DevArts Lab is

A software lab that takes a problem from idea to production through one
shared pipeline. Every project, whether for a partner or a lab product, runs on
the same rules, templates, AI-assisted build pipeline, hosting, and quality
checks. Identity and mission: [[Business Overview]].

## How the platform works

| Layer | What it gives a partner | Maturity |
|---|---|---|
| Governance | Written decisions, security model, data and privacy rules applied to every project | live |
| Identity and secrets | Separate configuration per partner; credentials never in code or student workspaces | live |
| Scaffolding | Every project starts from the same template, agent rules, and skill library | live |
| Software factory | Request -> triage -> plan -> build -> independent review -> reviewed pull request | pilot |
| Hosting and delivery | Own subdomain per partner or product; docs, data, mail, media | live (core) / building (per-partner tenancy) |
| Quality and ops | Recorded visual QA, dependency and CI audits, drift checks | live |
| Products and solutions | Ready solutions adapted to the partner (below) | varies |

## Solution areas

| Area | Example work | Maturity |
|---|---|---|
| Nonprofit intelligence and revenue operations | CRM + workflow automation for membership, donations, events, with human approval on outreach | pilot |
| Opportunity intelligence | Agents that find and track jobs, fellowships, grants; self-hosted, data stays with the user | building |
| Visual QA and UI automation | Browser test runs recorded as reviewable evidence | pilot |
| Voice applications | Voice-driven quote builder | live (demo) |
| Health and life-science AI | External validation architecture for healthcare models; ML drug-screening pipeline | building |
| Civic data | Public meeting data browser; community program guides | live |

## Ways to partner

| Partner type | Engagement | Partner gets |
|---|---|---|
| University (courses, capstones, co-ops, faculty research) | Semester-scoped projects inside the live pipeline | Real production experience for students: code review, CI, security rules, deployment; research data and problems for faculty |
| Nonprofit or community organization | Pilot of an existing solution | Working system on its own subdomain, runbook, handover |
| Company or startup | Scoped build or managed service | Delivery through the factory; pricing per [[Products and Services]] |

## Student project tracks

| Track | Fits | Example scope |
|---|---|---|
| Platform engineering | CS, DevOps | Partner tenancy, deployment, observability |
| Applied AI and agents | CS, AI, data science | Factory stations, research agents, evaluation |
| Data and ML | Data science, bioinformatics, health | Model validation, pipelines, civic datasets |
| Product and UX | Design, HCI, business | Storefront, onboarding flows, user research |

Ground rules for student work: synthetic or public data only; no access to
partner credentials or personal data; weekly check-ins; work reviewed to the
same standard as lab code; IP terms agreed before start.

## Contact

[devartslab.com](https://www.devartslab.com)

---

<- [[Products and Services]] | [[Home]]
