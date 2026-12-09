# Which routine tests point to heart disease, and by how much?

A logistic regression on the UCI Heart Disease dataset (DATA 603, Statistical Modelling, University of Calgary, Fall 2026).

A four-person team project by **Ahmed Muhammad, Divine Samuel, Joy Umejiego and Sandra Igboanugo**.

![Odds ratios for the final model](odds-ratios.jpg)

**Result:** our seven-marker model ranks unseen patients correctly with **AUC 0.923** (95% CI 0.875 to 0.972) and classifies **84.1%** of 132 held-out patients correctly, against 52.3% for always guessing "no disease". It catches 54 of 63 sick patients (sensitivity 0.857).


---

## The question

In DATA 601 our decision tree on this data got 81% of unseen patients right, but a tree can't say how much each marker raises the risk. Logistic regression gives every marker a size: an odds ratio with a confidence interval. So the question moved from "can we predict it?" to "how much does each routine test matter, once the others are accounted for?"

## Data

- 920 patients referred for angiography at four hospitals: Cleveland, Hungary, Switzerland and VA Long Beach (1981 to 1984). Source: [Kaggle, redwankarimsony/heart-disease-data](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data).
- A cholesterol or resting blood pressure of 0 is impossible, so those were set to missing. After that, the vessel scan (`ca`, 66% missing), thallium test (`thal`, 53%) and ST slope (`slope`, 34%) were too sparse to use and were dropped.
- Keeping cholesterol cost a hospital: Switzerland recorded none, so it drops out. **661 patients from 3 hospitals** remain, 47.5% with heart disease.
- The response is disease yes/no (severity levels 1 to 4 merged). The severity score itself was left out on purpose, since it gives the answer away.
- Stratified 80/20 split: **529 training, 132 test**. Every modelling choice uses the training patients only; the test set is scored once, at the end.

## Approach

1. **Explore.** Stress-test markers separate the groups: healthy patients reach a higher max heart rate, and their ST depression piles up at 0 while sick patients spread out. The largest overlap between predictors is age and max heart rate (r = −0.37).
2. **Build.** Full model with all 11 candidates, then stepwise AIC selection. A likelihood ratio test confirmed the six dropped terms add nothing (χ² = 4.25, df = 6, p = 0.64). AIC fell from 475.5 to 467.8.
3. **Check.**
   - Multicollinearity: every GVIF^(1/(2·Df)) is 1.10 or lower.
   - Interactions: 11 two-way terms improved fit jointly (χ² = 27.8, df = 11, p = 0.003), but only one passed on its own and BIC strongly preferred the simpler model (510.5 vs 551.7). Kept main effects for stability and interpretability.
   - Linearity of the log-odds: tested squared terms for max heart rate (p = 0.073) and cholesterol (p = 0.42). Neither justified, so both stay linear.
4. **Test** once on the 132 held-out patients.

## Findings

The final model keeps seven markers: chest pain type, ST depression, sex, exercise-induced angina, max heart rate, cholesterol and fasting blood sugar.

| Marker | Effect on the odds of heart disease |
|---|---|
| Male | × 3.9 |
| Exercise-induced angina | × 2.7 |
| Each unit of ST depression | × 2.2 |
| Fasting blood sugar > 120 | × 1.9 |
| Chest pain: typical, atypical or non-anginal (vs none) | lower odds; referred patients with no chest pain were sent in for another reason |

On unseen patients:

| Metric | Test (132 patients) |
|---|---|
| AUC | 0.923 (training 0.887) |
| Accuracy | 84.1% |
| Sensitivity | 0.857 (54 of 63) |
| Specificity | 0.826 (57 of 69) |
| Precision | 0.818 |

Together the seven markers explain disease status far better than an intercept-only model (χ² = 284.18, df = 9, p < 0.001). Performance held up on unseen patients, though one small test set can't rule out overfitting, and AUC says nothing about whether the predicted probabilities are well calibrated. In screening, a missed case costs more than a false alarm. A cut-off of 0.411 (Youden's index, chosen on training data) would catch more cases, but sensitivity was already 85.7% at 0.5, so we kept 0.5.

## Limitations

- Odds ratios show association, not cause.
- Referred patients from three hospitals in 1981 to 1984, about three-quarters men.
- One 132-patient test split; another split could move the scores a few points.
- The vessel scan and thallium test were too sparse to use, though the vessel scan is linked to disease in the Cleveland data.

## Files

- `analysis.Rmd`: the full analysis in R (dplyr, GGally, car, pROC).
- `slides.pdf`: the team's presentation.

**Stack:** R, tidyverse, GGally, car, pROC.
