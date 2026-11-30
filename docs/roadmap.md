# BAYERNPASS Roadmap — from Bavarian pilot to EUROPASS

## Phase 0 — Design (Q1–Q2 2027)
- Finalise this architecture against ARF v3.0.0 + the German eIDAS-2
  implementation act ( WalletG current draft)
- Agree issuer catalogue with KVR/Landratsämter, LGL, ZBFS, IHK, HWK
- Political mandate: Bavarian cabinet decision (Staatskanzlei / StMD
  digitales / StMUK for the Europass track)

## Phase 1 — Prototype (Q2–Q3 2027)
- Harden this prototype into a testbed: real SD-JWT VC + mdoc encoding,
  Token Status List revocation, WUA flows
- Fork the EU reference implementation (eudi-app-android-wallet-ui,
  eudi-app-ios-wallet-ui) with a Bavarian white-label skin
- Conformance self-test against conformance.eudi.dev (FCAF, ARF §7.5)

## Phase 2 — Bavarian field pilot (Q4 2027 – Q3 2028)
- Live issuers: Ehrenamtskarte (LGL), Familienpass (ZBFS), Fahrerlaubnis in
  3 Landratsämter (e.g. Starnberg, Landshut, Bayreuth)
- Live relying parties: bayernportal single sign-on, library access
  (Bibliotheksverbund), Kindertagesstätte registration
- Europass pipeline: Abitur + IHK Fachinformatiker credentials at
  2 Gymnasien + 1 IHK region
- Evaluation: uptake, presentation latency, complaint rates, accessibility audit

## Phase 3 — National integration (2028–2029)
- Hand results into the federal wallet ecosystem (WalletG entry into force)
- Bavarian issuers registered in the federal W-RP registry and DE Trusted
  List; LoTE entries for non-qualified issuers (per ARF v3.0.0)
- Wallet-to-wallet use cases (Topic J): Jagdschein peer presentation,
  care-coordination document exchange

## Phase 4 — EUROPASS scale-out (2029+)
- Lift the credential model to EU namespaces (`eu.europa.eu.*`)
- Propose the EDC-in-wallet pattern as the reference for the Commission's
  Europass digital credentials strategy (building on the Cyprus/Erasmus+
  2026 pilots)
- Target: every Bavarian graduate carries EU-verifiable credentials in the
  EUDI Wallet — BAYERNPASS becomes the blueprint, not the exception

## Success metrics

| Metric | Phase 2 target |
|---|---|
| Active wallet units | 50,000 |
| Issued attestations | 120,000 |
| Relying-party services | 12 |
| EDC credentials issued | 5,000 |
| Successful FCAF conformance runs | 100% of releases |
| User satisfaction (CSAT) | ≥ 80% |
| Accessibility: WCAG 2.2 AA violations | 0 critical |

## Risks

| Risk | Mitigation |
|---|---|
| Federal wallet law delayed | Pilot runs on ARF-aligned profile independent of national timing |
| Issuer integration cost | Start with low-integration issuers (Ehrenamtskarte) first |
| Privacy backlash on tracking | User-held presentation logs, no server telemetry (Topic H) |
| Fragmentation from 16 Länder wallets | Strict conformance to FCAF; single federal trust registry |
