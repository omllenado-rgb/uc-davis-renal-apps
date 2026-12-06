# Watson Formula Validation Pack — TBW Calculator

**Goal:** prove that the unit's TBW calculator produces results that align exactly with the Watson (1980) formula, supporting standardization of TBW estimation across the department. Validation runs on real cases pulled from unit records.

**Prepared for:** Vincent Paracuelles, RN — validation review
**For co-review/sign-off:** Dr. Chin (clinical input/approval), IT review (deployment governance)
**Date:** December 2026
**Tool:** TBW calculator, uc-davis-renal-apps (GitHub Pages + Netlify)

---

## 1. The equations we implement

The calculator implements the Watson adult equations exactly as published:

> "The equations that gave the best fit were for males: total body water = 2.447 − 0.09516 A + 0.1074 height + 0.3362 weight (liters) (yr) (cm) (kg) (SD: 3.76, r2: 70.4%); and for females: total body water = −2.097 + 0.1069 height + 0.2466 weight (liters) (cm) (kg) (SD: 3.60, r2: 73.6%)."
> — Watson PE, Watson ID, Batt RD. "Total body water volumes for adult males and females estimated from simple anthropometric measurements." *Am J Clin Nutr* 1980;33(1):27-39 (https://doi.org/10.1093/ajcn/33.1.27)

- **Male:** TBW = 2.447 − 0.09516 × age + 0.1074 × height + 0.3362 × weight
- **Female:** TBW = −2.097 + 0.1069 × height + 0.2466 × weight

The same coefficients are printed by the Medscape "Total Body Water (Watson Formula)" calculator and the Quanta body water calculator (audited Aug 2026), which serve as independent corroboration.

## 2. Alignment cross-checks — published worked examples

The implementation reproduces the published worked examples to the digit:

| Case | Inputs | Published expected | This calculator |
|---|---|---|---|
| Quanta worked example (male) | 35 y, 180 cm, 80 kg | 45.3444 L | 45.344 L |
| Quanta variant (male, 100 kg) | 35 y, 180 cm, 100 kg | 52.0684 L | 52.068 L |
| Quanta female, same body | 35 y, 180 cm, 80 kg | 36.873 L | 36.873 L |

(All three are computed by hand on the page and agree to the displayed precision.)

## 3. Real-patient validation workflow

The validation runs entirely on real cases pulled from unit records:

1. **Pull the tabulated data.** Cases come from unit records, where entries were already calculated by the pre-made Excel spreadsheet calculator in use.
2. **De-identify at capture.** Test numbers only (T-01, T-02, ...); no names, MRNs, or DOBs go on the form or into any export.
3. **Inspect the Excel calculator's formula.** Before its values serve as comparators, the spreadsheet's formula cells will be inspected cell-by-cell to confirm the implementation matches the Watson equations above (same coefficients, correct sex split, correct units). Excel is a black box to most users; opening the formula is what makes its output an evidence-grade comparator.
4. **Enter the cases on the TBW Validation Data Form.** The form (`tbw-validation-form.html`, linked from the apps landing page) takes manual entry one case at a time, following the record layout: Sex, Age, Height, Weight, then the two TBW values. For each case it computes the expected TBW with our calculator's Watson formula and compares it against the spreadsheet's value.
5. **Score every case.** PASS when both agree within 0.05 L. FLAG when TBW sits outside the 45 to 65 percent plausibility band — expected behavior at some extremes (very young, short, low-weight men can exceed 65 percent because the equation's height term dominates; the original paper reports SD 3.76 L, so individual outliers of that size fall inside its own error envelope). MISMATCH when the two values disagree by more than 0.05 L — re-enter before the next case; a mismatch is exactly the discrepancy this validation exists to surface.
6. **Export and attach.** The form exports a de-identified CSV; results attach to this pack for review by Vincent, Dr. Chin, and IT.

## 4. What this pack does and does not claim

It does claim: the implementation matches the Watson 1980 equations exactly, reproduces published worked examples to the digit, and its comparison engine scores real cases against those equations automatically.

It does not claim: agreement with measured total body water (isotope dilution or BIA) for any specific patient. Watson is an anthropometric estimate with SD 3.76 L (men) and 3.60 L (women).

## 5. Governance

1. **IT review:** requested. The calculator and the validation form are static HTML with no backend, no data capture, and no PHI.
2. **Dr. Chin input and approval:** requested. The open judgment question: how to label plausibility flags at population extremes (see the FLAG definition above), plus general endorsement of Watson anthropometrics for unit use.
3. **Excel formula inspection:** step 3 of the workflow above — performed before the spreadsheet values are treated as comparators.
4. **Deployment hold:** feature changes beyond the current calculator hold until the reviews above complete.

## 6. Sign-off

| Role | Name | Decision (approve / approve with conditions / hold) | Date |
|---|---|---|---|
| Prepared by | Oliver Llenado, RN | Prepared | 2026-12 |
| Clinical validation | Vincent Paracuelles, RN | | |
| Medical director review | Dr. Chin | | |
| IT review | | | |
