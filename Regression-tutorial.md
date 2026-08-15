# RuleMiner - regression project

This page presents an example of using the RuleMiner system to solve a regression task on the `methane` dataset. The CSV datasets used in this tutorial are:
* [methane.csv](./tutorials/datasets/methane/methane.csv),
* [methane-train.csv](./tutorials/datasets/methane/methane-train.csv),
* [methane-test.csv](./tutorials/datasets/methane/methane-test.csv).

These files were created from the ARFF datasets published in the [RuleKit repository](https://github.com/adaa-polsl/RuleKit/tree/master/data/methane).

The goal is to predict the maximum methane concentration that will be recorded by the `MM116` sensor during the next 3 minutes. Data were collected from a longwall mining site in a Polish cole mine. The decision attribute, `MM116_pred`, stores the maximum methane concentration registered by the `MM116` sensor within the following 3-minute period.

This tutorial guides you through the complete analytical workflow: loading and exploring the dataset, splitting the data into training and test sets, generating rule sets both with and without expert knowledge, and interpreting the resulting models and predictions.

<!-- omit in toc -->
# Table of Contents

- [Project creation](#project-creation)
- [Dataset exploration](#dataset-exploration)
- [Loading train and test dataset](#loading-train-and-test-dataset)
- [Rule generation](#rule-generation)
- [Analysis of the generated ruleset](#analysis-of-the-generated-ruleset)
  - [Ruleset characteristics and prediction quality](#ruleset-characteristics-and-prediction-quality)
  - [Attribute and condition importance](#attribute-and-condition-importance)
  - [Visualization](#visualization)
  - [Prediction quality](#prediction-quality)
  - [Explaining individual decisions](#explaining-individual-decisions)
- [A second ruleset - advanced configuration](#a-second-ruleset---advanced-configuration)
- [Comparison of rulesets](#comparison-of-rulesets)
- [User-driven rule induction](#user-driven-rule-induction)
  - [Configuration of user-driven induction](#configuration-of-user-driven-induction)
  - [The resulting ruleset](#the-resulting-ruleset)
- [Comparison of all rulesets](#comparison-of-all-rulesets)
- [Summary](#summary)

# Project creation

Project creation was described in detail in the classification tutorial (feel free to refer to it if you have not already done so). The tutorial is available [here](Classification-tutorial). Additional information about the data import process can also be found in the [03 Data loading](03-Data-loading) wiki section.

In this tutorial, we will only briefly go through the project creation process. Instead of discussing every step in detail, we will focus on the aspects that differ when working with regression problems.

1. Assign a name to the project, then select the type of problem to be analyzed. For the `methane` dataset, the target variable (decision attribute) is numerical, so the `Regression` project type should be selected. In this tutorial, the project is named `Tutorial - methane`.
   
![Project information](tutorials/images/regression/001_new_project.png)

2. Upload the CSV file containing the dataset.

3. Leave all columns selected.
   
4. In this step, select `MM116_pred` as the decision column.

![Decision column](tutorials/images/regression/002_column_types.png)

5. Name the dataset `methane` and leave the description field blank.

![Dataset name](tutorials/images/regression/003_dataset_name.png)

# Dataset exploration

The header confirms that the file was imported successfully, showing a total of 8 columns and 19,096 rows.

![Dataset view](tutorials/images/regression/004_dataset.png)

In the `Dataset statistics` tab, you can verify the quality of the imported data. The message *“No suspicious columns”* indicates that no potentially problematic columns were detected. Since the dataset contains only numerical variables, the `Nominal attributes` section displays “No data to display”. The `Numerical attributes` section provides summary statistics for each attribute, including the number of missing values. In this dataset, all attributes have 0 missing values, which means the dataset is complete.

![Dataset statistics](tutorials/images/regression/005_dataset_statistics.png)

For the analyzed dataset, the `Charts` tab displays a correlation matrix, which shows the correlation coefficients between individual attributes. The correlation coefficient ranges from **-1 to 1**, where:
- **-1** indicates a perfect negative correlation, meaning that as the value of one attribute increases, the value of the other decreases,
- **0** indicates no correlation between the attributes,
- **1** indicates a perfect positive correlation, meaning that both attributes increase together.

In this dataset, the decision attribute `MM116_pred` is strongly positively correlated with `MM31`. The correlation coefficient is approximately **0.7**, indicating a strong relationship between these variables.
Another attribute that exhibits a strong positive correlation with `MM116_pred` is `MM116`. This is expected because `MM116_pred` is derived from measurements recorded by the `MM116` sensor.

![Chart Correlation](tutorials/images/regression/006_chart_correlation.png)

The second chart available in the `Charts` tab is a histogram of numerical attributes. It presents the distribution of values for a selected numerical attribute by grouping observations into predefined value intervals (bins).

A histogram helps users better understand the characteristics of the data by revealing its distribution, identifying the most common value ranges, and detecting potential outliers.

For example, for the `MM116_pred` attribute, most observations are concentrated in the 0.8-1.2 range, indicating the values that occur most frequently in the dataset. At the same time, several observations can be seen at considerably higher values. These occur infrequently and are separated from the main part of the distribution, suggesting the presence of potential outliers.

![Chart Histogram](tutorials/images/regression/007_histogram.png)

# Loading train and test dataset

Detailed information about splitting data into training and test sets is provided in the classification tutorial. In this tutorial, we will use datasets that have already been prepared and divided into training and test sets.

To import the training data, click the `Load New Dataset` button located in the lower-left corner of the screen and select the `methane-train` file.

In the **Data Format** step, leave the default settings unchanged. In the next step, select `MM116_pred` as the decision column. Name the dataset `methane-train`, matching the name of the imported file.

After completing the import, repeat the same procedure for the `methane-test` file, using `methane-test` as the dataset name.

*Note: The imported files must be in CSV format.*

# Rule generation

The rule generation process is described in detail in the classification tutorial (see [this section](Classification-tutorial#rule-generation)). In this tutorial, we will begin by generating rules using the simple RuleKit configuration.

As a reminder, the `Rule Generation` window can be opened by clicking the button highlighted in the figure below.

![Generate Ruleset](tutorials/images/regression/008_generate_ruleset_icon.png)

In the first step, enter `ruleset_knowledge_discovery` in the `Ruleset name` field. For this tutorial, leave all remaining settings at their default values throughout the entire configuration process.

No additional modifications are required beyond assigning a name to the ruleset.

![Rule Generation](tutorials/images/regression/009_rule_generation.png)

# Analysis of the generated ruleset

The `Rules` tab displays the induced rules along with their conclusions and performance metrics, such as MAE (Mean Absolute Error) and RMSE (Root Mean Squared Error). More characteristics can be shown by clicking the `Columns selection` button. Each rule can be edited, deleted, deactivated or labelled.

![Rules](tutorials/images/regression/010_rules.png)

## Ruleset characteristics and prediction quality

The `Prediction quality` tab evaluates the ruleset on the training dataset and shows a list of measures with the characteristics of the ruleset itself.

![Prediction Quality](tutorials/images/regression/011_prediction_quality.png)

We can see that the created ruleset is compact - 7 rules cover the whole training set, and all of them are statistically significant. The characteristics are described in more detail in [10 Description of the results obtained](10-Description-of-the-results-obtained).

## Attribute and condition importance

RuleMiner can also present how important each condition and each attribute is. It can be significant information for understanding the dataset and for deciding which attributes are not needed.

![Importance](tutorials/images/regression/012_importance.png)

The results are easy to interpret:
 * the condition MM116 $\geqslant$ 1.05 has the highest importance score (0.74), indicating that it has the strongest influence on the predicted methane concentration,
 * other important conditions include MM116 < 0.55 and MM31 $\geqslant$ 0.23,
 * the most important attribute used by the model is MM116 (2.45),
 * the second most important attribute is MM31 (1.41).

These results are consistent with the correlation analysis presented earlier, which showed that `MM116` and `MM31` are the attributes most strongly related to the target variable `MM116_pred`.

## Visualization

The graphical visualization of the selected conditions reveals relationships between the rules.
Here, we selected the conditions from Rules 1, 3 and 6:

![Rule 1](tutorials/images/regression/013_rule1.png)

![Rule 3](tutorials/images/regression/014_rule3.png)

![Rule 6](tutorials/images/regression/015_rule6.png)

![Graph](tutorials/images/regression/016_graph.png)

It can be observed that Rules 3 and 6 share two conditions: `MM116 < 0.85` and `PG072 < 1.55`. This means that both conditions occur simultaneously in these rules.

In addition, Rules 1 and 6 are connected through the shared condition `MM31 ≥ 0.18`, represented by a common node in the graph.

## Prediction quality

In the `Prediction quality` tab we can analyze how well the model works when it comes to predicting the `MM116_pred` value for new examples.

![Prediction Quality](tutorials/images/regression/019_prediction_quality.png)

The prediction quality metrics obtained for the training and test datasets are very similar. For both datasets, the MAE and RMSE values are low, indicating good predictive performance. In addition, the model generates predictions for 100% of the observations.

The small differences between the results obtained for the training and test datasets suggest that the model is not significantly overfitted and generalizes well to unseen data.

## Explaining individual decisions

RuleMiner makes it possible to explain the model prediction for a specific example.

Select observation `#13` and click the `Calculate` button. You will see that the true value of `MM116_pred` for this example is `1.4`, whereas the model predicted a value of `0.85`. RuleMiner also shows that the only rule that covers this example is rule `r7`, with a decision value of `0.85`. Since only one rule covers this example, this exact value is the model's prediction.

![Explain Decisions](tutorials/images/regression/020_explain_decisions.png)

# A second ruleset - advanced configuration

The second ruleset is generated using the Advanced configuration. For the purposes of this tutorial, it is named `RSS_ruleset`.

Compared with the first ruleset, the main changes are:
  * the RSS measure is used both in the growing and in the pruning phase,
  * the number of conditions in a rule is limited to 5,
  * the number of rules to 25.

![New ruleset](tutorials/images/regression/021_new_ruleset.png)

All remaining parameters are left unchanged.

The generated ruleset was added to the training dataset tree.

![RSS Ruleset](tutorials/images/regression/022_RSS_ruleset.png)

The resulting `RSS_ruleset` contains 14 rules with visibly shorter premises - the average number of conditions (per rule) is 4.36.

![Characteristics](tutorials/images/regression/023_characteristics.png)

# Comparison of rulesets

The `Rule Comparison` tab in the `ruleset_knowledge_discovery` ruleset allows rules from different rulesets to be compared. A detailed description of the available comparison methods is provided in the classification tutorial.

The comparison process begins by selecting a rule from the currently analyzed ruleset. In this example, rule `r6` was chosen because it has one of the lowest RMSE values.
![Rule Comparison](tutorials/images/regression/024_rule_comparison.png)

Next, select the ruleset against which the comparison will be performed, as shown in the figure below.

![Select a Ruleset](tutorials/images/regression/025_select_ruleset.png)

In the final step, select the rules from the newly generated ruleset. In this example, the **three rules with the lowest RMSE values** were selected and compared with rule r6 from the `ruleset_knowledge_discovery` ruleset.

![Selection of rules from the RSS ruleset](tutorials/images/regression/026_select_of_rules.png)

The **semantic** comparison results show that `r14` from the `RSS_ruleset` achieved the highest similarity score (`Similarity` = 0.77).
The remaining compared rules achieved considerably lower similarity scores of 0.27 and 0.17, respectively.

![Semantic comparison results](tutorials/images/regression/027_similarity.png)

After changing the comparison type to **syntactic** comparison and recalculating the results, it can be observed that this comparison method provides less separation between the compared rules. Rule 14 from the `RSS_ruleset` still achieves the highest similarity score, with a `Similarity` value of 0.82.

Unlike the semantic comparison, the other two rules also obtain relatively high similarity scores, reaching 0.64 and 0.47, respectively.

![Syntactic comparison results](tutorials/images/regression/028_syntactic_similarity.png)

# User-driven rule induction

To access the expert knowledge definition options, expand the `User-driven rule induction` section shown in the figure below. First, define User preferred condition by clicking `Add +` next to this section.

![User-driven rule induction option](tutorials/images/regression/029_user_driven.png)

In the expert rule editor, the first preferred condition is `PD` $\geqslant$ 0.50. Additionally, the condition is required to appear in at least 3 generated rules.

![Definition of a first preferred condition](tutorials/images/regression/030_first_preferred_condition.png)

## Configuration of user-driven induction

The complete configuration used in this example of user-driven rule induction is:
  * First preferred condition: the preferred condition PD ≥ 0.50, which is required to appear in at least 3 generated rules;
  * Second preferred condition: the preferred conditions PD ≥ 0.50 AND MM116 < 1.00, which is required to appear in at least 5 generated rules;
  * The forbidden attribute DMM116.
 
![Configuration of user-driven induction](tutorials/images/regression/032_user-driven_configuration.png)

## The resulting ruleset

The generated `user_driven_ruleset` consists of 8 rules containing a total of 23 conditions.

Detailed information about the generated model is available in the `Details` tab. This tab includes, among other things, the parameters used during rule generation, the prediction configuration, and the expert knowledge incorporated into the rule induction process.

![Details of the user-driven ruleset](tutorials/images/regression/033_details.png)

![User-driven configuration information](tutorials/images/regression/034_rule_induction.png)

# Comparison of all rulesets

The project now contains three rulesets generated from the same training dataset, each created using a different model generation approach.

To compare all rulesets simultaneously, use the `Compare` option available from the context menu of the `Rulesets` section within the `methane-train` dataset.

![Compare rulesets option](tutorials/images/regression/035_compare.png)

The comparison feature allows all generated rulesets to be evaluated and analyzed in a single place.

![Comparison of rulesets](tutorials/images/regression/036_comparison_of_rulesets_part1.png)

The results on the test dataset indicate that `user_driven_ruleset` achieves the best predictive performance among all compared models. It obtained the lowest MAE and MAPE values (both equal to 0.07), the lowest RMSE (0.10), and the highest $R^2$ score (0.65).

As in the classification tutorial, each row can be expanded to display detailed quality metrics and the generation parameters of the corresponding ruleset.

![Details in the comparison of rulesets](tutorials/images/regression/037_comparison_of_rulesets_part2.png)

# Summary

This case study presented the complete process of building and evaluating a regression model in RuleMiner. The workflow included data import and exploration, the use of pre-prepared training and test datasets, rule generation using three different approaches, and the evaluation and comparison of the resulting models.

Among the evaluated approaches, the `user_driven_ruleset` achieved the best overall performance on the test dataset. This result suggests that incorporating expert knowledge into the rule generation process can improve predictive performance and lead to more accurate regression models.

All stages of the analysis, including the rule generation parameters, the expert knowledge used, and the model quality metrics, are stored within the project. As a result, the entire process remains transparent, reproducible, and available for further analysis or export.

Further functionalities, such as [report generation](16-Report-generation), [saving](12-Saving-the-ruleset), [importing rulesets](13-Import-ruleset), and [prediction for a new dataset without a decision attribute](15-Prediction-for-a-new-dataset-without-a-decision-attribute), are described in the corresponding chapters of the user manual. See also the [classification tutorial](Classification-tutorial) for a more detailed walkthrough of classification data and the [tutorial for survival analysis](Survival-tutorial).