[README (1).md](https://github.com/user-attachments/files/36747071/README.1.md)
# AI Student Performance Analyzer

Predicts student performance, groups similar students and gives each one a recommendation.

**Author:** Amirtha, B.E. CSE, Agni College of Technology

**Task:** AI-SS-010 (Data Alcott Systems)

## Links

- GitHub repository: *to be added*
- Demo video: *to be added*

## Dataset

250 synthetic student records, generated in Python with random seed 42. The inputs include attendance, study hours, previous exam score, assignments completed, extracurricular hours and parental support. The target is `final_score` (0–100).

## Pipeline

1. **Data generation:** creates `student_scores.csv`.
2. **Cleaning:** produces `clean_student_scores.csv`.
3. **Exploratory analysis:** summary statistics and correlations.
4. **Modelling:** Random Forest classification, tuning, feature importance and score regression.
5. **Clustering:** K-Means groups students into three clusters.
6. **Export:** recommendations and predictions are saved to `student_performance_report.csv`.

## Requirements

Python 3 with NumPy, Pandas, Matplotlib, Seaborn and Scikit-learn.

## How to run

### Kaggle Notebook

1. Open the project notebook on Kaggle.
2. Click **Run All**. The cells must be in pipeline order.

### Local machine

```bash
pip install numpy pandas matplotlib seaborn scikit-learn notebook
jupyter notebook
```

Open the project notebook and run all cells.

## Output files

| File | What it shows |
|---|---|
| `clean_student_scores.csv` | Cleaned dataset |
| `day3_eda_overview.png` | Score distribution and correlation heatmap |
| `day4_confusion_matrix.png` | Predicted and actual performance tiers |
| `day4_feature_importance.png` | Factors the classifier relies on most |
| `day5_student_clusters.png` | K-Means student groups |
| `student_performance_report.csv` | Predicted score and tier, cluster and recommendation for each student |

## Results (test set of 50 students)

| Model | Result |
|---|---|
| Random Forest classifier | 76% accuracy |
| Random Forest regressor | MAE 4.06, RMSE 5.13, R² 0.650 |
| Linear Regression (comparison) | MAE 3.60, RMSE 4.56, R² 0.750 |

## Limitations

The data is synthetic, so the results may not apply to real students. Only a few students fall in the High tier.
