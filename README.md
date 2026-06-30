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


  ## How to Run This Project

Run the notebooks in this order, each one top to bottom:

1. `jira_data_preparation.ipynb` — start here, cleans the data
2. `jira_modeling.ipynb` — trains and compares models
3. `jira_cross_validation.ipynb` — validates the results
4. `user_story_data_preparation.ipynb` — cleans the second dataset
5. `user_story_analysis_part2.ipynb` — clustering and analysis
6. `user_story_anomaly_detection.ipynb` — flags unusual sprints

**Setup:**
```bash
pip install pandas numpy matplotlib scikit-learn jupyter
```

Later notebooks depend on files saved by earlier ones, so don't skip steps.book · pandas · scikit-learn · Power BI
