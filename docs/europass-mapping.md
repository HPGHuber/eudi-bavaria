# BAYERNPASS → EUROPASS: Qualification Mapping

BAYERNPASS doubles as the **draft for EUROPASS**: the education credentials of
the Bavarian wallet are issued in **Europass Digital Credentials (EDC v5)**
format, based on W3C Verifiable Credentials 2.0 and the European Learning Model
(ELM) taxonomy. A Bavarian diploma therefore *is* a European credential.

## Mapping table

| Bavarian qualification | Issuing body | Europass credential type | EQF | ELM (ESCO) annotation |
|---|---|---|---|---|
| Bayerisches Abitur (G8/G9) | Bayer. Staatsministerium für Unterricht und Kultus (via Gymnasien) | Diploma | 4 | ISCED-F 2013 major field; learning outcomes per LehrplanPLUS |
| Fachabitur / Fachhochschulreife | Fach-/Berufsoberschulen | Diploma | 4 | ISCED 354 |
| Mittlere Reife (M-Zug) | Mittelschulen | Diploma | 3 | ISCED 342 |
| IHK Abschluss (Kaufmann/-frau, Fachinformatiker …) | IHK für München und Oberbayern u. a. | Qualification + Certificate supplement | 3–4 | ESCO occupation code, EU Skills Profile |
| Meisterprüfung (Teile I–IV) | Handwerkskammer (HWK) | Qualification | 5–6 (DQR 4–5 → EQF mapping) | ISCED 455, EQF per BIBB mapping |
| Bachelor / Master (bayer. Hochschulen) | LMU, TUM, FAU, UniBW München … | Diploma + Diploma Supplement | 6 / 7 | ISCED-F field, ECTS credits per module |
| Doktorgrad | Promotionsausschüsse | Diploma | 8 | — |
| Deutsch-Test / Integrationskurse | BAMF-certified providers | Certificate | — | CEFR level (A1–C2) |
| Jagdschein (Jagdprüfung) | untere Jagdbehörden | Certificate | — | regulated profession per RL 2005/36/EG |
| Fahrerlaubnis Klassen AM–D | Landratsämter | Certificate | — | Directive 2006/126/EC categories |

## Why this makes BAYERNPASS a draft for EUROPASS

1. **One wallet, two credential families.** Identity attestations (PID, mDL,
   EAA) and education credentials (EDC) coexist in one wallet unit — exactly
   the model a European "EUROPASS wallet" needs.
2. **ELM-native claims.** EDC credentials store learning outcomes as
   `skos:Concept` references to the European Learning Model, so a Meisterbrief
   issued in Landshut is machine-readable in Athens without translation.
3. **Diploma Supplement automation.** The wallet generates the Europass
   Diploma Supplement from the credential's module list (ECTS, hours, grades).
4. **Cross-border verification.** EDC credentials are verifiable by any
   EU verifier through the wallet's OpenID4VP interface — the 2026 Cyprus/
   Erasmus+ EDC pilots already use this pattern.
5. **Path to union-wide scale.** Replace `de.bayern.*` namespaces with
   `eu.europa.eu.*` rulebook entries; the issuer network (IHK, HWK, universities)
   is already the EU-wide issuer set.

## Credential example (EDC v5 skeleton)

```json
{
  "@context": [
    "https://www.w3.org/ns/credentials/v2",
    "https://europass.europa.eu/documentation/schema/context.jsonld"
  ],
  "type": ["VerifiableCredential", "VerifiableAccreditation", "VerifiableDiploma"],
  "issuer": "did:web:ihk-muenchen.bayern.de",
  "validFrom": "2027-07-15T00:00:00Z",
  "credentialSubject": {
    "id": "did:key:z6Mk...",
    "fullName": "Leyla Yılmaz",
    "dateOfBirth": "2004-03-12",
    "learningAchievement": {
      "title": "Fachinformatikerin für Anwendungsentwicklung",
      "eqfLevel": 4,
      "iscedField": "0619",
      "learningOutcomes": [
        {"escoCode": "S1.2.1", "label": "Software entwerfen und implementieren"}
      ],
      "awardingBody": "IHK für München und Oberbayern",
      "gradingScheme": "IHK-Prüfungsordnung",
      "ectsCredits": null
    }
  },
  "proof": { "type": "DataIntegrityProof", "cryptosuite": "ecdsa-2019" }
}
```

*(Skeleton only — the prototype does not produce real signatures.)*

## Governance

- Bavarian qualification data feeds from **Schulverwaltung Bayern**
  (MeBIS/Schulverwaltungssoftware) and IHK exam registries
- Accreditation records follow the EDC *Verifiable Accreditation* pattern,
  anchored to the Bavarian ministry as accrediting authority
- Privacy: education credentials issued only on learner request (wallet-initiated),
  per Art. 5a eIDAS 2 user-control principles
