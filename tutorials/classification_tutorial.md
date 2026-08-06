---
html:
  embed_local_images: true
  embed_svg: true
  offline: true
  toc: undefined
---
<!-- omit in toc -->
# Table of Contents
  
- [RuleMiner - classification project](#ruleminer---classification-project)
- [Project creation](#project-creation)
- [Dataset exploration](#dataset-exploration)
- [Splitting the dataset](#splitting-the-dataset)
- [Rule generation](#rule-generation)
- [Process tracking](#process-tracking)
- [Analysis of the generated ruleset](#analysis-of-the-generated-ruleset)
  - [Ruleset characteristics and prediction quality](#ruleset-characteristics-and-prediction-quality)
  - [Attribute and condition importance](#attribute-and-condition-importance)
  - [Rule coverage](#rule-coverage)
  - [Visualization](#visualization)
- [Prediction](#prediction)
- [Prediction quality](#prediction-quality)
- [Explaining individual decisions](#explaining-individual-decisions)
- [A second ruleset - advanced configuration](#a-second-ruleset---advanced-configuration)
- [Comparison of rulesets](#comparison-of-rulesets)
- [User-driven rule induction](#user-driven-rule-induction)
  - [Defining expert rules](#defining-expert-rules)
  - [Configuration of user-driven induction](#configuration-of-user-driven-induction)
  - [The resulting ruleset](#the-resulting-ruleset)
- [Comparison of all rulesets](#comparison-of-all-rulesets)
- [Summary](#summary)


# RuleMiner - classification project

This page presents example usage of RuleMiner system for solving classification problem on `seismic-bumps` dataset. You can access dataset [here](https://archive.ics.uci.edu/dataset/266/seismic+bumps).

The data describe the problem of high energy (higher than 10^4 J) seismic bumps forecasting in a coal mine. Data come from two of longwalls located in a Polish coal mine.
A single example summarises one shift, and the decision attribute `class` says whether a high-energy seismic bump occurred during the next shift (`1`) or not (`0`). Hazardous shifts are rare, so the dataset is highly unbalanced. n the data set there are only 170 positive examples representing class `1`.

The tutorial follows the complete analytical path: loading the data, exploring it, splitting it into training and test parts, generating rulesets with and withou expert knowledge, and interpreting the results.

# Project creation

After loging, the user can create a new project - a project groups one or more datasets together with all rulesets and reports created for them. Data loading is organised as a five-step wizard (see also [03 Data loading](https://github.com/ruleminer/ruleminer/wiki/03-Data-loading)):

1. In the first step, give the project a name and choose the problem of analysis. RuleMiner supports classification, regression, and survival analysis. For the seismic-bumps dataset, the decision attribute is nominal, so select the **Classification** option. For the purposes of this tutorial, we're using the name `Tutorial - seismic-bumps`, but you don't have to stick with it. Feel free to name the project whatever you like.

![Project information](images/classification/001_new_project.png)

2. In the second step, upload the CSV file containing the data. If you accidentally upload the wrong file, simply close the project and create it again.
3. In this step, specify how the file should be parsed and which columns should be imported. Attributes that are irrelevant to the analysis, such as identifiers or comments, can be excluded at this stage. In this case study, all 19 columns are retained.

![Data format and selection of columns](images/classification/002_selection_of_columns.png)

4. 4. In this step, select the data type for each column (nominal or numerical) and choose the decision column.For `seismic-bumps` the attributes `seismic`, `seismoacoustic`, `shift` and `ghazard` are nominal, the remaining ones are numerical, and `class` is set as the decision column.

![Column types and decision column](images/classification/003_column_types.png)

5. The last step is the name and the optional description of the dataset. In this example, we named the dataset `seismic-bumps` and left the description field empty. After clicking `Save` the project is created.

![Dataset name](images/classification/004_dataset_name.png)

# Dataset exploration

The newly created dataset opens in the `Dataset` tab. The table can be filtered column by column, limited to the set of visible columns (`Column selection`) and the whole view can be exported. The header confirms that the file was read correctly: **19 columns and 2584 rows**.

![Dataset view](images/classification/005_new_project.png)

The `Dataset Statistics` tab provides information about the dataset and performs a sanity check on its attributes. It identifies potentially suspicious columns, such as those that are nearly constant or appear to contain identifiers. We can see that the `seismic-bumps` dataset  the following message is displayed: *"Most of the values in the column are the same"* for the columns `ghazard`, `nbumps4`, `nbumps5`, `nbumps6`, `nbumps7`, and `nbumps89`.The table of numerical attributes gives the mean, minimum, maximum and the number of missing values for each attribute. 

![Dataset statistics](images/classification/006_2_ndataset_statistics.png)

The `Charts` tab allows you to inspect the distribution of each attribute. The histogram of the decision attribute reveals the most important characteristic of this dataset: a strong class imbalance.

![Class distribution](images/classification/007_class_distribution.png)

This has direct consequences for the whole analysis:

* accuracy alone would be a misleading measure, so for example **balanced accuracy** should be used instead,
* rules describing the minority class will probably be less precise than rules describing the majority class,
* the train/test split must preserve the class proportions.

# Splitting the dataset

To be able to evaluate the rules properly, the dataset is divided into a training and a test part. To create training and test sets, click the dataset name in the panel on the left side of the screen, then select `Split dataset` from the drop-down menu. (see also [05 Operations on a dataset](https://github.com/ruleminer/ruleminer/wiki/05-Operations-on-a-dataset)).

<!-- ![Split a dataset icon](images/classification/008_split_dataset_icon.png) -->

In the dialog, set the size of the test set, the splitting method, and the names of the two resulting datasets. Three methods are available:

| Method | Comment |
| --- | --- |
| **Stratified** | keeps the class distribution in both parts - the natural choice especially for imbalanced data |
| **Random** | a simple random draw |
| **Chronological** | keeps the order of examples |

Here a **stratified** split with 30% of the examples in the test set was used. In this example, the training dataset was named `seismic-bumps_train_70` and the test dataset `seismic-bumps_test_30`

![Split a dataset](images/classification/009_split_dataset.png)

Both datasets appear in the project tree as independent datasets, each with its own `Rulesets` and `Reports` sections. The training set `seismic-bumps_train_70` contains 1808 rows and the test set `seismic-bumps_test_30` the remaining 776 rows.

![Splitted datasets](images/classification/010_splited_datasets.png)

# Rule generation

Rule induction is started from the toolbar of the dataset the rules are to be learned from - in this case `seismic-bumps_train_70` (see also [05 Operations on a dataset](https://github.com/ruleminer/ruleminer/wiki/05-Operations-on-a-dataset)).

![Generate ruleset icon](images/classification/011_generate_rulest_icon.png)

You can either create rules **manually**, based on your domain knowledge, or generate them automatically using the **RuleKit** algorithm. RuleKit provides two configuration modes:

* **Simple** - four questions in plain language, from which RuleMiner derives the parameter values;
* **Advanced** - user can set all algorithm parameters.

In this tutorial, we will first generate rules using the `Simple` mode. This mode demonstrates how the RuleMiner system can be used without any knowledge of the underlying algorithm. For more information, see [06 Rule generation](https://github.com/ruleminer/ruleminer/wiki/06-Rule-generation).


**Question 1: Analysis Objective.** The purpose of this case study is to understand the conditions associated with seismic hazard, so the `Knowledge discovery (data mining)` option is selected.
The alternative option is intended for building a highly predictive model.
In this example, the ruleset was named `ruleset_knowledge_discovery`.

![Aim of the analysis](images/classification/012_knowledge_discovery_ruleset.png)

**Question 2: Generality vs. Precision.** More general rules cover more examples and are easier to interpret, but they may also cover counter-examples. In this case, more general rules were chosen.

![Knowledge discovery](images/classification/013_knowledge_discovery_ruleset.png)

**Question 3: Dataset Quality.** The `seismic-bumps` dataset is a carefully prepared benchmark dataset, so the first option is selected.

![Dataset quality](images/classification/014_knowledge_discovery_ruleset.png)

**Question 4: Calculation Time.** In this tutorial, we chose the more time-consuming option.

![Calculation time](images/classification/015_knowledge_discovery_ruleset.png)

Two additional options are available in the same window regardless of the configuration mode:

* **User-driven rule induction** allows you to incorporate your domain knowledge into the induction process. For example, you can require or prohibit specific attributes or conditions in the generated rules. We will explore this feature later in the tutorial.
* **Selection of attributes to be omitted** excludes chosen attributes from all rules.

After clicking `Create`, the rule induction process starts.

# Process tracking

Rule generation runs in the background, allowing you to continue working without interruption. The `Processes` view displays both active and completed tasks (see also [17 Process tracking](https://github.com/ruleminer/ruleminer/wiki/17-Process-tracking)). Here, you can view information about the process associated with the first induced ruleset.

For every completed task, RuleMiner stores the full execution context, including the dataset on which it was executed, the timestamps and execution time, the number of generated rules, and the complete list of algorithm parameters used. To view these details, left-click the selected row in the process list.

![Processes](images/classification/016_processes.png)

# Analysis of the generated ruleset

The ruleset is available in the project tree under the `Rulesets` section of the training dataset. It opens with a set of tabs that support different stages of the analysis:`Rules`, `Rule coverage`, `Rule comparison`, `Visualization`, `Prediction`, `Prediction quality`, `Explain decisions` and `Details`  (see [07 Description of the tabs](https://github.com/ruleminer/ruleminer/wiki/07-Description-of-the-tabs-with-the-most-important-functionalities)).

The `Rules` tab presents the induced rules together with their conclusion and metrics like precision or coverage. More characteristics can be shown by clicking `Columns selection` button. Each rule can be edited, deleted, deactivated or labelled.

![List of rules](images/classification/017_knowledge_discovery_ruleset_list.png)

Already at first glance the ruleset tells the story of the two classes:

* rules for `class = 0` (no hazard) are shorter - for example `nbumps2 < 2.50 AND nbumps3 < 3.50 AND nbumps < 6.50` has a precision of 0.94 and covers 97% of the examples of that class.
* rules for `class = 1` (hazard) are more complicated and much weaker - hazardous shifts are simply more complicated to describe.

Thanks to the rules, the model is interpretable, allowing you to analyze each rule even without a data science background.

## Ruleset characteristics and prediction quality

The `Prediction quality` tab evaluates the ruleset on a training dataset and show a list of measures with the characteristics of the ruleset itself. You can find this information on the `Rules` tab.

![Ruleset characteristics](images/classification/018_ruleset_characteristics.png)

<!-- | Selected results on the training set | Value |
| --- | --- |
| Accuracy | 0.82 |
| Balanced accuracy | 0.76 |
| Cohen's kappa | 0.26 |
| Macro F1 | 0.61 |
| Specificity | 0.83 |
| Number of rules | 21 |
| Average number of conditions per rule | 7.86 |
| Average rule precision / coverage | 0.49 / 0.6 |
| Fraction of significant / FDR-significant rules | 1 / 1 |
| Fraction of examples covered by ruleset | 1 | -->

We can see taht the created ruleset is compact - 21 rules cover the whole training set, and all of them are statistically significant. The characteristics are described in more detail in [10 Description of the results obtained](https://github.com/ruleminer/ruleminer/wiki/10-Description-of-the-results-obtained).

## Attribute and condition importance

RuleMiner can also present, separately for each class, how important each condition and each attribute is. It can be a significant information for understanding the dataset and for decision which attributes may not be needed. To view this data, go to the `Rules` tab and scroll to the very bottom of the page.

![Attribute and condition importance](images/classification/019_attribute_and_condition_importance.png)

The results are symmetric and easy to interpret:

* the most important conditions for `class = 0` are `nbumps2 < 0.50`, `gimpuls < 1,331.00` and `nbumps < 1.50`, while for `class = 1` the mirrored conditions `nbumps2 >= 0.50`, `nbumps >= 1.50` and `gimpuls >= 657.50` come first;
* in terms of attributes, safe shifts are described mainly by `gimpuls`, `nbumps` and `nbumps2` - the seismic activity registered during the shift;
* hazardous shifts additionally rely on the attributes connected with: `gimpuls`, `genergy` `nbumps2`, `senergy` and `maxenergy`. The recognition of a hazard therefore requires information about the energy of the recorded phenomena.

<!-- ## Filtering the data with rules

The `Rules` tab is not only a list. Every rule can be given a colour **label**, switched on or off (`Active`), used to **filter the dataset** and to **show its coverage**, which lets the user move from the model back to the examples: see which shifts a given rule describes, compare two rules on the same subset of data, or verify a suspicious rule against the raw records.

![Rule coverage selection](images/classification/020_rule_coverage_selection.png)

Deactivating a rule excludes it from prediction, so different variants of the ruleset can be tested without regenerating it - for example a compact set of the few most precise rules can be evaluated against the complete one ([08 Editing the ruleset](https://github.com/ruleminer/ruleminer/wiki/08-Editing-the-ruleset)). -->

## Rule coverage

The `Rule coverage` tab links the rules to individual records in the dataset. Any rule can be marked using the `Show coverage` option. In this example, we selected Rules 1 and 2 for further analysis.

![Rule coverage selection](images/classification/020_rule_coverage_selection.png)

You can then see which examples from the dataset are covered by the selected rules. The `Consider only examples uniquely covered by the rule` option further narrows the view to examples covered by exactly one of the selected rules. This makes it easier to understand what each rule contributes to the ruleset.

The `Covered by x rules` column says how many rules of the whole ruleset describe a given example, and the `Prediction` and `Real (Class)` columns place the model decision next to the true value which gives the ability for quick overview where the model makes mistake.

![Rule coverage](images/classification/021_rule_coverage_selection.png)

## Visualization

The `Visualization` tab offers two views. The `Importance` view contains the importance tables discussed above; the `Ruleset` view makes it possible to analyse the ruleset in the graphical way.
After selecting one or more rules in the panel on the left, you can enable or disable each condition independently. The panel on the right shows how many examples from each class satisfy the currently selected conjunction, along with the corresponding precision and coverage values.

![Visualization of the ruleset](images/classification/022_ruleset_visualization.png)

Additionaly to rule numer 1, we also chosen some conditions from rules 7 and 9:

![Selected conditions of rule 7](images/classification/023_ruleset_visualization.png)

![Selected conditions of rule 9](images/classification/024_ruleset_visualization.png)

The interactive graph is generated dynamically as you select different rules and conditions. In this graph rules and conditions are nodes and the edges are labelled with the number of examples of each class covered by the condition the edge starts from (see [Visualization tab](https://github.com/ruleminer/ruleminer/wiki/07-Description-of-the-tabs-with-the-most-important-functionalities#visualization-tab)).

![Graph visualization](images/classification/025_ruleset_visualization_graph.png)

The graphical visualization of the ruleset can shows **conditions shared by several rules**, which is difficult to see in the table of rules.
For our selected conditions the class `1` rules meet in the same nodes (`nbumps >= 1.5`, `nbumps2 >= 0.5`, `senergy < 37550`, `goimpuls >= -70.5`), which can be a common core of the description of hazard.

# Prediction

The `Prediction` tab applies the ruleset to a chosen dataset - here to the test set `seismic-bumps_test_30`. The result is the dataset with two additional columns, `Prediction` and `Real (Class)` for analysing model prediction row by row.

<!-- Three settings control how the rules are turned into a single decision:

* **conflict resolution method** - how the decision is made when rules with different conclusions cover the same example (`Use voting`),
* **conflict resolution measure** - the quality measure that weights the votes (`Correlation`), so that a precise rule counts more than a weak one,
* **use default rule** - assigns the majority class to examples that no rule covers, which guarantees that a decision is made for every example. -->

![Prediction for the test dataset](images/classification/026_predictions_for_test_datasets.png)


# Prediction quality

Then we can analyse the pediction quality of the rule-based model. `Prediction quality` tab shows the results for the train and the test dataset side by side, which is the most direct way to judge whether the ruleset generalises.

![Prediction quality](images/classification/026_predictions_quality.png)

| Measure | Training set | Test set |
| --- | --- | --- |
| Accuracy | 0.82 | 0.84 |
| Balanced accuracy | 0.76 | 0.73 |
| Cohen's kappa | 0.26 | 0.27 |
| Macro F1 | 0.61 | 0.63 |
| Specificity | 0.83 | 0.86 |
| Examples with a prediction | 100% | 100% |

The values on test dataset are practically the same as on the training data, so we can assume that there is no significant overfitting and the rule-based model can be used for unseen data.

The confusion matrix is show belowe.

![Confusion matrix for the test dataset](images/classification/027_confusion_matrix_for_test_dataset.png)

Out of 51 hazardous shifts in the test set the model detected 31 and missed 20, at the cost of 101 false alarms among 725 safe shifts. This is the information that can be analysed with domain experts - is this number of false alarms would be acceptable in practice? 

# Explaining individual decisions

The `Explain decisions` tab answers the question why a particular example received a particular decision. After choosing an example from the dataset (or entering one manually), RuleMiner shows the true value of the decision attribute, the decision made by the model, and the complete list of rules that cover the example. This distinguishes rule-based models from black-box modles: the decision of the model is auditable. Select example 911 from the dataset and test it.

![Explain decisions](images/classification/028_explain_decision.png)

# A second ruleset - advanced configuration

The rules described so far were generated with the simple configuration. A second ruleset is generated for the same training data with the `Advanced` configuration, which gives direct access to the parameters of the algorithm. In this example, the secend rulset name was named `C2_ruleset`.

![Advanced configuration](images/classification/028_configuration_C2_ruleset.png)

The most important changes with respect to the first ruleset are:

* the **C2 measure** is used both in the growing and in the pruning phase,
* the number of conditions in a rule is limited to **5**, and 
* the number of rules to **25** for each of the class.

The generated ruleset was added to the training dataset tree.

![C2 ruleset](images/classification/029_C2_ruleset.png)

The resulting `C2_ruleset` contains 50 rules (25 per class) with visibly shorter premises -  the average number of conditions (per rule) is 4.44.

![C2 ruleset statistics](images/classification/029_C2_ruleset_statistics.png)

# Comparison of rulesets

After generating a second ruleset we can compare it with our first one. The `Rule comparison` tab shows how similar the rules of two rulesets are. The results presented later in this tutorial are taken from the `ruleset_knowledge_discovery` dataset view. 
Two kinds of similarity are available:

* **syntactic** - how similar the premises are, i.e. the attributes and conditions the rules are built from,
* **semantic** - how similar the sets of covered examples are, regardless of how the rules are written.

The comparison starts with selecting the rule of interest in the current ruleset - here r21, the most general rule for the hazardous class (coverage 0.99, precision 0.08) from the first rulest was choosen.

![Rule comparison](images/classification/030_ruleset_comparision_with_C2_ruleset.png)

Next the ruleset to compare with is chosen,

![Selection of a ruleset](images/classification/031_ruleset_comparision_selection_of_ruleset.png)

and the rules from that ruleset are selected - in this case the five rules with the highest coverage.

![Selection of rules from the C2 ruleset](images/classification/031_ruleset_comparision_selection_of_rules_from_C2_ruleset.png)

The semantic comparison gives the highest score (0.91) to rule 50 of `C2_ruleset`, which is the only selected rule with the conclusion `class = 1` - but the scores for the remaining rules stay high as well (0.88, 0.77, 0.75, 0.69).

![Semantic comparison results](images/classification/032_ruleset_comparision_results.png)

The syntactic comparison separates the rules much more sharply - rule 50 reaches 0.73, while the others fall to 0.49, 0.43, 0.25 and 0.18.

![Syntactic comparison results](images/classification/032_syntactic_ruleset_comparision_results.png)

Using this tab we can analyse how similar two rulesets are.

# User-driven rule induction

The two rulesets generated so far were derived from the data alone. RuleMiner also allows the knowledge of the user to be included in the induction process. This is the feature that distinguishes the system from a standard machine learning tools. The option is available in the rule generation window, both in the simple and in the advanced configuration. The options are descibed in [Introducing user knowledge](https://github.com/ruleminer/ruleminer/wiki/06-Rule-generation#introducing-user-knowledge). By entering user-driven rules, we create a third ruleset. In this example, it was named `user_driven_ruleset`.

![User-driven rule induction](images/classification/033_user-driven_rule_induction_option.png)

## Defining expert rules

For `seismic-bumps` an expert kwnowledge described in [RuleKit-python tutorial](https://adaa-polsl.github.io/RuleKit-python/serve/v2.1.24.1/rst/tutorials/expert_rules.html) was used.

Belowe we can see the editor for creating expert rule. By default, only the AND operator is displayed. Clicking the `+` icon expands the conditions section and displays the fields used to configure the conditions. A threshold on the `gimpuls` at the level of 750 was descibed. The panel on the right evaluates the rule against the data while it is being written: it shows how many examples of the class satisfy the premise (`p`) out of all examples of that class (`P`), together with the resulting precision and coverage.

![Definition of an expert rule](images/classification/034_2_expert_rule_definition.png)

The first rule, `IF gimpuls < 750 THEN class = 0`, turns out to be strong: precision 0.96 at a coverage of 0.8. When the first rule is added, the complementary rule for the hazardous class proves to be much weaker, with a precision of 0.15 and a coverage of 0.49.

![Definition of the second expert rule](images/classification/035_2_expert_rule_definition_second_rule.png)


This immediate feedback is valuable in itself. Even before any rules are generated, you can see that the threshold separates safe shifts well, but is far from sufficient for identifying hazardous ones.

You can then incorporate additional domain knowledge. In this tutorial, we will also specify preferred and forbidden attributes and conditions.

## Configuration of user-driven induction

The complete configuration used in this example is shown below:

* two user-defined rules based on the `gimpuls` threshold,
* the preferred condition: `seismic = {a}` for class `0`,
* the forbidden attributes: `seismoacoustic` (class `0`),`ghazard` (class `1`),
* the preferred attribute: `gimpuls` for the class `1`,

![User-driven rule induction configuration](images/classification/037_user-driven_rule_induction_configuration.png)

## The resulting ruleset

The generated `user_driven_ruleset` consists of 20 rules built from 143 conditions - it is the most compact of the three rulesets, and all of its rules are statistically significant. The `Details` tab documents the whole run: the generation method, the complete list of algorithm parameters and the prediction configuration.

![Details of the user-driven ruleset](images/classification/038_user-driven_ruleset_details.png)

The expert knowledge that was used in induction can be also 
seen from the `Details` tab. It is recorded in the same form in which the algorithm received it.

![User-driven configuration information](images/classification/039_user-driven_configuration_information.png)

You can see that the same configuration was used in [RuleKit-python tutorial](https://adaa-polsl.github.io/RuleKit-python/serve/v2.1.24.1/rst/tutorials/expert_rules.html):

![The same configuration in RuleKit](images/classification/040_rulekit_comparision_of_user-driven_configuration.png)

# Comparison of all rulesets

The project now contains three rulesets built on the same training data with three different approaches. The `Compare` option, available from the context menu of the `Rulesets` node, evaluates all of them together.

![Compare rulesets option](images/classification/041_compare_rulesets_option.png)

The comparison is divided into two parts. **Knowledge discovery** describes the structure of the rulesets. **Predictive capability** reports the quality measures on the training set and on any test set chosen from the project.

![Comparison of rulesets](images/classification/042_comparision_of_rulesets.png)


As shown, the `C2_ruleset` achieves the lowest balanced accuracy. It performs better on the majority class but worse on the rare hazardous shifts, which are the primary focus of this analysis. Nevertheless, the generated rulesets are fairly similar in terms of their predictive performance.

You can expand each row to view all evaluation measures, together with the parameters used to generate the ruleset. A direct link to the ruleset is also provided.

![Details in the comparison of rulesets](images/classification/043_ccomparision_of_rulesets.png)

# Summary

The case study has covered the complete analytical workflow in RuleMiner: loading and exploring the data, splitting it using a stratified approach, generating rules in three different ways, evaluating them on unseen data, and comparing the results.

In this analysis, we obtained a model with a balanced accuracy of approximately 0.73 on the test set, as well as insights that can be discussed with domain experts.


Every step of the process, including the generation parameters, expert knowledge, and quality measures, is recorded in the project and can be exported. As a result, the analysis remains reproducible and open to review.

Further functionalities, such as [report generation](https://github.com/ruleminer/ruleminer/wiki/16-Report-generation), [saving](https://github.com/ruleminer/ruleminer/wiki/12-Saving-the-ruleset), [importing rulesets](https://github.com/ruleminer/ruleminer/wiki/13-Import-ruleset), and [prediction for a new dataset without a decision attribute](https://github.com/ruleminer/ruleminer/wiki/15-Prediction-for-a-new-dataset-without-a-decision-attribute), are described in the corresponding chapters of the user manual.