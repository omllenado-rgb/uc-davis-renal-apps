# Watson Formula Validation Pack — TBW Calculator (v2, corrected coefficient)

**Correction (supersedes the December 4 v1 pack table):** the v1 document's patient table contained hand-transcription errors in several rows (male rows 2 to 20 and all female rows). The machine-generated CSV (`watson-validation-patients.csv`) was correct throughout and does not change. This document's table is now generated directly from the computation and matches the CSV. The conclusion that changes: the female rows are all in plausibility range, so only male cases 1 and 2 carry flags. Everything else (coefficient finding, cross-checks, governance) is unchanged.

**Prepared for:** Vincent Paracuelles, RN — validation review
**For co-review/sign-off:** Dr. Chin (clinical input/approval), IT review (deployment governance)
**Date prepared:** December 4, 2026 (table regenerated December 5, 2026)
**Tool:** TBW calculator, uc-davis-renal-apps (GitHub Pages + Netlify)
**Calculator version reviewed:** post-fix 2 (see section 1)

---

## 1. Finding: the male age coefficient was wrong in v1

Vincent's review prompt ("check the coefficient on the formula for male Watson") was correct. Version 1 of the calculator used:

- v1 (incorrect): male TBW = 2.447 − **0.09156** × age + 0.1074 × height + 0.3362 × weight

The coefficient 0.09156 is a digit-transposition typo that circulates in secondary literature. The original paper — the journal of record — states:

> "The equations that gave the best fit were for males: total body water = 2.447 − 0.09516 A + 0.1074 height + 0.3362 weight (liters) (yr) (cm) (kg) (SD: 3.76, r2: 70.4%); and for females: total body water = −2.097 + 0.1069 height + 0.2466 weight (liters) (cm) (kg) (SD: 3.60, r2: 73.6%)."
> — Watson PE, Watson ID, Batt RD. *Am J Clin Nutr* 1980;33(1):27-39 (https://doi.org/10.1093/ajcn/33.1.27)

Corroboration for 0.09516: Medscape "Total Body Water (Watson Formula)" calculator and the Quanta body water calculator (audited Aug 2026), both of which print 0.09516. The female equation in v1 (−2.097 + 0.1069 H + 0.2466 W) was already correct and is unchanged.

**Error magnitude of the v1 typo:** 0.0036 L per year of age. Example, my own test profile (52 years old, 183.9 cm, 82.5 kg): v1 output 45.17 L; corrected output 44.99 L. The error grows with age and vanishes for pediatric/young adults where this tool is not targeted anyway (input floor is age 18).

**Action taken:** the live calculator was corrected to 0.09516 on December 4, 2026, both in code and on the public sites. The formula displayed inside the app's info panel was updated to match. The same typo existed in the PD-Kt/V calculator's embedded Watson (V) and was corrected the same day.

## 2. Published worked examples — exact matches

The corrected implementation reproduces the published worked examples to the digit:

| Case | Inputs | Published expected | This calculator |
|---|---|---|---|
| Quanta worked example (male) | 35 y, 180 cm, 80 kg | 45.3444 L | 45.344 L |
| Quanta variant (male, 100 kg) | 35 y, 180 cm, 100 kg | 52.0684 L | 52.068 L |
| Quanta female, same body | 35 y, 180 cm, 80 kg | 36.873 L | 36.873 L |

(All three are computed by hand on the page and agree to the displayed precision.)

## 3. Simulated patient tests (n = 30)

Twenty men and ten women chosen to span the clinical ranges the unit sees: age 18 to 85, height 152 to 185 cm, weight 48 to 95 kg. All values below come from the corrected implementation. The same table ships as `watson-validation-patients.csv` next to this document for spreadsheet review.

| # | Sex | Age | Height (cm) | Weight (kg) | Watson TBW (L) | TBW % | Plausibility |
|---|---|---|---|---|---|---|---|
| 1 | M | 18 | 152 | 48 | 33.197 | 69.2 | CHECK (note 1) |
| 2 | M | 21 | 165 | 57 | 37.333 | 65.5 | CHECK (note 1) |
| 3 | M | 24 | 170 | 60 | 38.593 | 64.3 | PASS |
| 4 | M | 27 | 178 | 72 | 43.201 | 60.0 | PASS |
| 5 | M | 29 | 160 | 55 | 35.362 | 64.3 | PASS |
| 6 | M | 33 | 172 | 68 | 40.641 | 59.8 | PASS |
| 7 | M | 36 | 180 | 80 | 45.249 | 56.6 | PASS |
| 8 | M | 39 | 175 | 76 | 43.082 | 56.7 | PASS |
| 9 | M | 42 | 168 | 62 | 37.338 | 60.2 | PASS |
| 10 | M | 45 | 177 | 90 | 47.433 | 52.7 | PASS |
| 11 | M | 48 | 182 | 84 | 45.667 | 54.4 | PASS |
| 12 | M | 52 | 183.9 | 82.5 | 44.986 | 54.5 | PASS |
| 13 | M | 56 | 170 | 75 | 40.591 | 54.1 | PASS |
| 14 | M | 63 | 173 | 79 | 41.592 | 52.6 | PASS |
| 15 | M | 71 | 169 | 66 | 36.030 | 54.6 | PASS |
| 16 | M | 78 | 166 | 70 | 36.387 | 52.0 | PASS |
| 17 | M | 85 | 163 | 60 | 32.037 | 53.4 | PASS |
| 18 | M | 61 | 158 | 52 | 31.094 | 59.8 | PASS |
| 19 | M | 30 | 185 | 88 | 49.047 | 55.7 | PASS |
| 20 | M | 68 | 175 | 95 | 46.710 | 49.2 | PASS |
| 21 | F | 19 | 158 | 50 | 27.123 | 54.2 | PASS |
| 22 | F | 23 | 162 | 54 | 28.537 | 52.8 | PASS |
| 23 | F | 28 | 167 | 61 | 30.798 | 50.5 | PASS |
| 24 | F | 31 | 170 | 63 | 31.612 | 50.2 | PASS |
| 25 | F | 35 | 155 | 49 | 26.556 | 54.2 | PASS |
| 26 | F | 41 | 160 | 58 | 29.310 | 50.5 | PASS |
| 27 | F | 45 | 168 | 72 | 33.617 | 46.7 | PASS |
| 28 | F | 50 | 163 | 66 | 31.603 | 47.9 | PASS |
| 29 | F | 57 | 159 | 61 | 29.943 | 49.1 | PASS |
| 30 | F | 74 | 152 | 55 | 27.715 | 50.4 | PASS |

Female results span 46.7 to 54.2 percent of body weight, consistent with the published reference range for adult women (roughly 45 to 60 percent; the regression's constant favors the average woman in its 265-woman cohort). No female row requires a flag in this set.

**Note 1 (very young, short, low-weight men):** cases 1 and 2 produce TBW above the textbook 50 to 65 percent of body weight. This is a known property of the Watson regression at the short, light, young end, not an implementation error: the equation adds 0.1074 L per cm of height, which dominates for a light 152 cm adult. The original paper reports SD 3.76 L and r2 70.4 percent, meaning individual outliers of this size fall inside the equation's own error envelope. The paper's cohort was 458 men aged 18 to 96.

**Reviewer guidance:** the two flagged rows are exactly where Dr. Chin's judgment matters. If the unit prefers a bounded label (for example "estimate less reliable at BMI under 20 and over 40"), that is a wording change in the app, not a math change.

## 4. What this validation pack does and does not claim

It does claim: the implementation now matches the original 1980 equation exactly, reproduces published worked examples to the digit, and produces internally consistent results across a broad clinical input range.

It does not claim: agreement with measured total body water (isotope dilution or BIA) for any specific patient. Watson is an anthropometric estimate with SD 3.76 L (men) and 3.60 L (women). If the unit wants a device-based validation arm, BIA on 20 to 30 volunteers compared against this calculator would be the design, and that step needs the IT review Vincent raised.

## 5. Governance items Vincent raised

1. **Validate before deployment:** the coefficient correction is a bug fix on an already-public page, applied December 4, 2026. Feature deployment beyond this fix holds until your review and sign-off below.
2. **IT review:** requested. The app is static HTML with no backend, no data capture, and no PHI. The full file is `tbw-calculator.html` in the uc-davis-renal-apps repository.
3. **Dr. Chin input and approval:** requested. The open judgment question for Dr. Chin is note 1 above (edge-population labeling), plus general endorsement of Watson anthropometrics for unit use.
4. **Simulated 20 to 30 patient tests:** delivered as section 3, n = 30. Real-patient data capture now runs through `tbw-validation-form.html` (de-identified, stays in the browser, exports a CSV for this pack).

## 6. Sign-off

| Role | Name | Decision (approve / approve with conditions / hold) | Date |
|---|---|---|---|
| Prepared by | Oliver Llenado, RN | Prepared and corrected | 2026-12-04 / 05 |
| Clinical validation | Vincent Paracuelles, RN | | |
| Medical director review | Dr. Chin | | |
| IT review | | | |
