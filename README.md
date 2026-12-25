# Collaborative Learning and GPA

A beginner data science case study on how collaborative learning (study circles, group projects) relates to students' GPA. The analysis is written in R in a Jupyter notebook.

The project has two parts:

1. Study: describes students' experience of collaborative learning and tests whether their GPA changed.
2. Prediction: predicts GPA after group study and compares several simple models.

## Data

The data comes from an online questionnaire with 108 responses, covering:

- Age group, semester and degree program
- GPA before and after participating in group study
- How often and how long students have studied in groups
- Ratings of benefits and challenges
- Average GPA of the study group

All values are self reported.

## Method

- Cleaning of free text answers for semester, GPA and program
- Encoding of ordered categories in their natural order
- Group summaries and plots
- Wilcoxon signed rank test for the change in GPA
- Spearman correlation between ratings and the change in GPA
- Comparison of a baseline, linear regression, decision tree and random forest using 5-fold cross validation repeated 10 times

## Results

| Model | RMSE |
| --- | --- |
| Previous GPA only | 0.165 |
| Linear regression | 0.183 |
| Random forest | 0.189 |
| Decision tree | 0.212 |
| Baseline (average) | 0.399 |

Findings on collaborative learning:

- About eight in ten students rated it 3 or higher for understanding difficult subjects, academic performance and motivation.
- 16 students reported a higher GPA afterwards, 6 a lower one and 75 no change.
- Higher study motivation was weakly linked with a larger change in GPA (Spearman 0.25).

The overall change in GPA was not statistically significant (p = 0.085). For prediction, previous GPA was the best predictor, and the additional features did not improve accuracy.

## Project files

| File | Description |
| --- | --- |
| `GPA_prediction_final.ipynb` | Full analysis |
| `gpa_collected_data.xlsx` | Survey responses |
| `README.md` | Project overview |

## How to run

1. Install [R](https://cran.r-project.org/) and [Jupyter](https://jupyter.org/install).
2. In an R console, install the packages and register the R kernel:

```r
install.packages(c("readxl", "ggplot2", "caret", "dplyr", "rpart", "randomForest", "IRkernel"))
IRkernel::installspec()
```

3. Place `gpa_collected_data.xlsx` in the same folder as the notebook.
4. Open the notebook with `jupyter notebook GPA_prediction_final.ipynb`.
5. Run all cells. The last code cell asks you to type the details of a new student and prints the predicted GPA.

The model selected in this analysis uses only previous GPA, so the other inputs do not change the prediction.

## Limitations

The sample is small, mostly Computer Science students, and has no comparison group. The results show associations only and should not be read as cause and effect. Percentage grades were converted to GPA by dividing by 25, which is an approximation.

## Data privacy

Before publishing this repository, remove timestamps and free text comments from the data file, and check that respondents agreed to their answers being shared.

## Author

Muhammad Saif ur Rehman
