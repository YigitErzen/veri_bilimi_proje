# AI-assisted development

I used an AI coding assistant to plan the analysis, draft Python code, debug the notebook and prepare the report. I reviewed the outputs and corrected the interpretation against the actual model scores.

The following English summaries follow the [original Turkish prompt log](https://github.com/YigitErzen/veri_bilimi_proje/blob/61cc69a3b5bd2baeba83ea0de425b318e50ad197/prompt_gunlugu.md) in chronological order.

## Planning and data preparation

1. **Scope.** Find an open education dataset suitable for a two-day project with three research questions and a simple model.
2. **Acquisition.** Download the UCI Portuguese course file and check its shape and completeness.
3. **Definitions.** Explain the fields, the grading periods and the pass threshold.
4. **Structure.** Draft a single notebook with Turkish explanations, commented code and a fixed seed.
5. **Imputation.** Simulate missing entries for the course requirement. Clearly distinguish them from the complete source data.
6. **Encoding.** Map binary categories to integers, preserve ordinal scales and mark nominal categories.
7. **Outliers.** Use the interquartile range to inspect absences and consider whether zero grades warrant exclusion.

## Analysis and review

8. **Visualization.** Save a histogram, heatmap, box plot, bar chart and scatter plot for the report.
9. **Research questions.** Compare study habits, alcohol use, attendance and family circumstances using correlations and group means.
10. **Classification.** Exclude earlier grades from the main random forest. Stratify the split and balance class weights.
11. **Evaluation.** Compare against a majority classifier, inspect errors and feature importance, then rerun with earlier grades.
12. **Correction.** An early draft claimed the forest beat the baseline. The scores showed the reverse. I revised the conclusion to report accuracy and failure recall separately and checked the feature ranking against the output.
13. **Execution.** Run every cell with nbconvert and embed the results.
14. **Reporting.** Write a short Turkish report with figures, methods, limitations and lessons learned.
15. **Submission.** Document authorship, dependencies, setup, dataset attribution and the GitHub workflow.

The English portfolio edition retains the original modeling choices and explains when earlier grades would be available for prediction.
