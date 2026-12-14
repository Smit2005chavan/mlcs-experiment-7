# Malicious URL Detection Pipeline

**MLCS Experiment 07** · Machine Learning for Cyber Security

A defensive machine-learning lab project that builds a pipeline for collecting, preprocessing, featurising, and classifying URLs as **malicious** or **benign**.

**Course:** Machine Learning for Cyber Security  
**Program:** B.Tech AI & Data Science · Sem VI · Batch A2

## Objective

Implement an end-to-end academic workflow for malicious URL detection, from permitted data collection through feature extraction, model comparison, and example predictions.

## Pipeline

1. **Data collection:** gather URL indicators from public threat-intelligence and trusted-domain sources.
2. **Preprocessing:** remove duplicates and invalid records, normalise URL strings, and prepare a balanced dataset.
3. **Feature extraction:** calculate 23 structural, count-based, binary, and ratio-based URL features.
4. **Model training:** compare Random Forest, Gradient Boosting, Decision Tree, Logistic Regression, and SVM.
5. **Evaluation:** use a stratified train/test split and stratified cross-validation; inspect accuracy, precision, recall, F1, and ROC-AUC.
6. **Prediction:** demonstrate classification on example URLs.

## Dataset figures documented by the experiment

| Dataset stage | Count |
|---|---:|
| Raw URLs | 17,887 |
| Balanced URLs | 602 |
| Malicious | 301 |
| Benign | 301 |
| Extracted features | 23 |

The README and output workbook describe the data sources, preprocessing, model comparison, and example predictions. Confirm the exact source snapshot and dataset files before reproducing the results.

## Models and reported results

The original experiment reports 100% accuracy, F1, and ROC-AUC for all five classifiers on its described evaluation. These results should be interpreted cautiously: the balanced dataset contains 602 URLs, and perfect scores can indicate a particularly separable sample or possible leakage/overlap. They do not establish production-grade or real-world generalisation.

For a stronger assessment, evaluate against a temporally later or independently sourced dataset, deduplicate across splits, inspect feature leakage, and report per-class confusion matrices and confidence intervals.

## Run

Install the dependencies:

```bash
pip install requests pandas openpyxl scikit-learn
```

Run the actual files in the repository:

```bash
python "URL scrape code.py"
python "URL techniques pipelines.py"
```

The second script expects the balanced workbook `urls_balanced.xlsx` in its working directory.

## Outputs

The experiment describes an Excel workbook with dataset summary, preprocessed data, feature descriptions, feature matrix, model comparison, classification reports, confusion matrices, sample predictions, and feature importance.

## Technology

**Python** · **Requests** · **Pandas** · **OpenPyXL** · **Scikit-learn** · **Excel**

## Responsible use

This is a defensive research exercise. Handle threat feeds in accordance with their terms, avoid opening malicious links, and do not rely on a single model prediction as proof of safety or maliciousness.


## Related phishing-detection work

These repositories document related parts of the phishing and malicious-URL research work. They are separate academic experiments, not a claim of one shared production pipeline or identical datasets.

- [Phishing Dataset Preparation & Validation — Experiment 02](https://github.com/Smit2005chavan/mlcs-experiment-2)
- [Phishing URL Feature Engineering & Analysis — Experiment 04](https://github.com/Smit2005chavan/mlcs-experiment-4)
- [Phishing Detection Model Benchmark — Experiment 05](https://github.com/Smit2005chavan/mlcs-experiment-5)
- [Malicious URL Detection Pipeline — Experiment 07](https://github.com/Smit2005chavan/mlcs-experiment-7)
- [Phishing Website Detection — ML System Design](https://github.com/Smit2005chavan/phishing-detection-ml)

---

MLCS academic experiment by [Smit Chavan](https://github.com/Smit2005chavan).
