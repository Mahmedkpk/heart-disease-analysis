# Can a few routine tests predict heart disease? A decision tree

A three-person team project by **Ahmed Muhammad, Joy Umejiego and Sandra Igboanugo** (DATA 601, University of Calgary, Fall 2026). Python, pandas and scikit-learn.

![Tree depth vs accuracy](tree-depth.jpg)

**Result:** a 4-level decision tree correctly classifies **81%** of 154 unseen patients (vs 51% for always guessing "disease"), catching 65 of 79 sick patients (recall 0.82, precision 0.80). One question about chest pain type alone already gets 77%.

---

## What we did

1. **Explored** 920 patients from four hospitals in the UCI Heart Disease dataset. Stress-test markers moved most with disease (Spearman): exercise angina +0.50, ST depression +0.43, max heart rate −0.40.
2. **Found the gaps came from hospitals, not patients.** The vessel scan, thallium test, ST slope and cholesterol were missing for most patients outside Cleveland, and cholesterol for every Swiss patient. Filling them would teach the tree which hospital skipped a test, so we dropped those four columns and kept **766 patients** from all four hospitals. That lifted recall from 0.64 to 0.82 compared with keeping the columns and dropping patients.
3. **Prepared** the data: yes/no to 1/0, one-hot chest pain type and resting ECG, severity 0 to 4 turned into disease yes/no. Hospital was left out on purpose, since disease rates ran from 36% to 98% by hospital.
4. **Modelled.** An unlimited tree hit 100% on training and 73% on new patients (15 levels, 139 leaves). Limiting depth and comparing 1 to 10 levels, a 4-level tree did best at 80.5%.
5. **Interpreted** with permutation importance: asymptomatic chest pain (10.5 points), ST depression (6.9) and exercise angina (3.9) matter most. Exercise angina had the strongest correlation but ranks third, because it overlaps with ST depression from the same stress test.

## Limitations

- A first screen, not a diagnosis: it still misses about 1 in 6 sick patients.
- All patients were referred for testing, in 1981 to 1984.
- The test set also helped pick the tree depth, so 81% may be slightly optimistic.

## Files

- `eda.ipynb`: Project 1, exploratory analysis.
- `decision_tree.ipynb`: the full analysis. Run top to bottom; the data downloads with `kagglehub` and every random step uses `random_state=42`.
- `slides.pdf`: the team's presentation.
