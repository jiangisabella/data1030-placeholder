# Predicting NLRB Union Election Outcomes

DATA1030 Fall 2026 final project, Brown University Data Science Institute  
Team name: Placeholder   
Team members: Yanan Jiang, Sima Raha, Cunyan Ma, Niharika Adari, Sydney Meza

## Overview

This project predicts whether a union wins a National Labor Relations Board (NLRB)
representation election, using only information available before the vote. We built the
dataset ourselves by extracting the NLRB's monthly election reports (FY2012–FY2026) from
PDFs and scraping each case's docket and participant list from nlrb.gov, giving 15,296
single-union elections (unions won 70.8%). A lost election blocks a new one in the same
unit for 12 months, so the goal is to help a union's organizers see which scheduled
elections are most at risk and where to focus their resources.

Because many employers have more than one election, we split by employer: GroupShuffleSplit
holds out 20% of employers as the test set and GroupKFold (5 folds) tunes the models on the
rest. We compare L1/L2 logistic regression, KNN, random forest and XGBoost by log loss over
5 random states. The best model, XGBoost, reaches a test log loss of 0.552 ± 0.008 against a
baseline of 0.607 ± 0.011 (predicting the win rate, about 71%, for every election), and a
ROC AUC of 0.704. We interpret it with permutation importance, XGBoost's gain and SHAP.

## Data
All data comes from the National Labor Relations Board (NLRB):
- Monthly election reports (PDFs): https://www.nlrb.gov/reports/agency-performance/election-reports
- Case docket pages: https://www.nlrb.gov/search/case

The cleaned dataset, `data/elections_clean.csv`, has 15,296 single-union RC elections
(FY2012–FY2026) and 21 columns. The target is `union_won` (1 = union won, 0 = lost).
- Column descriptions: `data/data_description.txt`


## Setup
Developed with Python 3.14.6. Package versions are listed in `requirements.txt`.

The project runs in a virtual environment (`.venv`) inside the repo folder.

1. Create the venv and install the packages (run from the main repo folder):

       python -m venv .venv
       .venv\Scripts\activate              (macOS/Linux: source .venv/bin/activate)
       pip install -r requirements.txt

2. Register the venv as a Jupyter kernel:

       python -m ipykernel install --user --name data1030-nlrb --display-name "Python (data1030-nlrb)"

3. Run the scripts from a terminal with the venv activated. 


## How to run
Run these from the main repo folder, in order:
1. `python src/pdfs_to_csv.py` downloads the NLRB monthly reports and converts them to CSVs in `data/raw_csvs/`
2. `python src/docket_scraping.py` scrapes each case's docket and participants into `data/raw_csvs/scraper_csvs/docket_activity.csv` and `data/raw_csvs/scraper_csvs/case_participants_raw.csv`
3. `python src/preprocessmanual.py` cleans and merges everything into `data/elections_clean.csv`
4. `src/combined_eda.ipynb` explores the data and makes the EDA figures in `figures/` and `figures/exploratory/`
5. `src/ml_pipeline.ipynb` splits the data, tunes and compares the four models, evaluates the best one
   against the baseline, interprets it, and runs a sensitivity check on the lawyer features.
   Training all models (section 6) takes a while; the trained models are already saved in `results/`,
   so the later sections can be run after sections 0–5 without retraining.

Steps 1 and 2 take hours; their outputs are already in `data/`.

## Results
`results/` holds the outputs of `src/ml_pipeline.ipynb`:
- `logreg.joblib`, `knn.joblib`, `rf.joblib`, `xgb.joblib`: for each model and each of the 5 random states,
  the final model, best parameters, CV score, test score and baseline score
- `model_comparison.csv`: mean ± std CV and test log loss of every model
- `xgb_vs_baseline.csv`: XGBoost vs the baseline on log loss and accuracy, plus ROC AUC, per random state
- `xgb_confusion_matrix_scores.csv`: confusion matrix at the max-F2 cutoff (p_crit) with recall, precision and F2, per random state
- `xgb_feature_importance.csv`: permutation, gain and SHAP importances
- `xgb_lawyer_sensitivity.csv`: test log loss with and without the lawyer counts

## Repository structure
- `data/` raw and cleaned data
- `figures/` generated figures (main figures; `figures/exploratory/` has the other EDA figures)
- `results/` saved models and scores
- `report/` midterm report PDF and final presentation slides
- `src/` all code

## License
MIT, see `LICENSE`.
