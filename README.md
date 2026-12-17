<p align="center">
  <img src="https://prathistgowda.github.io/assets/prathist-speaking.jpg" alt="Prathist Gowda Ashwath Narayana speaking with a microphone" width="220">
</p>

# Prathist Gowda Ashwath Narayana

### AJO/CJA/AEP Developer · Adobe Certified Expert — AJO & CJA · Scottsdale, AZ

**Journeys don’t fail at one node. They fail in composition.**

I build inspectable systems for difficult Adobe Experience Platform problems: identity that splits or wrong-merges, consent that changes mid-journey, XDM contracts that parse but don’t attach, custom actions that timeout after accept, and measurement that must prove suppression — not assume it.

[![Portfolio](https://img.shields.io/badge/Portfolio-prathistgowda.github.io-0ea5e9?style=flat-square)](https://prathistgowda.github.io/)
[![Project Board](https://img.shields.io/badge/Project%20Board-AEP%2FAJO%2FCJA%20Flagships-a78bfa?style=flat-square&logo=github)](https://github.com/users/prathistgowda/projects/1)
[![GitHub](https://img.shields.io/badge/GitHub-prathistgowda-111827?style=flat-square&logo=github)](https://github.com/prathistgowda)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-prathist-0a66c2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/prathist)
[![Substack](https://img.shields.io/badge/Substack-The%20Identity%20Graph-ff6719?style=flat-square&logo=substack&logoColor=white)](https://prathist.substack.com/)
[![Medium](https://img.shields.io/badge/Medium-%40prathist-111827?style=flat-square&logo=medium)](https://medium.com/@prathist)

## Start here

| Inspect | Link |
|---|---|
| **Portfolio** — flagship systems, architecture, writing, certifications | [prathistgowda.github.io](https://prathistgowda.github.io/) |
| **Project board** — flagship status + roadmap | [AEP/AJO/CJA Flagship Portfolio](https://github.com/users/prathistgowda/projects/1) |
| **Live systems** — break them on purpose | **Credit One Bank:** [AJO Waterfall](https://prathistgowda.github.io/bank-ajo-campaign-journey-waterfall-proof/) · [AJO Failure](https://prathistgowda.github.io/ajo-journey-failure-simulator/) · [Identity](https://prathistgowda.github.io/identity-graph-breakpoint-simulator/) · [XDM](https://prathistgowda.github.io/xdm-ingestion-contract-validator/) · [Consent](https://prathistgowda.github.io/consent-propagation-suppression-proof-engine/) · **Sagility:** [Healthcare](https://prathistgowda.github.io/sagility-healthcare-aep-ajo-readiness/) · **NEC:** [CJA](https://prathistgowda.github.io/nec-athletics-cja-journey-analytics/) · **Rippling:** [ACC→AJO/AEP](https://prathistgowda.github.io/rippling-acc-to-ajo-aep-migration/) · [Initial Issues](https://prathistgowda.github.io/rippling-initial-ajo-cja-aep-issues-proof/) · **Altumind:** [Launch/Analytics](https://prathistgowda.github.io/altumind-launch-analytics-consent-proof/) |
| **Writing** — difficult AEP/AJO/CJA problems | [The Identity Graph](https://prathist.substack.com/) · [Medium](https://medium.com/@prathist) |

## Inspectable evidence

| Signal | Evidence |
|---|---|
| **11 flagship systems** | **Credit One Bank (Aug 2024–Nov 2026), 6:** AJO campaigns/journeys/custom actions/waterfall · SFMC sendoff migration · AJO failure injection · Identity graph breakpoints · XDM ingestion contracts · Consent propagation/suppression proof · Sagility healthcare (Jul 2023–May 2024) · NEC CJA (Apr–Jul 2023) · Rippling ACC→AJO/AEP migration + initial AJO/CJA/AEP issues (Jan 2021–Jul 2022) · Altumind Launch/Analytics consent proof (Jan 2020–Jan 2021) |
| **127 flagship tests** | Credit One Bank AJO waterfall 14 · SFMC proof 6 · AJO 6 · Identity 10 · XDM 13 · Consent 15 · NEC 15 · Sagility 14 · Rippling migration 12 · Rippling issues 12 · Altumind 10 |
| **10 live demos** | Public, deterministic, dependency-free, CI-tested |
| **v1.0.0 releases** | [AJO](https://github.com/prathistgowda/ajo-journey-failure-simulator/releases/tag/v1.0.0) · [Identity](https://github.com/prathistgowda/identity-graph-breakpoint-simulator/releases/tag/v1.0.0) · [XDM](https://github.com/prathistgowda/xdm-ingestion-contract-validator/releases/tag/v1.0.0) · [Consent](https://github.com/prathistgowda/consent-propagation-suppression-proof-engine/releases/tag/v1.0.0) · [NEC](https://github.com/prathistgowda/nec-athletics-cja-journey-analytics/releases/tag/v1.0.0) · [Sagility](https://github.com/prathistgowda/sagility-healthcare-aep-ajo-readiness/releases/tag/v1.0.0) |
| **Evidence-first outputs** | Severity findings, fixes, modelled customer impact, evidence tables, copyable reports, JSON export |

> Passing a canvas, payload parse, or profile lookup is not proof. Proof is identity, consent, timing, retries, volume, fallback, suppression, and measurement reconciled together.

## Architecture lens

```text
XDM contract → Identity graph → Consent proof → AJO execution → CJA proof
     │               │                │                │               │
  attach?        who is this?      still allowed?    send/hold?     prove it
```

A break upstream becomes a wrong send, multiplied frequency cap, suppression miss, or inflated person count downstream. Six flagships are grouped inside **Credit One Bank** (Aug 2024–Nov 2026), including AJO campaigns/journeys/custom actions with CJA waterfall proof; five dated, year-appropriate case-study flagships — Sagility, NEC, two from Rippling, and Altumind — ground the same chain in dated context, with no later-era features attributed to earlier roles. Synthetic systems rebuilt from project patterns — the simulators themselves were not used in those projects; no client data/official endorsement.

## Flagship systems — grouped inside each company

Projects stay inside the company where the work happened, newest first. Companies are named as project context only; every system is a synthetic rebuild with no client data, code, confidential details or official endorsement.

### Credit One Bank · Aug 2024–Nov 2026 · 6 projects

| System | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [Credit One Bank AJO Campaigns, Journeys, Custom Actions & Waterfall Proof · Aug 2024–Nov 2026](https://github.com/prathistgowda/bank-ajo-campaign-journey-waterfall-proof) | Initial-days Credit One Bank pattern: campaigns/journeys send, custom actions hand off, waterfall must prove entry→conversion; entry-time consent, unsafe retries, unreconciled stages | READY/CONDITIONAL/HOLD verdict, send-time consent + idempotency + person-based waterfall reconciliation; company named as project context only; synthetic, no bank data/official endorsement | [Open](https://prathistgowda.github.io/bank-ajo-campaign-journey-waterfall-proof/) | 14 |
| [The Sendoff Was Still in SFMC — SFMC custom-action sendoff to native AJO · Credit One Bank · Aug 2024–Nov 2026](https://github.com/prathistgowda/sfmc-to-ajo-migration-proof) | Journeys in AJO, email still leaving via custom action into SFMC: rendering, suppression, bounce feedback, measurement in old platform | Payload-contract inventory, rule extraction, consent-first reconciliation engine, parallel-run cutover; synthetic labelled | [Article](https://medium.com/@prathist/your-ajo-journey-sends-through-sfmc-moving-the-sendoff-native-is-the-real-migration-51d018bd5c8e) | 6 |
| [AJO Journey Failure Simulator · Credit One Bank · Aug 2024–Nov 2026](https://github.com/prathistgowda/ajo-journey-failure-simulator) | Identity shift, consent revocation during waits, duplicate re-entry, timeout-after-accept, capping, saturation, ugly data | Publish/hold verdict, modelled customer impact, Simulation / Test mode / Dry run evidence | [Open](https://prathistgowda.github.io/ajo-journey-failure-simulator/) | 6 |
| [Identity Graph Breakpoint Simulator · Credit One Bank · Aug 2024–Nov 2026](https://github.com/prathistgowda/identity-graph-breakpoint-simulator) | One customer / three profiles, shared-device wrong merge, recycled phone, stale merge winner, consent on wrong fragment | Graph visualization, fragments → clusters, duplicate sends, cap multiplier, CJA inflation | [Open](https://prathistgowda.github.io/identity-graph-breakpoint-simulator/) | 10 |
| [XDM Ingestion Contract Validator · Credit One Bank · Aug 2024–Nov 2026](https://github.com/prathistgowda/xdm-ingestion-contract-validator) | identityMap, timestamp, eventType, consent, DULE, type/enum drift, tenant-field typos, duplicate `_id`, PII leakage | Contract score, JSON-path findings, expected vs actual, fixes, normalized payload, AJO/CJA readiness | [Open](https://prathistgowda.github.io/xdm-ingestion-contract-validator/) | 13 |
| [Consent Propagation & Suppression Proof Engine · Credit One Bank · Aug 2024–Nov 2026](https://github.com/prathistgowda/consent-propagation-suppression-proof-engine) | Opt-out during AJO waits, profile vs `idSpecific` scope, wrong-fragment consent, merge stale winner, propagation delay, retry/channel-switch bypass | Send/suppress/hold verdict, suppression-identity reconciliation, CJA proof gaps | [Open](https://prathistgowda.github.io/consent-propagation-suppression-proof-engine/) | 15 |

### Sagility · Jul 2023–May 2024 · 1 project

| System | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [Sagility Healthcare AEP/AJO Readiness · Jul 2023–May 2024](https://github.com/prathistgowda/sagility-healthcare-aep-ajo-readiness) | Illustrative 300K+ healthcare-profile scale: ECID-only identity, consent not captured, PII leakage, missing DULE, stale merge winner, entry-only suppression, CJA proof gap | READY/CONDITIONAL/NOT READY verdict, synthetic impact, HIPAA-aware guardrails; employer named only, no client/PHI/confidential details | [Open](https://prathistgowda.github.io/sagility-healthcare-aep-ajo-readiness/) | 14 |

### New England College · Apr–Jul 2023 · 1 project

| System | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [NEC Athletics CJA Journey Analytics · Apr–Jul 2023](https://github.com/prathistgowda/nec-athletics-cja-journey-analytics) | Athletics entry pages vs recruiting journey: cross-domain identity break, ECID-only person inflation, blended game-day spike, missing segment/attribution, consent over-collection | Readiness verdict, funnel/fallout, waterfall, cohort, attribution, AJO follow-up gate; reporting only, figures illustrative/synthetic | [Open](https://prathistgowda.github.io/nec-athletics-cja-journey-analytics/) | 15 |

### Rippling · Jan 2021–Jul 2022 · 2 projects

| System | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [Rippling ACC → AJO/AEP Migration · Jan 2021–Jul 2022](https://github.com/prathistgowda/rippling-acc-to-ajo-aep-migration) | ACC v7 batch/typology/templates meet brand-new AJO/AEP/CJA: timing, consent-home, identity, opt-out and feedback seams | MIGRATE/CONDITIONAL/HOLD verdict, severity findings, opt-out reconciliation; year-appropriate, employer named only, synthetic | [Open](https://prathistgowda.github.io/rippling-acc-to-ajo-aep-migration/) | 12 |
| [Rippling Initial AJO / CJA / AEP Issues Proof · Jan 2021–Jul 2022](https://github.com/prathistgowda/rippling-initial-ajo-cja-aep-issues-proof) | Initial-days operational issues: duplicate entry, batch qualification expected as streaming, consent revoked during wait, stale-profile branching, identity/schema drift, replay inflation | READY/CONDITIONAL/HOLD verdict, severity findings, person-based CJA waterfall reconciliation; year-appropriate, employer named only, synthetic | [Open](https://prathistgowda.github.io/rippling-initial-ajo-cja-aep-issues-proof/) | 12 |

### Altumind · Jan 2020–Jan 2021 · 1 project

| System | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [Altumind Launch / Analytics Consent Proof · Jan 2020–Jan 2021](https://github.com/prathistgowda/altumind-launch-analytics-consent-proof) | Tag before consent, PII in data layer, blank data elements, funnel inflation, ACC delivery without seed/suppression | READY/CONDITIONAL/HOLD verdict, funnel drop-off diagnosis; year-appropriate (no AEP/AJO/CJA claims), employer named only, synthetic | [Open](https://prathistgowda.github.io/altumind-launch-analytics-consent-proof/) | 10 |

| Portfolio site | Problem it exposes | Evidence | Live demo | Tests |
|---|---|---|---|---:|
| [Portfolio site](https://github.com/prathistgowda/prathistgowda.github.io) | Portfolio connecting systems, architecture, current-focus topics, writing, certifications | Interactive project explorer, evidence summaries, responsive accessible design | [Open](https://prathistgowda.github.io/) | Site tests |

## Current focus areas

- **Agentic AI governance** — human approval, escalation, contestability, audit evidence for autonomous journeys
- **Consent as live state** — permission changing during waits, branches, retries, and channel switches; propagation latency, pre-send gates, and suppression proof
- **Identity resolution** — graph linking vs merge policy, split profiles, wrong merges, stale winners
- **Real-time decisioning** — Offer/journey decisions under stale profile, ugly data, and missing idempotency
- **Production readiness** — failure injection beyond happy-path testing: volume, fallback, retries, capacity, observability
- **Trusted measurement** — CJA fallout reconciled to journey-step, message-feedback, suppression, and person-count evidence

## Expertise matrix

| Area | Depth |
|---|---|
| **Adobe Journey Optimizer** | Event/audience journeys, waits/branches, re-entrance, conditions, custom actions, Offer Decisioning, fragments/Handlebars, consent/suppression, fatigue/capping, Test Mode/Dry Run, publish evidence |
| **Adobe Experience Platform / Real-Time CDP** | XDM schemas, identity namespaces/graph, merge policy, Real-Time Customer Profile, streaming/batch ingestion, Web SDK/datastreams, Edge Network, streaming segmentation, audiences/activation, destinations, Data Distiller, Query Service SQL, Customer AI, DULE/consent governance |
| **Customer Journey Analytics** | Connections, data views, segments, calculated metrics, derived fields, fallout/waterfall, attribution, suppression proof, journey reconciliation |
| **Production readiness** | Idempotency, timeout-after-accept, retry classification, fallback, endpoint capacity, ugly-data testing, observability identifiers, publish/hold decisions |
| **Adobe Analytics / Launch / Campaign Classic** | Analysis Workspace, event tracking, A/B and multivariate testing, data layer, rules/extensions, ACC v7 workflows, delivery templates, typology rules |
| **Integration & governance** | SFMC-to-AJO/AEP migration, encrypted REST custom actions, Azure Blob activation, HTML/CSS, DULE, consent/preferences, GDPR/HIPAA/CCPA, SQL, JSON, Postman, JIRA, Git, Power BI, Tableau, Agile, UAT, production support |

## Experience — resume-aligned

| Role | Context | What it proves here |
|---|---|---|
| AJO/CJA Developer · Aug 2024–Nov 2026 | Credit One Bank | Event/audience-qualification journeys at 50K–1M+ scale, overlapping-entry deduplication, fatigue/suppression, ECID/EID stitching, SFMC-to-AJO/AEP migration support, migration + email-validation tooling, AJO Test Mode/Dry Run and Query Service SQL validation, CJA waterfall reconciliation — proof: [Credit One Bank AJO Waterfall](https://github.com/prathistgowda/bank-ajo-campaign-journey-waterfall-proof) (14 tests) |
| AEP/AJO Developer · Jul 2023–May 2024 | Sagility, healthcare | 300K+ patient profiles unified, Web SDK/datastream streaming, Azure Blob AEP-to-SFMC export, Customer AI + Offer Decisioning, DULE/consent/HIPAA controls, CJA funnel diagnosis |
| CJA Intern · Apr–Jul 2023 | New England College | Athletics CJA reporting, KPIs, identity rules, segments, qualified/inclusion/exclusion waterfall and fallout, A/B and multivariate measurement |
| Adobe Campaign Developer · Jan 2021–Jul 2022 | Rippling | Campaign Classic v7 banking/finance workflows, typology rules, ACC-to-AJO/AEP/CJA migration patterns, Web SDK audiences, CJA journey measurement — proof: [Rippling ACC → AJO/AEP Migration](https://github.com/prathistgowda/rippling-acc-to-ajo-aep-migration) + [Initial Issues](https://github.com/prathistgowda/rippling-initial-ajo-cja-aep-issues-proof) (12 + 12 tests) |
| Adobe Analytics Developer · Jan 2020–Jan 2021 | Altumind | Launch data layer/rules/extensions, Analytics tagging under GDPR/consent, Analysis Workspace funnels, Campaign Classic email execution — proof: [Altumind Launch / Analytics Consent Proof](https://github.com/prathistgowda/altumind-launch-analytics-consent-proof) (10 tests) |

Companies above are named as project context only. The systems here are synthetic rebuilds of project patterns, with no client data, code, confidential details or official endorsement.

## Education

- MS, Computer Information Systems — New England College, Henniker, NH
- BE, Electronics & Communication Engineering — Visvesvaraya Technological University, Belgaum, India

## Writing

- [The Identity Graph — AEP/AJO/CJA newsletter](https://prathist.substack.com/)
- [Medium](https://medium.com/@prathist) — AJO production failure modes, identity, consent, decisioning
- [LinkedIn](https://www.linkedin.com/in/prathist)

## Certifications

- Adobe Certified Expert — Adobe Journey Optimizer Developer (AD0-E606)
- Adobe Certified Expert — Customer Journey Analytics Developer (AD0-E604)
- Adobe Certified — Adobe Real-Time CDP Collaboration
- PMI Authorized — Adobe Customer Journey Analytics (CJA)
- PMI & LI Authorized — Adobe Analytics Skills for Decision-Making

## Currently exploring

- Agentic journey governance: human approval, escalation, contestability, and evidence
- CJA fallout reconciliation against AJO journey-step and message-feedback evidence
- SFMC-to-AJO sendoff migration: native channel readiness, suppression/fatigue, feedback and CJA proof parity

> Synthetic examples only. No client code, customer data, confidential implementation details, fake metrics, or claimed Adobe-internal execution are published here. Verify product behavior against current Adobe Experience League documentation and sandbox evidence.
