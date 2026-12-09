# Which clinical markers separate heart disease patients? Tests vs bootstrap

A four-person team project by **Ahmed Muhammad, Divine Samuel, Joy Umejiego and Sandra Igboanugo** (DATA 602, Statistical Data Analysis, University of Calgary, Fall 2026).

**Result:** exercise stress-test markers separate patients with and without heart disease far better than cholesterol. Patients with heart disease reached a max heart rate **20.5 bpm lower** on average, and had exercise-induced angina **about 4 times as often** (59.5% vs 14.1%). Cholesterol was higher too, but only by about 14 mg/dl, so the groups overlap heavily. In all three cases the classical intervals and the 5,000-resample bootstrap intervals came out almost identical.


---

## Data

- UCI Heart Disease dataset via [Kaggle (redwankarimsony/heart-disease-data)](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data): 920 patients referred for suspected coronary artery disease at Cleveland, Hungary, Switzerland and VA Long Beach, 1981 to 1984.
- A cholesterol or resting blood pressure of 0 is impossible, so those were set to missing. Diagnosis (`num` 0 to 4) became a yes/no `diseased` flag.
- Each question uses the patients with that value recorded. All 123 Swiss patients lack cholesterol, so Switzerland drops out of that analysis. It also has a 93% disease rate, so this changes the sample mix.

## Questions and results

Each question got its hypotheses stated up front, assumption checks (violin and box plots for spread, QQ plots and histograms for normality), a conventional test, and a bootstrap percentile interval as a check that doesn't rely on normality.

| Marker | Diseased vs not | Test | Conventional 95% CI | Bootstrap 95% CI |
|---|---|---|---|---|
| Max heart rate (`thalch`) | 128.3 vs 148.8 bpm | Pooled t: t = −12.61, df = 863, p < 2.2e-16 | −23.7 to −17.3 bpm | −23.7 to −17.4 bpm |
| Cholesterol (`chol`) | 254.0 vs 240.2 mg/dl | Pooled t: t = 3.19, df = 716, p = 0.0015 | +5.3 to +22.4 mg/dl | +5.3 to +22.3 mg/dl |
| Exercise angina (`exang`) | 59.5% vs 14.1% | Two-proportion: z = 13.64, p ≈ 0 | +39.8 to +51.0 pts | +39.7 to +51.1 pts |

- **Max heart rate:** standard deviations were nearly equal (24.0 vs 23.6, ratio 1.02), so a pooled test fits. A diseased heart speeding up less under exertion fits the idea of chronotropic incompetence.
- **Cholesterol:** both groups are right-skewed (max 603 mg/dl), but the bootstrap agrees with the t-interval. The difference has the same direction at every hospital (Cleveland +9.5, Hungary +28.6, VA Long Beach +12.5 mg/dl), but with standard deviations near 60 mg/dl it is a weak screening marker on its own.
- **Exercise angina:** the clearest separation of the three, at about 4.2 times as common in the diseased group.

## Limitations

- Observational, so these are associations, not causes. Age, sex and other markers were not adjusted for here (the DATA 603 model does that).
- A convenience sample of referred patients from the early 1980s.
- Severity levels were merged into one "diseased" group.
- Rows with missing or impossible values were dropped per analysis, which could bias results if they weren't missing at random.

## Files

- `analysis.Rmd`: the full analysis in R (dplyr, ggplot2, mosaic), rebuilt from the report's code appendix.

**Stack:** R, tidyverse, mosaic.
