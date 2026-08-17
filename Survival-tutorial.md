# RuleMiner - survival project

This page presents example usage of the RuleMiner system for solving a survival analysis problem on the `bone-marrow` dataset. The original data is available [here](https://archive.ics.uci.edu/dataset/565/bone+marrow+transplant+children), but in this tutorial we will work on a sample RuleMiner project with the dataset already loaded.

The dataset describes pediatric patients with several hematologic diseases: malignant disorders (e.g. acute lymphoblastic leukemia, acute myelogenous leukemia, chronic myelogenous leukemia, myelodysplastic syndrome) and non-malignant disorders (e.g. severe aplastic anemia, Fanconi anemia and X-linked adrenoleukodystrophy). All patients underwent unmanipulated allogeneic unrelated donor hematopoietic stem cell transplantation.

Each example is one patient, and the outcome is described by two attributes: 
* `survival_time` - the time of observation (if the patient was alive) or the time to the event (if the patient died), in days,
* `survival_status` - the survival status (0 - alive, 1 - dead).

This is what distinguishes survival analysis from classification. You are not predicting a label, but estimating how the risk of an event (the death of a patient) changes over time, and you have to use the information carried by censored observations instead of discarding it.

If you are new to RuleMiner, start with the [classification tutorial](Classification-tutorial), which covers the interface in more detail. This page focuses on what is specific to survival analysis.

<!-- omit in toc -->
## Table of Contents

- [Loading the sample project](#loading-the-sample-project)
- [Exploring the data](#exploring-the-data)
- [The ruleset](#the-ruleset)
  - [Comparing survival curves](#comparing-survival-curves)
  - [Ruleset characteristics and prediction quality](#ruleset-characteristics-and-prediction-quality)
  - [Explaining individual decisions](#explaining-individual-decisions)
- [Cross-validation](#cross-validation)
- [User-driven rule induction](#user-driven-rule-induction)
  - [Defining an expert rule](#defining-an-expert-rule)
  - [Preferred and forbidden attributes](#preferred-and-forbidden-attributes)
  - [The resulting ruleset](#the-resulting-ruleset)
- [Adding your own rules to an existing ruleset](#adding-your-own-rules-to-an-existing-ruleset)
  - [Modified ruleset](#modified-ruleset)
    - [Deactivating rules instead of deleting them](#deactivating-rules-instead-of-deleting-them)
- [Generating a report](#generating-a-report)
  - [Configuring the knowledge discovery report](#configuring-the-knowledge-discovery-report)
  - [Reading the report](#reading-the-report)
- [Summary](#summary)

# Loading the sample project

After logging in to the RuleMiner system, go to the project list and, in the `Sample projects` panel on the right, click `Load sample project (Survival)`. The project with the `bone-marrow` dataset and a ready ruleset will be added to your account.

![Load a sample project](tutorials/images/survival/01_load_sample_project.png)

If you would rather load your own data, the five-step wizard works exactly as in the classification tutorial, with two differences: in the first step choose **survival** as the project purpose, and in the column configuration indicate the **survival time** and the **survival status** attributes instead of a single decision column. See [03 Data loading](03-Data-loading) for details.

# Exploring the data

Open the `bone-marrow` dataset where you can explore and analyse the data. In the `Charts` tab, for a survival project, RuleMiner draws the Kaplan-Meier estimator for the whole dataset. It shows how the probability of survival changes over time.

![Kaplan-Meier estimator for the whole dataset](tutorials/images/survival/02_KM_full_dataset.png)

We can see that for this dataset the probability drops steeply during the first 500 days, and then the curve flattens out and stays at roughly 0.55 for the rest of the observation period. In other words, the risk is concentrated in the period shortly after the transplantation.

During the analysis, we will look for rules that describe a group whose curve differs visibly from that of the whole dataset.

In the same tab you can also find other charts, e.g. the correlation matrix.

![Correlation matrix](tutorials/images/survival/03_correlations.png)

It is worth a look before induction, because strongly correlated attributes tend to produce rules that say the same thing in different words. The correlation of -0.76 between `survival_time` and `survival_status` is expected and simply reflects how censoring works.

If you want to avoid such duplication, you can exclude selected attributes in the rule generation window, or forbid them for a specific group of rules - which is shown in the [user-driven induction](#user-driven-rule-induction) section below.

# The ruleset

Open the `ruleset` node in the project tree. The layout of the tabs is the same as in classification and regression projects.

The `Rules` table describes each rule with survival-specific columns. You can see that the conclusion of a rule is presented as a survival curve. The `Median survival time` column gives the time at which the curve of the rule falls to 0.5; `inf` means it never does.

![The ruleset](tutorials/images/survival/04_ruleset.png)

The six rules show groups of patients with clearly different outcomes, for example:

* `r1` has a median survival time of `inf`;
* `r3` has a median of 413 days;
* `r6`, which combines a low CD34 cell dose with an older donor, has a median of only 41 days.

## Comparing survival curves

The thumbnails of the survival curves are useful for reviewing the results. However, to compare groups you need to analyse the curves on a single plot. Select the rules that interest you, open the context menu of a rule and choose `Survival curve plot`. In this example, we selected rules `r1`, `r3` and `r6`.

![The survival curve plot option](tutorials/images/survival/05_selected_rules.png)

RuleMiner draws the selected curves together with the curve for all examples, so every group is shown against the baseline you saw in the `Charts` tab.

![Survival curves for selected rules](tutorials/images/survival/06_survival_plots_for_rules.png)

The green curve (r1) stays clearly above the baseline. The orange curve (r3) follows the baseline for the first 400 days and then falls sharply. The blue curve (r6) collapses to almost zero within 200 days, which identifies a small, severely endangered group.

## Ruleset characteristics and prediction quality

Go to the `Prediction quality` tab. For survival projects, quality is measured with the **Integrated Brier Score (IBS)**, which compares the predicted survival curves with the observed outcomes over the whole time range. The lower the value, the better.

![Prediction quality and ruleset characteristics](tutorials/images/survival/07_rules_evaluation_on_full_set.png)

In our example, we obtained six rules with four conditions each on average. They cover every patient in the dataset and all of them are statistically significant. Keep in mind that this evaluation is done on the same data the rules were induced from.

You can also analyse which conditions and attributes are the most important.

![Attribute and condition importance](tutorials/images/survival/08_attr_cond_importance.png)

`relapse = {yes}` is by far the strongest single condition (0.85), and among the attributes `relapse` and `recipient_age` lead jointly (1.18 each), followed by `recipient_body_mass` (0.84), `donor_age` (0.71) and `CD34_x1e6_per_kg` (0.49).

## Explaining individual decisions

In the `Explain decisions` tab, you can pick a patient from the dataset and click `Calculate`. In this example, we selected example `#1`.

![Explaining a decision - the example](tutorials/images/survival/09_explain_decision_example.png)

RuleMiner lists all the rules that cover this patient, each with its own survival curve, median survival time and logrank statistic.

![Rules covering the example](tutorials/images/survival/10_explain_decision_covering_rules.png)

This patient is covered by two rules that point in different directions: r3 with a median of 413 days, and r4 with a median of `inf`. The prediction for the patient combines both curves.

# Cross-validation

The IBS reported above was computed on the training data. To check how the rules behave on data they have not seen, generate a ruleset with cross-validation. Cross-validation splits the data into `k` equally sized folds and repeats the induction `k` times, each time training on `k-1` folds and testing on the one left out, so that every example is used for testing exactly once.

Open the context menu of the `Rulesets` node and choose `Generate a ruleset`.

![Generate a ruleset](tutorials/images/survival/11_generate_ruleset.png)

Configure the induction as usual - here the `Simple` mode with `Knowledge discovery (data mining)` as the aim - and then tick **k-fold cross-validation** at the bottom of the window. In our example, we perform 10-fold cross-validation, so set `k = 10`.

![Cross-validation configuration](tutorials/images/survival/12_k-fold_CV_configuration.png)

Note that this is not the same thing as the train/test split used in the classification tutorial. Cross-validation uses every example for both training and testing across the folds, which is the usual choice for small datasets.

With the cross-validation option enabled, RuleMiner also displays a ruleset induced from the whole dataset.

![The ruleset induced from the whole dataset](tutorials/images/survival/13_ruleset_whole_dataset.png)

The cross-validation results are shown in the `Prediction quality` tab, below the standard evaluation.

![Cross-validation results](tutorials/images/survival/14_cross-validation_results.png)

The average IBS on the test folds equals the average on the training folds (0.20 both), which means the rules are not overfitted. The last two columns are also informative: the algorithm consistently produced 3 to 4 rules with about 2.5 conditions each, regardless of which fold it was trained on. The results show that both the structure and the quality of the model are stable.

# User-driven rule induction

In this example you will also generate user-driven rules. RuleMiner lets you put your own knowledge into the induction process.

Start a new rule generation and switch on the `User-driven rule induction` option.

![User-driven rule induction](tutorials/images/survival/15_user-driven_rule_induction.png)

## Defining an expert rule

Click `Add` next to `User-defined rules` and build the premise from the dropdown lists. For this example, the rule combines a low cell dose per kg of recipient body weight (the `CD34_x1e6_per_kg` attribute) with the absence of the development of extensive chronic graft versus host disease (the `extensive_chronic_GvHD` attribute).

![Defining an expert rule](tutorials/images/survival/16_user_driven_expert_rule.png)

The panel on the right evaluates the rule against the data while you are writing it, and for a survival project this evaluation is itself a survival analysis: you get the Kaplan-Meier curve for the group your premise defines together with the median survival time, the confidence interval, and the number of events and censored observations. At the bottom you can see the text version of the rule.

## Preferred and forbidden attributes

For the user-driven induction you can also add preferred and forbidden conditions and attributes. The configuration used here is similar to the one from the [tutorial for the RuleKit-python package](https://adaa-polsl.github.io/RuleKit-python/serve/v2.1.24.1/rst/tutorials/expert_rules.html#id4):

* the expert rule defined above,
* `CD34_x1e6_per_kg` as a preferred attribute,
* `ANC_recovery` as a forbidden attribute.

![User-driven configuration](tutorials/images/survival/16_user_driven_configuration.png)

## The resulting ruleset

The generated ruleset contains four rules.

![The user-driven ruleset](tutorials/images/survival/17_user_driven_rules.png)

Your expert rule survived induction and was extended with two further conditions (r1: `CD34_x1e6_per_kg < 10.00 AND extensive_chronic_GvHD = {no} AND relapse = {no} AND tx_post_relapse = {no}`, median `inf`).

![Characteristics of the user-driven ruleset](tutorials/images/survival/18_user_driven_rules_characteristics.png)

The user-driven ruleset is simpler than the first ruleset. There are four rules with an average of two conditions and its IBS is very similar (0.22 against 0.21). But it covers only 83% of the patients, and only half of its rules are statistically significant.

# Adding your own rules to an existing ruleset

In the RuleMiner system, any ruleset can be modified after induction. You can, for example, add a new rule to the ruleset - use `+ Add rules` below the rules table.

![The add rule option](tutorials/images/survival/19_add_rule_option.png)

You can define your own rule or copy one from an existing ruleset.
Here, we select existing rule - in the `Rule generation` window click `Select rules from existing set of rules` instead of `Add rule`.

![Selecting rules from an existing set of rules](tutorials/images/survival/20_add_rule_from_exsisting_option_part2.png)

Pick the source ruleset from the project tree. Here, you are extending the `user-driven induction` ruleset with a rule taken from `ruleset` - the first ruleset from this project.

![Selecting the source ruleset](tutorials/images/survival/21_select_ruleset.png)

The rules of the source ruleset are listed with their premises, curve thumbnails, median survival times and logrank statistics. Before you choose, you can display more information - click `Column selection` and add the columns you need.

![Column selection](tutorials/images/survival/22_column_selection.png)

Select the number of events and the support columns. Tick the rules you want to copy. In this example, we chose the rule with the highest support. Click `Accept` and then `Add rules` to attach it to the ruleset.

![Selecting the rule to add](tutorials/images/survival/23_selection_of_rule_to_add.png)

![Adding the rule](tutorials/images/survival/24_add_rule.png)

## Modified ruleset

The ruleset now has five rules, with the copied one as `r1`.

![The extended ruleset](tutorials/images/survival/25_new_ruleset.png)

After the change, you should refresh the results (see [09 Indicators recalculation](09-Indicators-recalculation)). Analyse the statistics of the modified ruleset.

![Characteristics of the extended ruleset](tutorials/images/survival/26_new_ruleset_characteristics.png)

| | before (4 rules) | after (5 rules) |
| --- | --- | --- |
| Number of rules | 4 | 5 |
| Total number of conditions | 8 | 10 |
| Average conditions per rule | 2 | 2 |
| Average rule coverage | 0.29 | 0.41 |
| Fraction of significant rules | 0.5 | 0.6 |
| Fraction of FDR-significant rules | 0.5 | 0.6 |
| Fraction of examples covered by ruleset | 0.83 | 0.95 |

One rule closed most of the coverage gap left by the constrained induction: 83% of the patients before, 95% after. The share of significant rules went up as well (0.6 = three rules out of five).

### Deactivating rules instead of deleting them

You can also switch a rule off without removing it and check how the results change. Clear the `Active` checkbox - here for `r1` and `r2` - and the ruleset behaves as if those rules did not exist, while the premises stay in the table and can be brought back with one click.

![Deactivated rules](tutorials/images/survival/27_rules_disabled.png)

The characteristics follow the active rules only.

![Characteristics with two rules deactivated](tutorials/images/survival/28_rules_characteristics_with_disabled_rules.png)

| | 5 active rules | 3 active rules |
| --- | --- | --- |
| Number of rules | 5 | 3 |
| Total number of conditions | 10 | 4 |
| Average conditions per rule | 2 | 1.33 |
| Average rule coverage | 0.41 | 0.31 |
| Fraction of significant rules | 0.6 | 0.33 |
| Fraction of examples covered by ruleset | 0.95 | 0.83 |

Use the `Export` button above the table to save the rules or the characteristics of any variant you want to keep. More on editing rulesets in [08 Editing the ruleset](08-Editing-the-ruleset).

# Generating a report

Rules are not the only view of the data RuleMiner offers. A report runs a set of standard methods on the same dataset and collects the results in one document.

Open the context menu of the `Reports` node and choose `Generate reports`.

![The generate reports option](tutorials/images/survival/29_generate_report_option.png)

Three kinds of report are available: `Exploratory analysis`, `Knowledge discovery` and `Predictive analysis`. For this example, choose **Knowledge discovery**.

![Selecting the report type](tutorials/images/survival/30_knowledge_discovery_report.png)

## Configuring the knowledge discovery report

Give the report a name - `Report KD - BMT dataset` here - and leave the default parameters of the preprocessing.

![Report configuration - preprocessing](tutorials/images/survival/31_knowledge_discovery_report_configuration_part1.png)

Scroll down to the `Algorithms` section. For a survival, project three families of methods are available: the Cox proportional hazard model, survival trees, and frequent itemsets with association rules. Click `Generate report`.

![Report configuration - algorithms](tutorials/images/survival/32_knowledge_discovery_report_configuration_part2.png)

The report is computed in the background, so you can keep working. Its progress is visible in the `Processes` tab, next to the earlier induction and cross-validation runs.

![The report process](tutorials/images/survival/33_report_process.png)

When it finishes, the report appears under the `Reports` node in the project tree.

![The generated report in the project tree](tutorials/images/survival/34_report_available.png)

## Reading the report

The report opens as a document. It starts with the parameters it was generated with so that the result can be reproduced later.

![Report - parameters](tutorials/images/survival/35_KD_report_part1.png)

The Cox model contributes predicted survival functions for individual patients, with the attribute values of those patients in a table below the plot.

![Report - predicted survival functions](tutorials/images/survival/36_KD_report_part2.png)

The survival tree is shown with a Kaplan-Meier plot in every node.

![Report - survival tree](tutorials/images/survival/37_KD_report_part3_survival_tree.png)

You also obtain rankings of the attributes. The Cox model reports a C-index for each feature separately, and the survival tree reports permutation importance.

![Report - Cox feature importance](tutorials/images/survival/38_KD_report_part4.png)

![Report - permutation importance of the survival tree](tutorials/images/survival/39_KD_report_part5.png)


# Summary

This tutorial showed how the RuleMiner system can be used to perform survival analysis. You induced rules using three different approaches:

* automatic induction on the whole dataset,
* cross-validation analysis,
* user-driven induction on the whole dataset.

Additionally, the results of different algorithms, collected in the knowledge discovery report, were presented.

The tutorial covers only selected functionalities of the RuleMiner system. More can be found in the [RuleMiner wiki](Home) and [other tutorials](19-Tutorials).