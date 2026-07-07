# speckl-clinical-dosing

> Clinical dosing calculator in Speckl — patient-safety dark-factory demo

This is one of 7 production-shaped systems built in Speckl, each demonstrating a different dark-factory problem. The dark factory is a system where constraints are strict, feedback loops are tight or absent, and a human can't catch the bug. Speckl is the compile-time layer that bakes human judgment into the runtime so the dark factory inherits the taste instead of trying to interpret it.

## What this proves

Drug dosage is the highest-stakes dark factory there is. A bug in the unit conversion (mg ↔ mcg), the weight-based scaling, or the max-dose clamp is not a 500-error — it is a patient-safety event, possibly a fatality. And the feedback loop is *adversarial* — you find out about the bug from a coroner, not a CI pipeline.

`DrugDosageCalculator.speck` is a dosage-calculator specification in Speckl. It compiles to four deterministic artifacts:

| Artifact | Purpose |
|---|---|
| `DrugDosageCalculator.ts` | Typed TypeScript state machine |
| `DrugDosageCalculator.prov.jsonld` | W3C PROV-O provenance graph |
| `DrugDosageCalculator.specbom.cdx.json` | CycloneDX 1.6 SBOM |
| `DrugDosageCalculator.specbom.spdx.json` | SPDX 3.0.1 snippet |

The spec's invariants — "dose-per-kg is bounded by drug max," "weight must be in kg with unit annotation," "pediatric and adult formulas are disjoint" — are checked at compile time, not enforced by hand-written TypeScript and a prayer.

## How to reproduce

```bash
git clone https://github.com/wscoble/speckl
cd speckl && npm install && npm run build

git clone https://github.com/wscoble/speckl-clinical-dosing

node compiler/dist/index.js ../speckl-clinical-dosing/DrugDosageCalculator.speck \
    -o ../speckl-clinical-dosing/out/
```

## The dark-factory problem this solves

Healthcare runs on FHIR, Epic, and a stack of clinical decision support that was last audited in 2019. The thesis of Speckl is: if the spec is the source of truth, and the runtime is *compiled* from the spec, then "the code is doing what the spec says" is a tautology, not a hope.

## The other 6 repos

- [speckl-kafka-kraft](https://github.com/wscoble/speckl-kafka-kraft) — **flagship**, distributed-systems consensus
- [speckl-banking-ledger](https://github.com/wscoble/speckl-banking-ledger) — regulated-industry dark factory
- [speckl-access-control](https://github.com/wscoble/speckl-access-control) — auth/authz dark factory
- [speckl-paxos](https://github.com/wscoble/speckl-paxos) — Byzantine-resilience dark factory
- [speckl-raft](https://github.com/wscoble/speckl-raft) — leader-election dark factory
- [the-soil-beneath-the-code](https://github.com/wscoble/the-soil-beneath-the-code) — the book

## ATS keywords

`HIPAA`, `FHIR`, `Epic`, `healthcare`, `regulated`, `Provenance`, `SBOM`, `CycloneDX`, `SPDX`, `SLSA`, `Compliance automation`, `audit`, `attestation`, `TypeScript`, `Senior Software Engineer`, `architecture`.

---

**Maintainer:** [@wscoble](https://github.com/wscoble) · [speckl.scoble.me](https://speckl.scoble.me)
