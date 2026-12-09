# PREDICTING-STUDENT-COURSE-COMPLETION-USING-EARLY-E-LEARNING-BEHAVIOUR-DATA
A machine learning-based framework for predicting student course completion using early e-learning data from OULAD. Compares Logistic Regression, Random Forest, Histogram Gradient Boosting and MLP across Week 2 and Week 4, incorporating feature importance, demographic fairness analysis and an early-warning system for targeted student support.

# Predicting Student Course Completion Using Early E-Learning Behaviour Data

## Project Overview

This project develops a machine learning-based predictive framework to identify students at risk of course non-completion using early-stage e-learning data. The research addresses the challenge of delayed identification of academically vulnerable students within Virtual Learning Environments (VLEs), supporting timely and targeted institutional interventions.

The project was undertaken as part of the 7005SCN Individual Research Project at Coventry University.

## Research Aim and Objectives

The primary aim is to develop and evaluate machine learning models capable of predicting student course completion using information available within the first four weeks of learning.

The key objectives include:

- Identifying early indicators of student course completion.
- Performing data preprocessing and temporal feature engineering.
- Comparing predictive performance across Week 2 and Week 4.
- Evaluating feature importance and demographic performance disparities.
- Developing an early-warning framework for student support.

## Dataset

The project uses the Open University Learning Analytics Dataset (OULAD), containing 32,593 student-course enrolment records.

**Dataset source:** https://zenodo.org/records/21373090

The available dataset includes student demographics, registration records, assessment information, course details and VLE resource metadata.

The target variable is classified into two categories:

- **Completers:** Pass and Distinction.
- **Non-completers:** Fail and Withdrawn.

## Methodology

The project follows a quantitative experimental research approach involving:

1. Data collection, cleaning and integration.
2. Exploratory data analysis.
3. Week 2 and Week 4 feature engineering.
4. Data leakage prevention.
5. Student-level training, validation and testing partitions.
6. Model development and comparative evaluation.
7. Feature ablation and permutation importance analysis.
8. Demographic subgroup and early-warning threshold analysis.

## Machine Learning Models and Results

| Model | Week 2 ROC-AUC | Week 4 ROC-AUC |
|---|---:|---:|
| Logistic Regression | 0.681 | 0.769 |
| Random Forest | 0.675 | 0.771 |
| Histogram Gradient Boosting | 0.681 | 0.772 |
| Multilayer Perceptron | 0.675 | 0.769 |

Histogram Gradient Boosting achieved the highest Week 4 ROC-AUC of 0.772, while Multilayer Perceptron achieved the highest accuracy of 71.4%.

The early-warning framework achieved 80.1% precision and 43.8% recall at a non-completion risk threshold of 0.60 in Week 4.

## Technologies and Dependencies

- Python 3
- Google Colab
- Jupyter Notebook
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn

## Repository Structure

```text
Student-Course-Completion-Prediction/
├── README.md
├── data.zip
└── vinay_OULAD_software.ipynb
```

## Installation and Execution

1. Clone or download this repository.
2. Open `vinay_OULAD_software.ipynb` using Google Colab.
3. Install any missing dependencies:

   ```bash
   pip install pandas numpy scikit-learn matplotlib seaborn
   ```

4. Execute the notebook and upload `data.zip` when prompted.
5. Run the remaining cells sequentially.
6. Review the generated performance metrics, visualisations, leakage checks and subgroup analysis.

## Limitations and Future Development

Individual VLE clickstream records were unavailable, restricting detailed behavioural sequence analysis. Future development should incorporate complete clickstream data, sequential deep learning models, SHAP explainability and external validation across educational institutions.

## Ethical Considerations

The framework is intended for supportive educational interventions rather than automated academic decisions. Fairness, privacy, responsible data handling and human oversight remain essential. Dataset redistribution must comply with applicable licensing and ethical requirements.

## Conclusion

The findings demonstrate that early academic information provides meaningful predictive capability, particularly by Week 4. The developed framework offers a reproducible foundation for evidence-based student risk identification and targeted institutional support.
