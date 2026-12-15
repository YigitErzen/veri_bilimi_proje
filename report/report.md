# Student performance in two Portuguese schools

Yiğit Erzen · Data Science final project

## What does a passing grade tell us?

A school looking for students who might need support could use a model to predict who will score below 10 out of 20. The cost of missing a struggling student makes failure recall particularly useful. It measures the share of actual failures the model identifies.

The [UCI Student Performance dataset](https://doi.org/10.24432/C5TG7T) includes 649 students taking Portuguese at two secondary schools. Each record contains 33 fields covering background, habits, attendance and three grades. We use the final grade (G3) to define the outcome.

![Final grades and the pass threshold](figures/01_g3_histogram.png)

### Preparing the records

The source file has no missing values. For a course exercise, we masked 32 entries each in absences and higher education plans using seed 42. We filled them with the median and mode respectively. We kept high absence counts and zero grades because neither alone establishes a recording error.

## How do grades vary across groups?

Students reporting more weekly study time generally earned higher grades (r = 0.250). Past failures had a stronger negative correlation with final grades (r = −0.393). The chart shows separate group averages. It cannot tell us how the same student would perform after changing study habits.

![Mean grades by study time and past failures](figures/06_rq1_studytime_failures.png)

### Attendance and alcohol use

Absence counts had a weak association with grades (r = −0.090). Self-reported weekday and weekend alcohol use showed somewhat larger negative correlations (−0.205 and −0.177). The drinking scales run from 1 to 5, so a one-point difference does not correspond to a fixed number of drinks.

### Family and educational plans

Students planning to pursue higher education averaged 12.27 points, compared with 8.78 among their peers. Students with home internet averaged 12.17 versus 11.03 without it. These groups may differ in resources, prior achievement and other ways that the comparisons do not account for.

## How many failures did the model catch?

We reserved 163 students for testing and trained on 486. The stratified split preserved the class proportions. We one-hot encoded nominal fields and trained a 300-tree random forest with balanced class weights, excluding both earlier grades.

![Confusion matrix for the random forest](figures/09_confusion_matrix.png)

### Reading the errors

The forest flagged 11 students. Four failed and seven passed. It missed 21 of the 25 failures, giving 16% recall and 36.4% precision for failure. Its accuracy was 82.8%. Always predicting a pass achieved 84.7% accuracy and missed every failure. Including the first two grades raised accuracy to 90.2%, a useful comparison only after those grades are known.

The original submission reported 90.8% with earlier grades. This rerun got one fewer test case right. The two main scores were unchanged.

### Limits and next steps

The sample covers two schools and one test split. Imputation used the full sample, and total absences may be unavailable early in the term. A follow-up should define a prediction date, use the complete source records and evaluate precision and recall across repeated splits before considering any use in student support.
