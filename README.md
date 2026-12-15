# Student Performance Analysis

**Can a model spot students who will fail when most students pass?**

A rule that predicted a pass for everyone scored **84.7% accuracy** on the test set. It missed all 25 students who failed. I used a random forest to see whether study habits, attendance and background could help identify those students without using their earlier grades.

[Explore the notebook](student_performance.ipynb) · [Read the report](report/report.md) · [Download the PDF](report/student-performance.pdf) · [AI-assisted development](DEVELOPMENT.md)

## What the accuracy score hides

| Method | Test accuracy | Failures identified | Students incorrectly flagged |
| --- | ---: | ---: | ---: |
| Always predict a pass | 84.7% | 0 of 25 | 0 |
| Random forest without earlier grades | 82.8% | 4 of 25 | 7 |

The forest caught four failures at the cost of seven false alarms. With **16% recall** for failures, it still missed most students who might need help. Adding first and second period grades raised accuracy to 90.2%, but those grades are only available later in the course.

The [original run](https://github.com/YigitErzen/veri_bilimi_proje/tree/61cc69a3b5bd2baeba83ea0de425b318e50ad197) reported 90.8% with earlier grades. The Python 3.12 rerun got one fewer test case right (147 of 163). Both scores in the table were unchanged.

## Study habits and prior performance

![Mean final grades by weekly study time and number of past failures](report/figures/06_rq1_studytime_failures.png)

Past failures had a stronger association with final grades (r = −0.393) than weekly study time (r = 0.250). The [full analysis](report/report.md) also examines attendance, alcohol use, family resources and educational plans. These comparisons describe associations and cannot establish cause and effect.

## Experiment design

- **Data** · 649 students, 33 fields, two Portuguese secondary schools and one Portuguese language course. A final grade of 10/20 or higher counts as a pass.
- **Preparation** · The original file is complete. As a classroom exercise, I simulated missing values in two fields and filled them with the median or mode. The reported results use that modified copy.
- **Evaluation** · A stratified split assigned 486 students to training and 163 to testing. The random forest used 300 trees, balanced class weights and seed 42.
- **Limits** · Imputation preceded the split, and total absences may include later information. A follow-up should use the complete data, specify a prediction date and repeat the evaluation across splits.

## Run locally

The notebook includes saved outputs. To regenerate all 11 figures, use Python 3.12 and run all cells from the repository root.

```bash
git clone https://github.com/YigitErzen/veri_bilimi_proje.git
cd veri_bilimi_proje
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
jupyter notebook student_performance.ipynb
```

On Windows, activate the environment with `.venv\Scripts\activate`. The [requirements file](requirements.txt) pins pandas, NumPy, Matplotlib, seaborn, scikit-learn and Jupyter.

## Credits

**Yiğit Erzen** · Individual Data Science final project, completed in place of a final exam. [Original Turkish submission](https://github.com/YigitErzen/veri_bilimi_proje/tree/61cc69a3b5bd2baeba83ea0de425b318e50ad197)

**AI-assisted development** · I used an AI coding assistant for planning, implementation and debugging. The [development log](DEVELOPMENT.md) documents the review process, including a correction to the baseline comparison.

**Dataset** · [UCI Student Performance](https://doi.org/10.24432/C5TG7T), licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Source CSV](data/student-por.csv) · [Data dictionary](data/student.txt)

P. Cortez and A. Silva (2008). *Using Data Mining to Predict Secondary School Student Performance.* FUBUTEC, pp. 5–12.
