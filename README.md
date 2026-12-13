# Prathist Gowda Ashwath Narayana

**AJO/CJA/AEP Developer · Adobe Certified Expert — Adobe Journey Optimizer & Customer Journey Analytics**

I build and write about difficult Adobe Experience Platform problems: identity resolution, merge policy, consent as live state, journey failure modes, custom-action contracts, and trusted measurement in Customer Journey Analytics.

## Flagship projects

### [AJO Journey Failure Simulator](https://github.com/prathistgowda/ajo-journey-failure-simulator)

Interactive synthetic simulator showing how identity shift, consent revocation during a wait, duplicate re-entry, stale profile data, custom-action timeout-after-accept, missing idempotency, frequency capping, endpoint saturation, ugly personalization data, and observability gaps compose into production failures.

- Deterministic simulation engine
- Severity-ranked findings with fixes
- Customer-impact metrics and publish/hold verdict
- Simulation / Test mode / Dry run / failure-injection evidence table
- Unit-tested scenarios and copyable evidence report
- [Live demo](https://prathistgowda.github.io/ajo-journey-failure-simulator/)

### [Identity Graph Breakpoint Simulator](https://github.com/prathistgowda/identity-graph-breakpoint-simulator)

Interactive synthetic simulator for AEP identity breakpoints: ECID, CRM ID, email hash, phone, loyalty ID, shared devices, recycled phone numbers, namespace priority, merge-policy stale winners, consent scope, AJO duplicate qualification, frequency-cap multiplication, and CJA person inflation.

- Identity-graph visualization with linked, missing, blocked, risky, and wrong edges
- Profile fragments before → clusters after
- Merge/split verdict, readiness score, severity findings with fixes
- Unit-tested scenarios and copyable evidence report
- [Live demo](https://prathistgowda.github.io/identity-graph-breakpoint-simulator/)

### [XDM Ingestion Contract Validator](https://github.com/prathistgowda/xdm-ingestion-contract-validator)

Interactive synthetic validator for AEP XDM ingestion contracts: identityMap, timestamp, eventType, consent, DULE, type/enum drift, PII leakage, schema-class mismatch, duplicate `_id`, datastream mapping gaps, AJO trigger readiness, and CJA reporting readiness.

- Payload editor with field-by-field findings, JSON path, expected vs actual, and fixes
- Contract score, PASS/WARN/FAIL verdict, normalized payload suggestion
- Unit-tested presets and copyable evidence report
- [Live demo](https://prathistgowda.github.io/xdm-ingestion-contract-validator/)

## Focus areas

- Adobe Journey Optimizer: event-based and audience-qualification journeys, conditions, waits, re-entrance, custom actions, Offer Decisioning, consent and suppression
- Adobe Experience Platform: XDM schemas, identity namespaces, merge policy, streaming/batch ingestion, Real-Time CDP, destinations
- Customer Journey Analytics: data views, journey fallout, attribution, suppression proof, reconciliation
- Production readiness: idempotency, retries, fallback, capping/throttling, ugly-data testing, observability

## Writing

- [The Identity Graph — AEP/AJO/CJA](https://prathist.substack.com/)
- [Medium](https://medium.com/@prathist)
- [Hashnode](https://prathist.hashnode.dev/)
- [LinkedIn](https://www.linkedin.com/in/prathist)

## Certifications

- Adobe Certified Expert — Adobe Journey Optimizer Developer (AD0-E606)
- Adobe Certified Expert — Customer Journey Analytics Developer (AD0-E604)
- Adobe Real-Time CDP Collaboration

> Synthetic examples only. No client code, customer data, or confidential implementation details are published here.
