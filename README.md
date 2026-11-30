# Comparative Development of Common Technical Documents (CTD) for Paracetamol: EU and GCC Regulatory Submissions

This project contains two independent mock **Common Technical Document (CTD)** dossiers for a generic **Paracetamol 500 mg film-coated tablet**. Both follow the **ICH M4** structure. One is prepared for the **European Union** (Decentralised Procedure, Directive 2001/83/EC Art. 10(1)). The other is prepared for the **Gulf Cooperation Council** (Gulf Health Council central registration and the Saudi FDA). A **comparative regulatory analysis** sets out how the two dossiers differ.

> ⚠️ **Academic simulation.** The applicant ("Exemplar Pharmaceuticals Ltd"), product name, batch data, stability results and bioequivalence study results are **fictitious**. The regulatory requirements, guideline references and scientific data on paracetamol are drawn from **primary sources**: EMA, the European Commission, ICH, EDQM, SFDA, the Gulf Health Council, Cochrane, PubMed and EMC. This is not a real regulatory submission.

## Repository Structure

```
├── README.md
├── Comparative-Analysis/
│   └── EU-vs-GCC-CTD-Comparative-Analysis.md    ← key deliverable
├── EU-CTD/
│   ├── Module-1-Regional/      1.0 Cover letter & M1 overview · 1.3.1 SmPC (QRD)
│   ├── Module-2-Summaries/     2.1–2.2 · 2.3 QOS · 2.4/2.6 Nonclinical · 2.5 Clinical Overview · 2.7 Clinical Summary
│   ├── Module-3-Quality/       3.2.S Drug Substance · 3.2.P Drug Product (Zone II stability)
│   └── Module-5-Clinical/      5.0 TOC & 5.4 References · 5.3.1.2 BE Study Synopsis
├── GCC-CTD/
│   ├── Module-1-Regional/      1.0 Cover letter & M1 (incl. 1.7 declarations, 1.8 pricing) · 1.3 SPC + bilingual PIL
│   ├── Module-2-Summaries/     2.1–2.2 · 2.3 QOS · 2.4/2.6 · 2.5 · 2.7
│   ├── Module-3-Quality/       3.2.S · 3.2.P (Zone IVa stability, nitrosamine sections)
│   └── Module-5-Clinical/      5.0 TOC & 5.4 References · 5.3.1.2 BE Synopsis + GCC annexes
└── references/
    ├── eu-regulatory-framework-notes.md
    ├── gcc-regulatory-framework-notes.md
    └── paracetamol-scientific-notes.md
```

**Module 4** (nonclinical study reports) is not populated in either dossier. Generic applications rely on the published literature, which is summarised in Module 2.4. In the GCC dossier, Module 4 is listed and marked "Not applicable", as SFDA rules require.

## Product and Regulatory Strategy

| | EU | GCC |
|---|---|---|
| Legal basis / pathway | Art. 10(1) generic, **DCP** (RMS Ireland) | **GCC-DR central registration**, then national registration (SFDA eSDR) |
| Reference product | Panadol 500 mg (EU-authorised) | Panadol 500 mg (GCC-marketed), bridged to the EU-sourced batch |
| Module 1 standard | EU M1 eCTD Spec v3.1.1 | SFDA Data Requirements v4.0, GCC M1 Spec v1.5 |
| Stability | 25 °C/60% RH, giving a 36-month shelf life with no special storage | **30 °C/65% RH**, giving a 24-month shelf life, "Store below 30 °C" |
| BE evidence | EXP-PCM-BE-01, per the EMA paracetamol product-specific BE guidance Rev. 2 and ICH M13A | Same study, plus GCC annexes (approved CRO, reference product bridging, Excel data) |
| Labelling | QRD template, national language, Braille | **Bilingual Arabic/English**, SFDA adverse event contacts |
| Timeline | 210 days, plus a 30-day national phase | 250 working days (SFDA Regular B) |

## Key Differences

See [Comparative-Analysis/EU-vs-GCC-CTD-Comparative-Analysis.md](Comparative-Analysis/EU-vs-GCC-CTD-Comparative-Analysis.md).

1. **Climatic zone.** The EU is Zone I/II and the GCC is Zone IVa. This changes the stability conditions, the shelf life and the storage statement.
2. **Module 1 content.** Only the GCC dossier needs:
   - alcohol-free and pork-free declarations
   - legalised CPP and GMP certificates
   - pricing forms
   - physical samples
   - bilingual labelling
3. **Bioequivalence.** The GCC requires a GCC-marketed reference product and an approved BE centre, and accepts Class I-only BCS biowaivers. The EU accepts Class I and III biowaivers under ICH M9 and has paracetamol-specific BE guidance.
4. **Pharmacovigilance.** The GCC (KSA) requires a local QPPV. The EU requires a QPPV in the EEA.

## Guidelines Applied

**ICH**
- M4 (R4) / M4Q / M4S / M4E
- Q1A(R2), Q1B, Q1E
- Q3C, Q3D(R2)
- Q6A
- M7
- M9, M10, M13A
- E3, E6(R3)

**EU**
- Directive 2001/83/EC
- Regulation 726/2004
- Notice to Applicants Vol. 2A
- EU M1 Spec v3.1.1
- QRD template v10.4
- CPMP/QWP/122/02 Rev. 1
- CPMP/EWP/QWP/1401/98 Rev. 1
- EMA/CHMP/356877/2017 Rev. 2 (Paracetamol product-specific BE guidance)
- EMA/409815/2020 Rev. 24 (Nitrosamines)
- GVP Module V Rev. 2
- EMEA/CHMP/SWP/4447/00 Rev. 1 (ERA)
- Delegated Regulation 2016/161

**GCC / SFDA**
- Data Requirements for Human Drugs Submission v4.0
- GCC Module 1 Specifications v1.5
- Guidelines for Stability Testing v3.4
- Guidelines for Bioequivalence v3.2
- Labeling / SPC / PIL Guidance v3.3 + Templates v1.3
- GVP v4.0
- Regulatory Guidance for Submissions and Applications v1.0 (2026)

**Pharmacopoeia**
- Ph. Eur. monograph 0049 (Paracetamol)
- USP Acetaminophen Tablets

## Verification Status

Every source is listed with its URL in `references/`. Each fact is tagged there:
- **[V]** verified against the primary document
- **[S]** confirmed from an abstract or snippet only
- **[U]** unverified

### Open items to confirm

- [ ] The list of label items that must appear in Arabic (Appendix 1 of the SFDA labelling guidance v3.3)
- [ ] Whether GCC-DR and the non-KSA states still require a legalised CPP
- [ ] Whether the GCC accepts BCS Class III biowaivers
- [ ] The eCTD mandate in the UAE (EDE)
- [ ] Current SFDA and EU national fee schedules
- [ ] The current Ph. Eur. 11th-edition text of monograph 0049
- [ ] The tick-boxes in the EMA paracetamol product-specific BE guidance (BCS class, fasting/fed)
- [ ] The full texts of Kalantzi 2006 and Forrest 1982

*Prepared 30 November 2026.*
