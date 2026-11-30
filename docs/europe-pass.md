# EUROPE.now — UAE PASS, European Edition

Mapping of [UAE PASS](https://uaepass.ae/) (the UAE's national digital identity:
one login, legally binding signatures, document vault, 15,000+ services) onto the
European legal stack. The key difference: **the EU version is already law** —
eIDAS 2 mandates the EUDI Wallet in every member state by December 2026, with the
ARF (v3.0.0) as its technical baseline.

## Feature mapping

| UAE PASS pillar | UAE implementation | EUROPE.now implementation |
|---|---|---|
| National digital ID | Emirates ID + UAE PASS account (TDRA / Digital Dubai) | EUDI Wallet PID (Reg. (EU) 910/2014, CIR 2024/2977), federated via EU Login |
| Single sign-on to services | One account → federal + emirate + private services | One wallet → every member state's portals as Relying Parties (OpenID4VP / SIOPv2), cross-border trust via the EU list of trusted lists (eIDAS Art. 22) |
| Legally binding signature | Federal Decree-Law No. 46/2021 (PDF = wet ink) | Qualified E-Signature — eIDAS Art. 25(2): equal legal effect in **all 27 states** (ETSI EN 319 142 PAdES) |
| Document vault | Request digital official documents (blockchain-backed) | Request attestations from any member state registry via OpenID4VCI: EHIC, diplomas (Europass EDC v5), register extracts, driving licence (mDL) |
| Visitor inclusion | Passport-based accounts for visitors | All residents + EU citizens abroad; visitors via PID of their home state |
| Service catalogue | 15,000+ services | Per-state federations (BAVARIA.now as the Bavarian instance) + EU-level: ECI signing, Erasmus+, EHIC, ETIAS/EES, Europass, Your Europe |

## What UAE PASS can do that the EU version deliberately does not

- **Centralised account model.** UAE PASS is one central account run by the
  federal authority. The EU model is federated by design: 27 wallet ecosystems,
  user-controlled selective disclosure, no central profile database (GDPR +
  eIDAS 2 Art. 5a "user control" principles).
- **Same app for citizens and visitors with limited access.** The EU has it
  (home-state wallet + cross-border acceptance), without a second account tier.

## Architecture sketch

```
 ┌─────────────────────── EUROPE.now (apps layer) ───────────────────────┐
 │  SSO (OpenID4VP/SIOPv2) · Vault (OpenID4VCI) · QES (PAdES) · Catalogue │
 └───────────────┬────────────────────────────────────────────────────────┘
                 │ ARF v3.0.0 profile (TS1–TS12)
 ┌───────────────┴────────────────────────────────────────────────────────┐
 │ 27 national wallet ecosystems: DE, FR, IT, ES, NL, PL, EE, DK, PT …    │
 │ each with issuers, Relying-Party registry (CIR 2025/848), revocation   │
 └───────────────┬────────────────────────────────────────────────────────┘
                 │ trust: EU list of trusted lists (eIDAS Art. 22)
                 │        + LoTEs (ETSI TS 119 602) for private entities
 ┌───────────────┴────────────────────────────────────────────────────────┐
 │ European Commission: EU Login federation · ECI · Erasmus+ · EHIC       │
 └─────────────────────────────────────────────────────────────────────────┘
```

## In this repo

- `app/europe-now/index.html` — the running prototype (open in a browser)
- `app/bavaria-now/index.html` — the Bavarian member-state instance
- `docs/architecture.md` — BAYERNPASS ARF alignment

*Design study — not an official product of the European Commission.*
