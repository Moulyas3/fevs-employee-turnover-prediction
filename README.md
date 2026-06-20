# Predicting Employee Turnover Intention from Federal Employee Survey Data

This repository holds the code for my MSc dissertation. The project looks at
whether the way an employee answers a workplace survey can tell us how likely
they are to leave their job — and, just as importantly, whether a model that
makes those predictions treats different groups of people fairly.

The work is built on the U.S. Federal Employee Viewpoint Survey (FEVS), a large
annual survey run by the Office of Personnel Management. I combined the 2023 and
2024 public-release files, trained a set of models to predict turnover
intention, checked those models for bias across demographic groups, and then
used SHAP to explain what actually drives the predictions in terms an HR team
could act on.

## What the project does

The analysis is split across four notebooks, one for each stage of the pipeline:

| Notebook | Stage | What happens |
|----------|-------|--------------|
| `fevs-1 (Data_prep).ipynb` | Data preparation & EDA | Harmonise the 2023 and 2024 files down to their shared columns, turn the `DLEAVING` question into a binary "staying vs leaving" target, deal with missing answers, and explore the data through distributions and correlations. |
| `fevs-2 (Model_build).ipynb` | Modelling | Train and compare five classifiers using a consistent train/test split, 5-fold cross-validation and tuned hyperparameters. |
| `fevs-3 (Fairness_analysis).ipynb` | Fairness | Measure each model against demographic parity, equal opportunity and false-positive-rate differences across sex, age, race, ethnicity and disability status, then weigh up the accuracy–fairness trade-off. |
| `fevs-4 (SHAP).ipynb` | Explainability | Use SHAP to show which survey questions matter most, explain individual predictions with waterfall plots, and turn the findings into practical retention insights. |

### The target

The outcome I predict comes from the survey's `DLEAVING` question, which asks
whether a person is considering leaving their organisation. I group it into two
classes:

- **0 — Staying:** intends to stay (response A)
- **1 — Leaving:** intends to retire, move elsewhere in government, or leave the
  federal workforce entirely (responses B, C and D)

### The models

All five models are benchmarked the same way so the comparison is fair:
Logistic Regression, Random Forest, XGBoost, CatBoost and LightGBM. The three
gradient-boosting models are tuned with a randomised search; the simpler
baselines are kept at sensible defaults.

## The data

The project uses the FEVS Public Release Data Files for 2023 and 2024, published
by the U.S. Office of Personnel Management. The raw CSVs are large (around
140 MB each), so they are **not** stored in this repository. They can be
downloaded for free from OPM:

- https://www.opm.gov/fevs/

The smaller reference material that comes with each year's release — the
codebook, the read-me and the indices-and-dimensions guide — is kept under
`Datasets/`, so the variable names used in the notebooks make sense without
having to open the full data files.

The notebooks read the two CSVs from a Kaggle dataset. If you run them somewhere
else, just point the `PATH_2023` and `PATH_2024` variables at wherever you have
saved the files.

## Running the notebooks

The notebooks were written and run on Kaggle, but they will run anywhere with
Python 3 and Jupyter. For a local setup:

```bash
pip install -r requirements.txt
```

Then open the notebooks and run them in order, starting with `fevs-1`. Each one
saves the outputs the next stage needs, so working through them top to bottom
reproduces the whole analysis.

## Repository layout

```
.
├── notebooks/
│   ├── fevs-1 (Data_prep).ipynb         # data cleaning and EDA
│   ├── fevs-2 (Model_build).ipynb       # model training and comparison
│   ├── fevs-3 (Fairness_analysis).ipynb # fairness metrics
│   └── fevs-4 (SHAP).ipynb              # explainability and HR insights
├── Datasets/                            # OPM reference docs only (no raw data)
├── requirements.txt
├── LICENSE
└── README.md
```

## Author

**Moulya Shreedhara** — MSc dissertation project.

## Licence

This work is licensed under the Creative Commons Attribution 4.0 International
Licence (CC BY 4.0). You are free to share and adapt the material, including for
commercial purposes, as long as you give appropriate credit to Moulya
Shreedhara. The full terms are in the [LICENSE](LICENSE) file.
