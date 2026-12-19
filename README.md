# USPS handwritten digits · 3 vs 8

**AdaBoost missed 7 of 332 test images. KNN missed 10.** The difference was 0.90 percentage points. When we deliberately flipped 30% of training labels, bagging retained 81.33% accuracy compared with 77.21% for AdaBoost.

[Executed notebook](notebooks/digit_classification.ipynb) · [Five-page report in French](reports/report.pdf) · [Data instructions](data/README.md)

## Project overview

We compared nine classifiers on a binary recognition task at ensIIE. We measured how often each model confused the two digits, how quickly it classified a batch, and how two tree ensembles responded to incorrect labels.

![Five examples of each digit from the training set](assets/figures/digits.png)

## Dataset and methodology

Each USPS image has 16 × 16 grayscale pixels in [−1, 1]. We kept the original train and test files separate. The training set contains 658 threes and 542 eights. The test set contains 166 of each. **8 is the positive class** throughout.

### Hyperparameter optimization

We selected settings by mean accuracy with `GridSearchCV` on the same five shuffled, stratified training folds (seed 42). Each fit used 960 images and each validation fold held 240. The logistic regression pipeline fitted its scaler inside each fold. We refitted the selected configurations on all 1,200 training images.

The searches covered variance smoothing, tree complexity, sampling and ensemble size, boosting depth and learning rate, logistic penalties, neighbor voting and covariance regularization. The notebook records each grid and its selected values.

## Models and results

CV is the best mean validation accuracy in each search. All other columns describe the official test split. Percentages apply to accuracy, precision, recall and F1.

| Classifier | CV % | Accuracy % | Precision % | Recall % | F1 % | ROC AUC | Errors |
|:--|--:|--:|--:|--:|--:|--:|--:|
| AdaBoost | 98.67 | 97.89 | 97.04 | 98.80 | 97.91 | 0.9965 | 7 |
| K-nearest neighbors | 98.17 | 96.99 | 98.15 | 95.78 | 96.95 | 0.9862 | 10 |
| Random forest | 98.08 | 96.69 | 96.97 | 96.39 | 96.68 | 0.9941 | 11 |
| Quadratic discriminant analysis | 98.50 | 96.39 | 96.39 | 96.39 | 96.39 | 0.9924 | 12 |
| Logistic regression | 98.08 | 96.08 | 95.81 | 96.39 | 96.10 | 0.9913 | 13 |
| Bagging | 96.92 | 96.08 | 95.27 | 96.99 | 96.12 | 0.9931 | 13 |
| Linear discriminant analysis | 98.17 | 95.18 | 93.60 | 96.99 | 95.27 | 0.9889 | 16 |
| Decision tree | 95.42 | 92.17 | 93.21 | 90.96 | 92.07 | 0.9322 | 26 |
| Gaussian naive Bayes | 94.08 | 91.27 | 90.06 | 92.77 | 91.39 | 0.9684 | 29 |

![Accuracy, precision, recall and F1 for the nine classifiers. The vertical scale starts at 0.85.](assets/figures/metrics.png)

### Key findings

- AdaBoost recognized 164 of the 166 eights. KNN had the highest precision, labeling only three threes as eights.
- KNN ranked second by accuracy and seventh by ROC AUC. Three equally weighted votes yield just four possible scores, creating ties.
- Aggregating 20 bootstrap trees halved the single tree's error count from 26 to 13. The 50-tree random forest made 11 errors.

<details>
<summary>Compare ROC curves across decision thresholds</summary>

![ROC curves for the nine models, led by AdaBoost at 0.9965](assets/figures/roc.png)

</details>

## Computational efficiency

We timed five fresh fits per selected model and predictions on the full batch of 332 images. Grid search time is excluded. On the reference machine, LDA predicted fastest (1.59 ms). Logistic regression took 4.77 ms and made three fewer errors. AdaBoost took 141.89 ms and avoided another six errors.

![Test accuracy against batch prediction time in milliseconds on a logarithmic scale](assets/figures/prediction.png)

## Robustness to label noise

We flipped a random subset of training labels at 0%, 5%, 10%, 15%, 20% and 30%. Both ensembles used identical corrupted labels in each of three repetitions per level. Hyperparameters stayed fixed and the test labels stayed clean.

![Mean test accuracy and one standard deviation as training labels are flipped](assets/figures/noise.png)

At 20% noise, bagging led by 5.22 percentage points. AdaBoost increases the weight of misclassified examples, which can make mislabeled images disproportionately influential. This additional experiment appears in the notebook only.

## Limitations

The same folds were used for selection and validation, so CV scores may be optimistic. Comparisons reuse one test split for one digit pair. The three-image lead over KNN is descriptive. We did not test statistical significance. Three noise repetitions give limited evidence about variability. Timings depend on hardware and system load.

## Repository structure

- `notebooks/digit_classification.ipynb` — code, analysis and saved outputs.
- `reports/report.pdf` — academic report.
- `assets/figures/` — five plots extracted from the original run.
- `data/README.md` — source and download steps for the excluded raw files.
- `requirements.txt` — Python dependencies.

## Installation and reproducibility

Use Python 3.11 from the repository root. The reference run used Python 3.11.13 and scikit-learn 1.9.1. Other dependencies use version ranges.

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

Follow the [data instructions](data/README.md), then start JupyterLab.

```bash
python -m jupyterlab notebooks/digit_classification.ipynb
```

Restart the kernel and run all cells in order. The notebook resolves data paths from either the root or the notebooks directory. Saved figures and console output retain the original French labels. New runs use English plot titles. Timings in the text describe the reference run.

## Authors

Theodore Dyrlund and Jean Attie · MERR, ensIIE
