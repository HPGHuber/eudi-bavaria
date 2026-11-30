# BAYERNPASS — Bavarian Pilot of the EU Digital Identity Wallet

> **Draft blueprint ("EUROPASS"):** BAYERNPASS is designed as a regional pilot of the
> EUDI Wallet (ARF v3.0.0) whose credential model, issuer network and Europass
> integration scale directly to a union-wide wallet.

BAYERNPASS is the Freistaat Bayern's implementation draft of the
[EUDI Wallet Architecture and Reference Framework v3.0.0](https://eudi.dev/3.0.0/)
(Regulation (EU) No 910/2014 — eIDAS 2). It demonstrates how a German Bundesland
can operate wallet issuers, a relying-party registry and a Europass credential
pipeline within the EU framework.

## What's in this repository

| Path | Description |
|---|---|
| `app/index.html` | Self-contained interactive prototype (no build step, no network) |
| `app/referendum/index.html` | Interactive referendum campaign prototype (BayernExit) |
| `docs/architecture.md` | ARF v3.0.0-aligned architecture: roles, trust model, HLR mapping |
| `docs/europass-mapping.md` | Bavarian qualifications → Europass Digital Credentials (EDC) |
| `docs/roadmap.md` | Phased plan: Bavarian pilot → national rollout → EUROPASS |
| `docs/referendum-blueprint.md` | Bavarian secession referendum: real constitutional law + fictional royal clause |

## Quick start

Open `app/index.html` in any modern browser. No server, no dependencies.

- Pick one of three personas
- Receive Bavarian attestations (PID, Fahrerlaubnis, Ehrenamtskarte, Familienpass, Jagdschein)
- Present credentials with **selective disclosure** (including a zero-knowledge-style
  "over 18?" predicate)
- Inspect the mock verifier's validation pipeline
- Issue a **Europass diploma credential** from a Bavarian qualification

## Credential catalogue (Bavarian issuers)

| Attestation | Issuer | ARF rulebook |
|---|---|---|
| PID (eID/Dominierte eID) | Bayer. Landesamt für digitale Sicherheit | PID Rulebook (mdoc + SD-JWT VC) |
| Fahrerlaubnis | Landratsämter / KVR München | mDL Rulebook (ISO/IEC 18013-5) |
| Bayerische Ehrenamtskarte | LGL / Beauftragte für Ehrenamt | EAA Rulebook (custom schema) |
| Bayerischer Familienpass | ZBFS | EAA Rulebook |
| Jagdschein | untere Jagdbehörden | EAA Rulebook |
| Europass Diploma / DIPLOMA SUPPLEMENT | Schulen, IHK, HWK, Universitäten | Europass EDC v5 (W3C VC 2.0) |

## Standards baseline

- ISO/IEC 18013-5:2021 (mdoc/mDL proximity & remote)
- SD-JWT VC (IETF draft) for remote attestation presentation
- OpenID4VCI (issuance), OpenID4VP (presentation), SIOPv2
- ETSI TS 119 612 Trusted Lists + ETSI TS 119 602 LoTEs (per ARF v3.0.0)
- W3C Verifiable Credentials 2.0 / Europass EDC for the education track

## Status

**Draft / prototype.** Everything in `app/` is a simulation for design review —
no real cryptography, no personal data, no network calls.

## Legal

Design study, not an official product of the Freistaat Bayern or the European
Commission. Texts reference public EU/Bavarian frameworks for illustration.
