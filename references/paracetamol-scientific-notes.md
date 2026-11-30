# Paracetamol: Verified Scientific Notes (for Modules 2, 3 and 5)

> Compiled 30 Nov 2026.
> Tags: **[V]** checked against the fetched source · **[S]** taken from a search snippet or abstract only · **[U]** unverified; check before relying on it.

## A. Drug substance

| Property | Value | Source |
|---|---|---|
| INN / USAN | Paracetamol / Acetaminophen | Ph. Eur. 0049 [V] |
| Chemical name | N-(4-hydroxyphenyl)acetamide | Ph. Eur. 0049 (BP 2013 reproduction) [V] https://www.drugfuture.com/Pharmacopoeia/BP2013/data/7115.html |
| CAS / formula / MW | 103-90-2 / C8H9NO2 / 151.16 g/mol | PubChem CID 1983 [MW: U] https://pubchem.ncbi.nlm.nih.gov/compound/1983 |
| Appearance | White or almost white crystalline powder | Ph. Eur. [V] |
| Melting point | 168–172 °C (Ph. Eur. Identification A); 169–170.5 °C (Merck Index) | [V] |
| Solubility | Sparingly soluble in water (~14 mg/mL at 25 °C); freely soluble in ethanol 96%; very slightly soluble in methylene chloride | Ph. Eur.; HSDB [V] |
| pKa | 9.38 | HSDB (Dastmalchi 1995) [V] |
| log P | 0.46 | HSDB, DrugBank [V] |
| Polymorphs | Form I: monoclinic, stable, the commercial form. Form II: orthorhombic, metastable, compresses better. Form III: unstable | [S] https://link.springer.com/article/10.1023/A:1016079400592 |
| Chirality | None | EMA product-specific BE guidance (PSBG) [V] |

**Synthesis**
- Common route: phenol → 4-nitrophenol → hydrogenation to 4-aminophenol → acetylation with acetic anhydride [S].
- Hoechst-Celanese route: 4-hydroxyacetophenone → oxime → Beckmann rearrangement [S/U].

**Ph. Eur. 0049 key specification** [V] (BP 2013 reproduction):
- Assay: 99.0–101.0% on the dried substance, by cerimetric titration after acid hydrolysis.
- Identification:
  - A: melting point
  - B: UV absorbance at 249 nm, A(1%, 1 cm) 860–980
  - C: IR spectrum
  - D: colour reaction with dichromate
  - E: acetyl reaction
- Related substances by LC:
  - Impurity K (4-aminophenol) ≤ 50 ppm
  - Impurity J (N-(4-chlorophenyl)acetamide) ≤ 10 ppm
  - Impurity F (4-nitrophenol) ≤ 0.05%
  - Unspecified impurities ≤ 0.05% each; total ≤ 0.1%
- Other tests: loss on drying ≤ 0.5%; sulfated ash ≤ 0.1%; heavy metals ≤ 20 ppm. Current editions may have replaced the heavy metals test with ICH Q3D [U].
- Storage: protect from light.
- Specified impurities A–K are named in the monograph.

## B. Reference product

**Panadol Original 500 mg film-coated tablets (Haleon)**, EMC SmPC [V]: https://www.medicines.org.uk/emc/product/6474/smpc

- Tablet core: maize starch, potassium sorbate, purified talc, stearic acid, povidone, pregelatinised starch.
- Film coat: hypromellose, triacetin, carnauba wax.
- Shelf life: 48 months. No special storage conditions.
- Pack: PVC/aluminium blisters.

**USP Acetaminophen Tablets** [V] (USP35): https://www.drugfuture.com/Pharmacopoeia/USP35/data/v35300/usp35nf30s0_m200.html
- Assay: 90.0–110.0% of label claim.
- Dissolution: 900 mL pH 5.8 phosphate buffer, paddle at 50 rpm, Q = 80% at 30 min, UV detection at about 243 nm.

## C. Nonclinical

**Mechanism of action**
- Inhibits central COX through its peroxidase site; the effect is lost where peroxide tone is high, as in inflamed tissue. Graham et al., Inflammopharmacology 2013;21:201–232 [S] https://pubmed.ncbi.nlm.nih.gov/23719833/
- Metabolite AM404, formed by FAAH, acts at TRPV1 and CB1 [S]. https://www.frontiersin.org/articles/10.3389/fphar.2020.580289/full

**Toxicity**
- Hepatotoxicity: CYP2E1/1A2/3A4 produce NAPQI → glutathione depletion → centrilobular necrosis [V]. FDA Ofirmev label: https://www.accessdata.fda.gov/drugsatfda_docs/label/2010/022450lbl.pdf
- Acute toxicity (LD50) [V], PubChem/HSDB:

  | Species | Route | LD50 |
  |---|---|---|
  | Rat | Oral | 2400 mg/kg |
  | Mouse | Oral | 338 mg/kg |

- Genotoxicity [V], Ofirmev label:
  - Ames test negative.
  - Clastogenic in vitro.
  - In rats, clastogenic at 1500 mg/kg/day but not at 750 mg/kg/day (threshold effect).
- Carcinogenicity:
  - NTP 2-year studies: equivocal finding (mononuclear cell leukaemia) in female rats only [V].
  - IARC Group 3 [S]: https://inchem.org/documents/iarc/vol73/73-15.html
- Reproductive toxicity:
  - Rodents at ≥ 1.2× the maximum human daily dose (MHDD): reduced testicular weight and spermatogenesis [V].
  - EU SmPC 5.3: no conventional reproductive toxicity studies are available [V].

## D. Pharmacokinetics

**Absorption**
- Nearly complete; Cmax at 30–60 min; t½ 1–4 h (EMC §5.2) [V].
- Bioavailability 70–90%, dose-dependent. Forrest, Clements & Prescott, Clin Pharmacokinet 1982;7:93–107 [S]

**Distribution**
- Vd about 0.9 L/kg [S].
- Protein binding: 10–25% at therapeutic doses; 20–30% in overdose [V].

**Metabolism and excretion**
- Urinary recovery within 24 h: 85–95% of the dose [S] (Forrest 1982):
  - glucuronide ~55%
  - sulfate ~30%
  - unchanged drug ~4%
  - mercapturate and cysteine conjugates ~4% each, so CYP oxidation accounts for about 5–10%

**Half-life by age group** (FDA IV label) [V]:

| Age group | t½ |
|---|---|
| Adults | 2.4 h |
| Children | 3.0 h |
| Neonates | 7.0 h |

**Special populations**
- Renal impairment: use a longer dosing interval if CrCl ≤ 30 mL/min.
- Elderly: no PK difference.

## E. Efficacy

- **Toms et al., Cochrane CD004602 (2008)** [V]: 51 RCTs, n = 5762.
  - NNT for ≥ 50% pain relief over 4–6 h: 3.5 (2.7–4.8) for 500 mg; 3.6 (3.4–4.0) for 1000 mg.
  - Adverse events similar to placebo.
  - https://www.cochrane.org/evidence/CD004602_single-dose-oral-paracetamol-acetaminophen-postoperative-pain-relief-adults
- **Moore et al., Cochrane overview CD008659 (2015)** [S].
- **Machado et al., BMJ 2015;350:h1225** [S]:
  - Low back pain: ineffective.
  - Osteoarthritis: −3.7/100 points, not clinically important.
  - About 4× higher odds of abnormal liver function tests.
- **Leopoldino et al., Cochrane CD013273 (2019)** [S]: hip/knee osteoarthritis, −3.23/100 points, not clinically important.
- **Fever:** the indication is in EMC §4.1 [V]. No specific meta-analysis was retrieved [U].

## F. Safety

- **Adverse reactions (very rare):**
  - Thrombocytopenia, agranulocytosis.
  - Anaphylaxis.
  - Serious skin reactions.
  - Bronchospasm in patients sensitive to aspirin or NSAIDs.
  - Hepatic dysfunction.
  - High anion gap metabolic acidosis (HAGMA), frequency not known.
  - Source: EMC §4.8 [V].
- **Overdose:**
  - Liver damage is possible at ≥ 10 g, or ≥ 5 g in patients with risk factors (EMC §4.9) [V].
  - MHRA 2012: a single IV acetylcysteine treatment line at 100 mg/L at 4 h [S].
- **Maximum dose:** 4 g in 24 h [V].
- **Interactions** [V]:
  - Metoclopramide and domperidone speed absorption; colestyramine slows it.
  - Prolonged use raises the INR with warfarin.
  - Flucloxacillin: HAGMA risk.
  - Enzyme inducers and alcohol increase hepatotoxicity risk.
- **Pregnancy:**
  - EMA, 23 Sep 2025 (updated 20 Jan 2026) [V]: *"no evidence that taking paracetamol during pregnancy causes autism"*; EU advice unchanged. https://www.ema.europa.eu/en/news/use-paracetamol-during-pregnancy-unchanged-eu
  - FDA, 22 Sep 2025 [S]: started a label-change process; a causal link has not been established.
- **Skin reactions:** FDA Drug Safety Communication, 1 Aug 2013 [S]: SJS, TEN and AGEP. https://www.fda.gov/drugs/drug-safety-and-availability/fda-drug-safety-communication-fda-warns-rare-serious-skin-reactions-pain-relieverfever-reducer

## G. Posology (EMC 6474) [V]

| Patient group | Dose |
|---|---|
| Adults and children aged 16 and over | 500–1000 mg, up to 4 times daily |
| Children aged 10–15 | 500 mg, up to 4 times daily |
| Under 10 | Not recommended |

- Leave at least 4 h between doses.
- Do not exceed 4 g in 24 h.

## H. BCS classification and bioequivalence

- **Kalantzi et al., J Pharm Sci 2006;95:4–14:** classified paracetamol as **BCS Class III** under the criteria then in use; a biowaiver is justified if dissolution is rapid [V via FIP compendium]. https://fip.org/file/1377
- **EMA PSBG Rev. 2:** treats paracetamol as "high solubility, >85% absorption", i.e. Class I-like [V].
- **ICH M9 solubility test:** 1000 mg ÷ 14 mg/mL ≈ 71 mL, well under the 250 mL limit, so paracetamol is highly soluble.
- **Published BE data:** NCT02504775 (fasting): AUC 90% CI about 88–102% [S]. Cmax is variable because absorption depends on gastric emptying.
