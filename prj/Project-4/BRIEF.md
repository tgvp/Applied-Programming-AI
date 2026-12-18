# Mini-project 4 — Final Project

**Applied Programming for AI | Individual work | 7.5/20 (37.5%)**

**Release** 18 December 2026 · **Submission deadline** 8 January 2027

Submit one individually authored Jupyter notebook through **your own private GitHub repository**. Invite the lecturer, [@tgvp](https://github.com/tgvp), as a collaborator. See the [submission instructions](#submission) below.

## From a messy CSV to a prediction

Choose **one** supplied dataset. Start with a question about the observations, investigate it with plots and then answer a prediction question.

> How does your chosen model compare with a simple baseline on unseen observations? Where does it make mistakes, and how large or consequential are they?

Build on [Mini-project 3](../Project-3/BRIEF.md). Carry out the complete experiment on fresh data, from exploration and preparation to reproducible inference. Explain which decisions from the earlier project still make sense, what you changed and why. Choose your evaluation design and metrics to match the prediction question you define here.

## 1. Identify the prediction task

Choose one CSV from the [datasets and scientific papers](datasets/README.md). Read the associated study and consult the original dataset documentation. Use the supplied teaching CSV for the entire experiment.

In your own words, explain what the authors wanted to predict and how they framed the problem. Identify the corresponding target in your CSV and justify **the model type** using the meaning of the outcome and the study's objective. If more than one formulation is plausible, follow the formulation used in the paper or follow the formulation that best aligns with your interpretation.

Explain what one observation represents, when the prediction is made and which inputs are available then. Cite the evidence for your interpretation of the variables and units you use. Flag uncertainties introduced. You do not need to reproduce the paper's algorithm or published scores.

Justify exclusions. Keep IDs for tracing errors. Exclude identifiers, exported indices, the target and target-derived information from predictors.

## 2. Inspect, clean and explore

1. Load the unchanged CSV from a documented relative path. Inspect headers, types, missing markers, category counts, units, unusual ranges and repeated records. Show examples and counts before and after the relevant treatments.
2. Ignore the exported index when checking exact copies. Keep one copy of each identical record. Investigate remaining conflicting IDs and exclude all versions when the source gives no way to resolve them. Different IDs can have similar measurements. Count each removed row once and reconcile the initial and remaining totals.
3. Apply fixed rules for whitespace, known labels, units and invalid values. Mark unusable predictor values as missing for the pipeline. Exclude and count rows with missing or invalid targets. Never impute a target. Explain any further decisions.
4. Investigate inconsistent categorical labels. Show frequencies before and after normalization, justify any abbreviations you merge and explain how you treat missing or unrecognized values. Distinguish the categories used as predictors from the outcome.
5. Reserve the test set **before exploring relationships or choosing predictors**. Use training observations for the exploratory question. Show descriptive statistics and a labelled histogram, boxplot and scatter plot with units where available. Examine a distribution, compare groups and investigate a relationship. Interpret each figure, report relevant group sizes and explain what the evidence cannot establish.

### Optional but strongly recommended — data validation

Use the [Week 8 examples](../../Week-8/) to add a reusable check for input columns, types, missingness, allowed categories, ranges, duplicate IDs and a consistency rule appropriate to your data. Show what happens with one valid input and one deliberately faulty copy. Explain whether you correct, flag or reject the issue. Pandas, Pandera and Pydantic are all suitable.

**This additional validation layer is optional.** You can earn full marks without it. The cleaning evidence, split checks, model cross-validation and held-out evaluation remain required. Counts, tables and explanations suffice. No particular validation library or `assert` statements are required.

## 3. Design and document the experiment

What would an unseen observation look like in your application? Use that question to justify your test set and cross-validation design. Explain how you handle any dependence between observations, including repeated measurements, groups or time. Show evidence that the evaluation respects these constraints and that the test set played no role in fitting, tuning or selection.

Include **four informative tables in Markdown cells** alongside the relevant code. Each table should give the actual settings used in your experiment and a short justification for the choices that affect the results. A reader should be able to reconstruct the experiment from these tables and check them against the code.

| Required table | Information to document |
| --- | --- |
| Data split | What the test represents, split strategy, partition sizes and proportions, relevant grouping or ordering constraints, and randomness controls where applicable |
| Baseline and model | Baseline strategy, chosen estimator and rationale, inputs, preprocessing by feature type, order of pipeline steps and fixed model settings that affect predictions |
| Cross-validation | Splitting strategy, number of folds, training and validation sizes or ranges, relevant fold constraints, randomness controls and how you ensure a fair comparison |
| GridSearchCV | Hyperparameters, candidate values, number of configurations, scoring criterion, direction of improvement, selection and refitting rules, and the selected settings |

Explain why the search space is appropriate for the available data. Distinguish the settings you chose in advance from those selected by cross-validation. Code output can support the tables. Write the tables themselves in Markdown.

> **Oral defence** — On presentation day, you may be asked to justify any setting recorded in these tables. Be prepared to explain why it suits your data and prediction task, point to the relevant code or results in your notebook, and discuss how a different choice might affect the conclusions.

## 4. Compare the baseline and the model

Choose **one model from those studied in the course so far**. Justify your choice using the prediction task and the characteristics you observed in the training data.

Evaluate a simple baseline and a complete scikit-learn pipeline containing your chosen model under comparable conditions. Use cross-validation and GridSearchCV to select the configuration. Demonstrate how the pipeline prevents leakage from learned preprocessing.

Include a categorical predictor in your experiment and justify its encoding. Consider whether the categories have a meaningful order, how the estimator interprets numeric codes and how unseen labels will be handled. Explain any overlap with other predictors. A class label used as the outcome must stay out of the inputs, including any encoded copy.

Distinguish fixed formatting rules from decisions learned from observations. Fit all learned transformations, including imputation, scaling, category vocabularies and feature selection, within the training portion of each fold. Show how you checked for leakage across partitions and explain when each predictor would be available.

Present the validation results in a **Markdown comparison table** and a labelled plot. Include the baseline, the configurations evaluated, their mean scores and the variation across folds. Explain whether the differences are meaningful given that variation. Record your choice and its justification before examining the held-out results.

## 5. Interpret performance and errors

Explain what each metric measures, how it is calculated, which direction indicates improvement and why it suits your prediction question. State which metric guided selection. Discuss what that metric can hide.

Use a **Markdown results table** to compare the baseline and selected model on the reserved test set alongside their cross-validation results. Quantify the difference between the models and discuss any change from validation to test. Keep the experiment fixed after seeing the test results.

Support your interpretation with individual predictions and evidence of error patterns. Choose a suitable way to display the errors.

Possible questions for your analysis

- **Regression** — How large are the errors in the original units? Where does the model tend to overestimate or underestimate the outcome?
- **Classification** — Which classes are most often confused? How does class frequency affect your interpretation, and what are the consequences of different mistakes?

Discuss a plausible explanation for an observed error using the data. If no errors occur, examine how much evidence the test provides for that result. Identify at least two limitations and answer your original questions. A well-justified experiment can earn full credit even when the baseline wins.

## 6. Reproduce a prediction

Demonstrate that another person can save, reload and use your fitted pipeline on new inputs. Document the expected input format and show evidence that predictions remain consistent after reloading. The notebook should generate any files it needs.

## Submission

**Submit directly on GitHub by 8 January 2027.** No Moodle upload or separate submission of the repository link is required.

1. Create a **private repository** under your own GitHub account. If you already created a repository for this project, check that its visibility is set to **Private**.
2. Prepare **one completed notebook** named `project_4_<dataset>.ipynb`. Include your name and student number, the dataset filename, source and paper, run instructions, package versions, random seeds, code, figures, outputs and written interpretations. Link to the supplied teaching CSV and explain where to place it when running from a fresh clone.
3. Restart the kernel, run all cells in order and save the outputs. Commit and push the final notebook. Verify on GitHub that the latest version is visible in the repository.
4. Invite **[@tgvp](https://github.com/tgvp)** as a **repository collaborator**. The invitation gives the lecturer the link to your private repository.

By the deadline, the final notebook must be on GitHub and the invitation must be **pending or accepted**. You do not need to wait for the lecturer to accept. Keep the repository private and maintain the lecturer's access throughout assessment and the oral defence.

> **If the GitHub invitation expires**, resend the collaborator invitation to [@tgvp](https://github.com/tgvp) and notify the lecturer using your institutional email account.

No separate report, model file, web application or deep learning implementation is required.

## Assessment rubric

| Criterion | Weight | Maximum out of 20 |
| --- | ---: | ---: |
| Justification of the task and target from sources, cleaning decisions and evidence | 20% | 1.50 |
| Exploratory analysis and interpretation of plots | 10% | 0.75 |
| Justified split and CV design, documented partitions and leakage prevention | 20% | 1.50 |
| Justified model choice, baseline, complete pipeline, configuration tables and CV comparison | 20% | 1.50 |
| Metric justification, results tables, error analysis and limitations | 20% | 1.50 |
| Reproducible execution, inference and communication | 10% | 0.75 |
| **Total** | **100%** | **7.50** |
