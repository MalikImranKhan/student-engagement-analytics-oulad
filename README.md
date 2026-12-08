# Student Engagement Analytics: Early Identification of Academic Disengagement Risk Using OULAD

## Project Overview

This project investigates how early Virtual Learning Environment (VLE) engagement patterns can help identify students who may be at risk of academic disengagement.

Using the Open University Learning Analytics Dataset (OULAD), the project explores student interaction patterns, examines relationships between early engagement and academic outcomes, and develops baseline machine learning models to identify potential withdrawal and failure risks.

The aim is to demonstrate how learning analytics can support earlier identification of students who may benefit from additional academic support.

## Business Problem

Universities need ways to identify students who may be disengaging from their studies before their academic difficulties become more serious.

This project explores whether early learning-platform activity, particularly during the first 30 days, can provide useful signals for identifying potential academic risks.

## Dataset

The project uses the **Open University Learning Analytics Dataset (OULAD)**.

The dataset contains information about:
- Students and their demographic characteristics.
- Courses and presentations.
- Student registration records.
- Assessments and assessment results.
- Virtual Learning Environment (VLE) activities.
- Student academic outcomes.

The analysis uses student engagement activity and academic outcome information to investigate early engagement patterns.

**Note:** The original OULAD dataset is not included in this repository. Users must obtain it separately.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab
- Jupyter Notebook

## Project Workflow

1. Dataset loading and initial inspection.
2. Data quality checks and preparation.
3. Integration of relevant OULAD tables.
4. Exploratory data analysis.
5. Early student engagement analysis.
6. Development of a withdrawal-risk classification model.
7. Development of an academic-failure classification model.
8. Model evaluation and interpretation.
9. Business recommendations and limitations.

## Early Engagement Analysis

The project examines student engagement during the first 30 days of a course presentation.

Key engagement measures include:
- Total VLE clicks.
- Number of active days.
- Early engagement patterns across academic outcome groups.

The analysis explores how engagement patterns differ between students who pass, achieve distinction, fail, or withdraw.

### Early engagement by academic outcome

![Average early VLE clicks by outcome](images/early_clicks_by_outcome.png)

[View average active days by outcome](images/early_active_days_by_outcome.png) · [View VLE clicks over time](images/vle_clicks_over_time.png)

## Predictive Modelling

Two separate classification tasks were developed.

### 1. Withdrawal-Risk Model

Identifies students who eventually withdrew compared with students who achieved another final outcome.

The model uses early engagement features:
- Early VLE clicks.
- Early active days.

A Logistic Regression model with class weighting was developed as a baseline.

### 2. Academic-Failure Model

Examines the identification of students who eventually failed, compared with students who passed or achieved distinction.

This task excludes students who withdrew and uses the same two early engagement features.

A class-weighted Logistic Regression model was developed as a baseline.

A Random Forest classifier was explored during withdrawal-model development; the final reported test results for both tasks are from class-weighted Logistic Regression.

## Key Findings

- Students achieving distinction generally demonstrated higher early VLE engagement than students who failed or withdrew.
- Students with low early engagement were more likely to withdraw or fail, although low engagement did not guarantee an unsuccessful outcome.
- Some students with low early engagement later demonstrated stronger engagement.
- High early engagement did not guarantee academic success.
- Early engagement indicators may provide useful signals for identifying students who could benefit from additional support.

### Engagement groups and changing behaviour

![Academic outcomes by engagement group](images/outcomes_by_engagement_group.png)

![Engagement changes across selected outcome groups](images/engagement_behaviour_changes.png)

The latter groups are defined using eventual outcomes, so this is retrospective descriptive analysis rather than a prospective prediction feature.

## Model Evaluation

The models were evaluated using precision, recall, F1-score, accuracy, and confusion matrices.

The withdrawal-risk model achieved a test recall of 0.68 at a 0.50 classification threshold.

The academic-failure model achieved a test recall of 0.83 at a 0.40 classification threshold.

| Final test task | Threshold | Precision | Recall | F1-score | Accuracy |
|---|---:|---:|---:|---:|---:|
| Withdrawal | 0.50 | 0.32 | 0.68 | 0.44 | 0.57 |
| Academic failure | 0.40 | 0.39 | 0.83 | 0.53 | 0.54 |

![Positive-class test metrics for the two distinct tasks](images/model_performance_comparison.png)

The chart summarises two different test populations; it is not a head-to-head model benchmark. Low precision means many flagged students were false positives.

[Withdrawal confusion matrix](images/withdrawal_confusion_matrix.png) · [Academic failure confusion matrix](images/failure_confusion_matrix.png)

**Reproducibility:** Each selected figure is calculated from the notebook's analytical tables or final test predictions, exported to `images/`, and displayed inline from the same PNG file. The core engagement analysis and final test metrics were independently reproduced from the original OULAD dataset and matched the reported results. The complete original notebook was not rerun end-to-end in that verification.

These results illustrate the potential of early engagement indicators for risk identification. However, the models are exploratory baselines and should not be treated as definitive predictors of individual student outcomes.

## Business Recommendations

- Monitor early student engagement patterns during the first 30 days.
- Consider additional support for students showing persistently low engagement.
- Use predictive indicators to prioritise human review rather than make automated decisions.
- Investigate changes in engagement over time, rather than relying on a single measurement.
- Evaluate models across different student groups and course presentations before practical implementation.

## Limitations

- The analysis uses historical data from OULAD.
- Only two early engagement features were used in the baseline Logistic Regression models.
- The analysis focuses on VLE activity and does not capture every factor influencing student success.
- Model performance requires further validation.
- The withdrawal and failure models use different student populations and should not be compared directly.
- VLE activity should not be interpreted as a complete measure of student motivation or academic ability.

## Repository Structure

```text
student-engagement-analytics-oulad/
│
├── README.md
├── student_engagement_analytics.ipynb
│
├── images/
│   └── Eight PNG figures exported by the notebook
│
└── requirements.txt
```

## How to Run the Project

1. Obtain the OULAD dataset separately.
2. Download or clone this repository and open it from the repository root.
3. Install the dependencies (`pip install -r requirements.txt`) if using a local environment.
4. Open `student_engagement_analytics.ipynb` in Google Colab or Jupyter Notebook.
5. Configure `DATA_DIR` and `ZIP_PATH` in the first code cell. The notebook reuses existing extracted files or extracts the archive if necessary.
6. Run the cells in order. The selected portfolio charts will be saved to `images/` and displayed from those files.

The original integration processes over 10 million VLE rows and may require a high-memory runtime.

## Dataset Source

The dataset used in this project is the **Open University Learning Analytics Dataset (OULAD)**, obtained from the UCI Machine Learning Repository.

- **Source:** UCI Machine Learning Repository
- **Dataset:** Open University Learning Analytics Dataset
- **Authors:** Jan Kuzilek, Martin Hlosta and Zdenek Zdrahal (2017)
- **Dataset link:** https://archive.ics.uci.edu/dataset/349/open+university+learning+analytics+dataset

The dataset is not included in this repository. Users should download it directly from the original source.

## Author

Imran Khan

Data Analytics | Python | SQL | Machine Learning | Learning Analytics
