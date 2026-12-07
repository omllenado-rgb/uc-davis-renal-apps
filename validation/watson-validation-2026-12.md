# Watson Formula Validation Pack — TBW Calculator

**Goal:** demonstrate that the unit's TBW calculator accurately implements the Watson (1980) equations and produces outputs consistent with independently verified calculations, supporting standardization of TBW estimation across the department. Once validation completes, the calculator is intended to **replace the unit's current spreadsheet-based TBW calculator** as the standard TBW method.

**Prepared for:** Vincent Paracuelles, RN — validation review
**For co-review/sign-off:** Dr. Chin (clinical input/approval), IT review (deployment governance)
**Date:** December 2026
**Tool:** TBW calculator, uc-davis-renal-apps (GitHub Pages + Netlify)

---

## Validation flow at a glance

> Published Watson (1980) equations → independent reference calculations (published worked examples) → secondary manual verification (hand calculations) → Renal CQI comparator (after methodology inspection) → same values entered into our TBW calculator → PASS / FLAG / MISMATCH assessment → de-identified results sheet → review and sign-off.

## 1. Intended use

This calculator is intended to provide a standardized estimate of total body water using the Watson anthropometric equations. The unit's current TBW calculator is a spreadsheet that lives on the charge nurse's computer, so access to it is limited to whoever is at that workstation; not every nurse can open it. This tool makes the same Watson calculation available to every nurse on the unit, on demand, from their own phone or any workstation, and is intended to **replace the spreadsheet as the unit's standard TBW calculation method** once validation completes. It serves as a clinical calculation aid and does not replace clinician judgment or direct measurement methods when clinically indicated.

## 2. The equations we implement

The calculator implements the Watson adult equations exactly as published:

> "The equations that gave the best fit were for males: total body water = 2.447 − 0.09516 A + 0.1074 height + 0.3362 weight (liters) (yr) (cm) (kg) (SD: 3.76, r2: 70.4%); and for females: total body water = −2.097 + 0.1069 height + 0.2466 weight (liters) (cm) (kg) (SD: 3.60, r2: 73.6%)."
> — Watson PE, Watson ID, Batt RD. "Total body water volumes for adult males and females estimated from simple anthropometric measurements." *Am J Clin Nutr* 1980;33(1):27-39 (https://doi.org/10.1093/ajcn/33.1.27)

- **Male:** TBW = 2.447 − 0.09516 × age + 0.1074 × height + 0.3362 × weight
- **Female:** TBW = −2.097 + 0.1069 × height + 0.2466 × weight

The same coefficients are printed by the Medscape "Total Body Water (Watson Formula)" calculator and the Quanta body water calculator (audited Aug 2026), which serve as independent corroboration.

## 3. Alignment cross-checks — published worked examples

The implementation reproduces the published worked examples to the digit:

| Case | Inputs | Published expected | This calculator |
|---|---|---|---|
| Quanta worked example (male) | 35 y, 180 cm, 80 kg | 45.3444 L | 45.344 L |
| Quanta variant (male, 100 kg) | 35 y, 180 cm, 100 kg | 52.0684 L | 52.068 L |
| Quanta female, same body | 35 y, 180 cm, 80 kg | 36.873 L | 36.873 L |

All three cases were verified by hand directly from the published Watson equations; the hand calculations matched both the web application outputs and the independently published reference values within rounding tolerance (±0.05 L). This manual verification provides an independent layer beyond calculator-to-calculator comparison.

## 4. Real-patient validation workflow

The validation runs on real cases pulled from the department's Renal CQI (Continuous Quality Improvement) records. A minimum of 20 to 30 representative cases will be evaluated, spanning both sexes and a range of ages, heights, and weights consistent with the unit's population.

1. **Pull the tabulated data.** Cases come from the Renal CQI records, where each patient's tabulated entry already carries a TBW value calculated by the CQI program.
2. **De-identify at capture.** Test numbers only (T-01, T-02, ...); no names, MRNs, or DOBs are recorded alongside the test data.
3. **Inspect the CQI's TBW methodology.** Before the CQI values serve as comparators, the CQI records' calculation method will be inspected to confirm which formula the CQI values were derived from — the goal is the same Watson implementation (same coefficients, correct sex split, correct units). If the CQI's method differs, the difference is documented in this pack before any comparison is scored. Because a quality program's calculation method is not always visible to end users, direct inspection of its source is what makes the CQI values an evidence-grade comparator.
4. **Enter the cases in the TBW calculator.** Following the record layout of the CQI data — Sex, Age, Height, Weight — the same values are entered into the TBW calculator, which produces the Watson TBW volume. The calculator's TBW volume is then compared against the CQI record's tabulated TBW value for the same patient encounter.
5. **Secondary manual verification.** A representative subsample of cases (at least one in five, inclusive of both sexes) will be verified by hand directly from the published equations. The hand results must match both the CQI and web application outputs within rounding tolerance; any exception is raised for review before the sample counts toward validation.
6. **Acceptance criteria.** A tolerance of ±0.05 L was selected to account for display rounding to two decimals while still requiring computational equivalence between implementations. PASS requires agreement within that tolerance; MISMATCH indicates a discrepancy larger than display rounding and triggers re-entry and investigation. A FLAG records a TBW outside the age-aware plausibility band — TBW as a share of body weight declines with age, so the bands are: men under 65 = 50 to 65 percent, men 65 and over = 45 to 62 percent, women under 65 = 45 to 60 percent, women 65 and over = 40 to 55 percent. A FLAG routes the case for clinical interpretation rather than treating it as an implementation fault; even legitimate outliers fall inside Watson's own error envelope, reported at SD 3.76 L.
7. **Record and attach results.** Case results are recorded in a de-identified results sheet (Test number, Sex, Age, Height, Weight, calculator TBW, CQI TBW, verdict) and attach to this pack for review by Vincent, Dr. Chin, and IT.

## 5. Validation conclusions

**Validated (on completion of the workflow above):**

- Correct implementation of the published Watson equations.
- Reproduction of published reference calculations.
- Consistent agreement with independently verified comparator calculations.

**Not validated:**

- Agreement with direct TBW measurements (isotope dilution, bioelectrical impedance).
- Clinical outcomes associated with TBW-guided decisions.
- Predictive performance in specific patient populations.

## 6. Governance

1. **IT review:** requested. The application performs all calculations client-side within the user's browser. No patient information is transmitted, logged, or interfaced to any external system: the tool does not connect to the EHR or to any institutional database. There is no backend, no account system, and no telemetry. Case-by-case results are recorded on a de-identified results sheet kept by the validating nurse.
2. **Dr. Chin input and approval:** requested. The open judgment question: how to label plausibility flags at population extremes (see the FLAG definition in the workflow), plus general endorsement of Watson anthropometrics for unit use.
3. **CQI methodology inspection:** step 3 of the workflow above — performed before Renal CQI values are treated as comparators.
4. **Deployment hold:** feature changes beyond the current calculator hold until the reviews above complete.

## 7. Sign-off

| Role | Name | Decision (approve / approve with conditions / hold) | Date |
|---|---|---|---|
| Prepared by | Oliver Llenado, RN | Prepared | 2026-12 |
| Clinical validation | Vincent Paracuelles, RN | | |
| Medical director review | Dr. Chin | | |
| IT review | | | |
