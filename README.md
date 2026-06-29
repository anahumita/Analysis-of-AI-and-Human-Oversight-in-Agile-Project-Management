# AI-Augmented Agile Project Management

## Research Focus

This project investigates how AI can enhance decision-making, performance tracking, 
and governance in agile project management environments, with a focus on keeping 
human oversight central to the process. It forms part of a Master's dissertation in 
Business Analytics, examining where AI can reliably support agile teams and where 
human judgement remains essential.

## Methodology

The research combines quantitative analysis of two real-world datasets with a 
practitioner survey:

- **JIRA dataset**: issue-level data analyzed using classification models (KNN, 
  Random Forest, MLP) to predict delay risk, validated through cross-validation, 
  with TF-IDF text analysis and anomaly detection on issue descriptions.
- **User story dataset**: sprint and effort data analyzed through K-Means clustering, 
  workload distribution, and Z-score anomaly detection to identify unusual patterns 
  in team performance.
- **Survey**: structured questionnaire of agile practitioners, examining trust, 
  explainability, and governance attitudes toward AI-assisted project management.

**Tech stack:** Python · Jupyter Notebook · pandas · scikit-learn · Power BI
