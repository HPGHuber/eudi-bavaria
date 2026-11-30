# BAYERNPASS Architecture (ARF v3.0.0 alignment)

## 1. Position in the EUDI ecosystem

BAYERNPASS is **not a separate ecosystem**. It is a *Bavarian deployment profile*
of the EU Digital Identity Wallet: Bavarian authorities act as **issuers** and
**Relying Parties (RPs)** inside the German national wallet ecosystem (to be
operated under the German eIDAS-2 implementation law), while the wallet
instances follow the ARF's normative high-level requirements (HLRs, Annex 2).

```
                    EU level
  ┌─────────────────────────────────────────────────┐
  │  EUDI Wallet Ecosystem (ARF v3.0.0)             │
  │  • EU Digital Identity Regulation 910/2014      │
  │  • CIR 2024/2977 · 2979 · 2980 · 2982 · 2025/848│
  │  • ETSI TS 119 612 Trusted Lists (EU LO TL)     │
  └───────────────┬─────────────────────────────────┘
                  │
          DE national level
  ┌───────────────┴─────────────────────────────────┐
  │  German wallet ecosystem, DE trust list,        │
  │  federal RP registry (CIR 2025/848)             │
  └───────────────┬─────────────────────────────────┘
                  │
           Bavarian level  ← BAYERNPASS scope
  ┌───────────────┴─────────────────────────────────┐
  │  Issuers: KVR/Landratsämter, LGL, ZBFS,         │
  │  untere Jagdbehörden, schools, IHK/HWK, unis    │
  │  RPs: Bavarian e-government services            │
  │  Europass credential pipeline (EDC v5)          │
  └─────────────────────────────────────────────────┘
```

## 2. Roles (ARF Chapter 3)

| ARF role | Bavarian instantiation |
|---|---|
| Wallet Provider | Bayer. Landesamt für digitale Sicherheit (BLfDS) — white-label wallet instances per provider |
| PID Provider | Bund (eID/dominierte eID); Bavaria consumes, does not issue PID |
| Attestation (EAA) Providers | Landratsämter (Fahrerlaubnis, Meldebescheinigung), LGL (Ehrenamtskarte), ZBFS (Familienpass), untere Jagdbehörden (Jagdschein) |
| Wallet-Relying Parties | bayernportal services, BayernLabo, SofortImpfbuchung, Hochschulzulassung, GAST-access |
| Registration of W-RPs | Bavarian RP services registered in the **federal** registry (new ARF §3.11.2 "Relying Party Services" concept, Topic 44) |
| Trusted issuer/relying party governance | Entries via DE Trusted List (ETSI TS 119 612) and **LoTEs** (ETSI TS 119 602) for non-qualified entities, per ARF v3.0.0 |
| Conformance | Wallet solutions tested against the **Functional Conformance Assessment Framework** (conformance.eudi.dev) before release |

## 3. Wallet unit & lifecycle (ARF Ch. 4)

- Wallet instance initialised and **activated** per Annex 4.01: user onboarding,
  WSCD-backed key generation, Wallet Unit Attestation (WUA) presentation to issuers
- Device binding **recommended, not mandatory** (ARF Topic Z outcome)
- Support & maintenance obligations of the Wallet Provider follow Topic T
- Wallet-to-wallet interactions (Topic J, new in v3.0.0) enabled for peer use
  cases: Jagdschein presentation to another hunter, joint care coordination

## 4. Attestation catalogue & rulebooks (ARF Ch. 5)

All attestations issued in **two encodings**, as the ARF mandates mdoc for
proximity and SD-JWT VC for remote:

| Attestation | mdoc doctype / SD-JWT vct | Key claims |
|---|---|---|
| PID (from Bund) | `eu.europa.ec.eudi.pid.1` | family_name, given_name, birth_date, personal_administrative_number (hashed), residence_address (selective) |
| Fahrerlaubnis | `de.bayern.dl.1` (mDL-compatible) | licence_categories, issue/expiry, restrictions |
| Ehrenamtskarte | `de.bayern.eak.1` | validity tier (standard/gold), organisation, card_number |
| Familienpass | `de.bayern.familienpass.1` | children_count, family attributes |
| Jagdschein | `de.bayern.jagdschein.1` | validity period, districts |
| Europass Diploma | `eu.europa.eu.europass.diploma.1` (W3C VC 2.0) | qualification, EQF level, learning outcomes, issuer |

Selective disclosure via **SD-JWT salted disclosures** (remote) and mdoc
**device-signed element throttling** (proximity). Age predicates (Topic G):
`over_18`, `over_16` derived without revealing birth date.

## 5. Presentation & protocols (ARF Ch. 6)

- **Remote:** OpenID4VP over the presentation definition flow; cross-device
  via wallet-attested client (client attestation extension, cf. Keycloak
  attestation auth prototype in the EU reference implementations)
- **Proximity:** ISO/IEC 18013-5 BLE/NFC device engagement for supervised
  scenarios (police checks, pharmacy) per Annex 4.04/4.05
- **QES (Annex 4.06–4.12):** qualified e-signature flows channelled through the
  wallet for Bavarian administrative acts (Bescheid signatures, student enrolment)

## 6. Trust & revocation

- Revocation: Token Status List (TSLS) per issuer; wallet checks before
  presenting; status list hosted by BLfDS with 24 h update SLA
- Trust anchors: dual retrieval from Trusted Lists **and** LoTEs (ARF v3.0.0)
- RP presentation policy: Bavarian services request **minimum necessary**
  attributes; deviating disclosure policies documented per Topic D

## 7. Europass track (draft for EUROPASS)

See `docs/europass-mapping.md`. Bavarian qualifications are issued as
Europass Digital Credentials (EDC v5, W3C VC 2.0) **in the same wallet**, making
BAYERNPASS the reference model for a European education-credential wallet.

## 8. Compliance summary (selected HLRs)

| HLR cluster | Coverage |
|---|---|
| WUAs + integrity (CIR 2024/2979) | Wallet Unit Attestation at issuance; runtime integrity checks |
| Notifications (CIR 2024/2980) | Wallet participates in ecosystem notifications for revoked/misused units |
| Protocols & interfaces (CIR 2024/2982) | OpenID4VCI/OpenID4VP profiles frozen per TS1–TS12 |
| W-RP registration (CIR 2025/848) | Bavarian RPs registered federally, scoped as *Relying Party Services* |
| Accessibility (ARF Ch. 8) | Prototype ships with WCAG 2.2 AA target, German plain-language mode |
| Data protection | Art. 5a eIDAS 2 principles: no tracking, presentation logs user-held (Topic H), export/portability (Topic N) |
