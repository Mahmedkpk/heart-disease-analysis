# Heart disease, three ways

Three team projects on one public dataset, from the Master of Data Science and Analytics at the University of Calgary (Fall 2026). Each course took the same 920 patients further with a different method.

**Team:** Ahmed Muhammad, Joy Umejiego and Sandra Igboanugo, joined by Divine Samuel for DATA 602 and 603.

| Course | Question | Method | Headline result |
|---|---|---|---|
| [DATA 601](601-decision-tree/) | Can a few routine tests predict heart disease? | Decision tree (Python, scikit-learn) | 81% of 154 unseen patients classified correctly |
| [DATA 602](602-hypothesis-tests/) | Do patients with heart disease differ on max heart rate, cholesterol and exercise angina? | t-tests and a two-proportion test, checked against 5,000-resample bootstrap intervals (R) | Max heart rate 20.5 bpm lower; angina about 4× as common |
| [DATA 603](603-logistic-regression/) | Which routine tests point to heart disease, and by how much? | Logistic regression with stepwise selection and diagnostics (R) | AUC 0.923 and 84.1% accuracy on 132 unseen patients |

## How the three fit together

- **601** explored the data and found that the gaps came from hospitals, not patients, so it dropped sparse columns instead of filling them. A shallow tree predicted well, but a tree can't say how much each marker matters.
- **602** tested markers one at a time with classical inference and confirmed each result with a bootstrap. Stress-test markers (max heart rate, exercise angina) separated the groups far better than cholesterol.
- **603** weighed the markers together in one model and gave each an odds ratio: men about 3.9×, exercise angina 2.7×, each unit of ST depression 2.2×. It agreed with the 601 tree and added the size of each effect.

## Data

[UCI Heart Disease dataset](https://doi.org/10.24432/C52P4X) (Janosi et al., 1989), via [Kaggle](https://www.kaggle.com/datasets/redwankarimsony/heart-disease-data): 920 patients referred for angiography at Cleveland, Hungary, Switzerland and VA Long Beach, 1981 to 1984. A copy is in [`data/`](data/). These are referred patients from the 1980s, so the results show association within this group, not causes or risk in the general population.
