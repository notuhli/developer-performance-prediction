# The impact of coding hours, sleep, caffeine, and AI usage on developer performance

A data mining project examining how daily work habits and behavioral factors influence developer task success, using classification models to predict outcomes from coding hours, sleep duration, caffeine intake, and AI tool usage.

![Project summary infographic](images/project_summary_infographic.jpg)

**[View the full analysis notebook →](developer_performance_analysis.ipynb)**

## Team

| Name | Role |
|---|---|
| Crystal Jhoy Lamboson | Team leader |
| Fritz Anthony Teoxon | Data analyst |
| Michaela Jane Benaro | Layout artist |

## Objective

To examine how coding hours, sleep duration, caffeine intake, and AI usage collectively influence developer performance and task success.

**Research question:** How do coding hours, sleep duration, caffeine intake, and AI usage affect developer performance and task success?

## Dataset

Each record represents a developer's daily activity, with 500 total records:

| Feature | Description |
|---|---|
| `hours_coding` | Total focused hours spent on software development work (0-12 hours) |
| `sleep_hours` | Number of hours of sleep the previous night (3-10 hours) |
| `coffee_intake_mg` | Daily caffeine intake in milligrams (0-600 mg) |
| `ai_usage_hours` | Hours spent using AI tools, e.g. ChatGPT, Copilot (0-12) |
| `task_success` | Target variable: whether the developer achieved their productivity goal (0 = No, 1 = Yes) |

## Exploratory data analysis

![EDA summary report](images/eda_summary_report.png)

**Sleep hours vs. task success**

![Sleep hours vs task success](images/sleep_hours_vs_task_success.png)

Developers who achieve task success generally obtain adequate sleep, commonly between 6 to 8 hours. Lower sleep durations are more frequently associated with unsuccessful task outcomes, indicating reduced focus and higher cognitive strain.

**Coding hours vs. task success**

![Hours coding vs task success](images/hours_coding_vs_task_success.png)

Developers who achieved task success tend to spend moderate to higher hours coding. Unsuccessful tasks are more concentrated at lower coding hours, though both outcomes appear across all ranges, suggesting coding time alone doesn't fully determine success.

**Task success distribution**

![Task success distribution](images/task_success_distribution.png)

The dataset shows more successful tasks (303) than failures (197), indicating a slight class imbalance.

**Correlation matrix**

![Correlation matrix of features](images/correlation_matrix.png)

Coding hours and coffee intake show a very strong positive correlation (r = 0.89). AI usage has a moderate positive relationship with coding hours (r = 0.57) and coffee intake (r = 0.47). Sleep hours are largely independent of the other work-related behaviors (r values close to 0), suggesting sleep is a relatively separate factor from the productivity-related cluster of behaviors.

## Machine learning models

Four classification models were trained and compared to predict `task_success`:

| Model | Accuracy |
|---|---|
| Logistic Regression | 86.67% |
| K-Nearest Neighbors (KNN) | 90% |
| Random Forest | 94% |
| Support Vector Machine (SVM) | 94% |

**K-Nearest Neighbors**

![KNN classification report](images/knn_classification_report.png)

Predicts task success by comparing each developer's work pattern with the most similar developers in the dataset. Performs well when developers have similar coding hours, caffeine intake, sleep duration, and AI usage.

**Logistic Regression**

![Logistic Regression classification report](images/logistic_regression_classification_report.png)

Estimates the probability of task success from a weighted combination of the four features. Provides clear, interpretable results, useful for understanding how each factor contributes to performance.

**Random Forest**

![Random Forest classification report](images/random_forest_classification_report.png)

Uses multiple decision trees to capture complex relationships between developer behaviors and task success, including interactions like long coding hours combined with high caffeine intake.

**Support Vector Machine**

Classifies task success by finding the optimal boundary that separates successful and unsuccessful developer behaviors. Performs well in high-dimensional feature spaces and handles overlapping patterns effectively. (Confusion matrix shown in the summary infographic above.)

## Key insights

- Random Forest and SVM achieved the highest accuracy (94%), making them the most effective models for predicting task success in this study.
- Coding hours and caffeine intake are closely linked and are the strongest behavioral predictors of task success.
- Sleep duration plays a supportive but more independent role — it doesn't correlate strongly with the other features, but adequate sleep (6-8 hours) is still associated with higher success rates.
- Moderate AI tool usage (~1.5 hours/day on average) is associated with better task outcomes, though the relationship is weaker than coding hours or caffeine.

## Conclusion

Developer task success is influenced by a combination of coding hours, sleep duration, caffeine intake, and AI usage rather than any single factor. Developers with balanced work habits and effective use of AI tools showed higher task success rates. Random Forest and SVM demonstrated the strongest predictive accuracy, confirming their effectiveness for modeling productivity patterns from daily behavioral data.

## Tools used

Python, pandas, scikit-learn, matplotlib, seaborn

## Project structure

```
.
├── README.md
├── requirements.txt
├── developer_performance_analysis.ipynb   # full analysis: EDA + model training
├── data/
│   └── ai_dev_productivity.csv            # add the dataset here to run the notebook
└── images/                                # exported charts used in this README
```

## How to run

```bash
pip install -r requirements.txt
jupyter notebook developer_performance_analysis.ipynb
```

The notebook expects the dataset at `data/ai_dev_productivity.csv`. All outputs (charts, accuracy scores, classification reports) are already saved in the notebook, so you can view the full results on GitHub without running it locally.

---

*This was a final-term Major Course Output (MCO) for a Data Mining course.*
