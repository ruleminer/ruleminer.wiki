##  Description of the results obtained

We will present the analysis of the obtained results based on the rules created on the "zoo" set. This set contains information on various species of animals and their diagnostic characteristics, such as whether the animal has fur, whether it produces milk, whether it is a flying animal, whether it has teeth, etc. The goal is to classify animals based on these characteristics. The collection contains a description of 101 animals, which are assigned to 7 categories: mammals, fish, birds, invertebrates, insects, amphibians, and reptiles.

The "zoo" set was divided into two sets: a training set containing about 70% of all examples and a test set containing the remaining examples. A rule model was created based on the training set. 

### Description of the ruleset

The "Rules" section shows all the rules that comprise the rule model. The rules table has different columns depending on the type of analysis (classification, regression, survival).

#### Description of the ruleset - classification

On the "Rules" tab, we can track all the rules created by the system. There are 10 rules generated for this dataset.

![A ruleset for a classification dataset.](./images/media/image218.png)

Next to each rule is information about the precision and coverage of the rule.

**Precision** - refers to the effectiveness of a rule in identifying examples truly belonging to the class the rule points to, relative to all examples the rule assigns to the class. Precision can take values from 0 to 1, where the higher the value, the better the precision of the rule.

The first rule in the above set of rules has a precision of 1. This means that all the examples covered by the rule actually belong to the class "amphibian".

Hypothetically, let's assume that we have a rule that covers 20 examples, i.e., for 20 examples from the set, the premise of the rule is fulfilled, and the given rule for these 20 examples will indicate the class "amphibian". However, it turned out that, in fact, only 15 of these 20 examples actually belong to the "amphibian" class. In that case, the precision of the rule would be 15/20 = 0.75 since we are comparing the number of correctly classified examples to a given class against all the examples that the rule covers.

**Coverage** - determines the ratio of the number of examples correctly classified by the rule to all examples belonging to the class indicated in the conclusion of the rule. Coverage takes values from 0 to 1. The higher the value, the better - it means that the rule correctly classifies a larger number of examples from the class.

Let's look at the second rule in our collection. It points to the class "insect". The coverage of this rule is 0.83. All examples belonging to the class in the training set are 6. The rule "r2" covers 5 examples (that is, for 5 examples, the rule points to the class "insect"), and these 5 examples actually have the class "insect". In this case, the coverage will be calculated as 5/6=0.8(3).

####  Description of the ruleset - regression

For a regression problem, different indicators describing the rule are displayed next to each rule than in the case of classification.

![A ruleset for a regression dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/c3a8f6ca-8be8-4707-935b-5a5e4a874f2b)

In addition to the premise and conclusion of the rule, we get the following information.

**Box-plot** - the plot contains information about the decision values of the examples, which are covered by the rule. This can help you analyze whether the rule covers examples that have very similar decision values or the opposite.

**Support** - means how many examples are covered by the rule, i.e. how many examples meet the conditions in the premise of the rule.

**The p-value** - p-value allows to assess the statistical significance of a rule. A low p-value suggests that the rule is statistically significant, which means that the rule could not have arisen by chance but that there is a true relationship between sets of characteristics.

**RMSE -** The Root Mean Square Error (RMSE) measures the average difference between actual values and those predicted by the rule, with larger RMSE values indicating larger prediction errors. The smaller the value, the better.

**MAE** - the MAE (Mean Absolute Error) measures the average absolute error between the rule's forecast value and the actual target values. The smaller the value, the better.

#### Description of the ruleset - survival analysis

An example of rules for a survival analysis problem can be seen below.

![A ruleset for a survival dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/13ed9d7d-fb09-4818-888f-c3c856eef4cd)

With each premise of the rule, we have the following information:

**Survival curve** – it is a Kaplan-Meier curve. It is a graphical representation of the survival conclusion of the rule, that is, a presentation of the Kaplan-Meier estimator. It is an estimator of the survival function, which determines the probability of surviving longer than a given time *t*. On the X axis of the survival curve is the time *t,* and on the Y axis is the value of the probability of survival.
Survival probability means the probability of non-occurrence of the event defined by survival status.

**Median survival time** - the median survival time for examples covered by the rule is the time for which the survival curve reaches a probability value of 0.5.

**Logrank** - is the log-rank test value determined between the Kaplan-Meier curves for examples covered by the rule and for examples not covered by the rule.

### Predictive ability for rules

The next step in analyzing the results is to check the values in the "Prediction quality for the dataset" field. Here are the values of the prediction quality measures of the created ruleset. The metrics presented are adjusted depending on the type of study - they are different for classification, regression, and survival analysis. The values of the metrics are calculated based on the selected dataset.

![Prediction quality for the dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/4a548623-04e9-4092-938e-c918a7798da5)

#### Predictive ability of rules – metrics for classification

In order to explain some of the indicators used for classification, it is useful to indicate beforehand what the following terms are: TP, TN, FP, FN.

The terms TP, TN, FP and FN are commonly used in the context of evaluating the performance of classifiers in binary and multi-class classification problems. Here are their definitions:

**TP (True Positives)** - True positive cases:

  - In the case of binary classification: TP denotes the number of cases that were correctly classified as positive (true positives), that is, cases that belong to a positive class and were correctly identified as such by the classifier.

  - In the case of multi-class classification: TP means the number of cases that were correctly assigned to the correct positive class (true positives) for the class.

**TN (True Negatives)** - True negative cases:

  - In binary classification: TN denotes the number of cases that were correctly classified as negative (true negatives), that is, cases that do not belong to the positive class and were correctly identified as negative by the classifier.

  - In multi-class classification: TN means the number of cases that were correctly assigned to a negative class (true negatives) for each class.

**FP (False Positives)** - False positive cases:

  - In binary classification: FP denotes the number of cases that were misclassified as positive (false positives), i.e. cases that do not belong to the positive class but were misidentified as positive by the classifier.

  - In multi-class classification: FP denotes the number of cases that were erroneously assigned to a given positive class (false positives) for a given class.

**FN (False Negatives)** - False negative cases:

  - In binary classification: FN denotes the number of cases that were misclassified as negative (false negatives), i.e. cases that belong to the positive class but were misidentified as negative by the classifier.

  - In multi-class classification: FN indicates the number of cases that were erroneously missed and not assigned to the correct positive class (false negatives) for the class.

To sum up:

  - TP is the number of truly positive cases.

  - TN is the number of truly negative cases.

  - FP is the number of false-positive cases.

  - FN is the number of false negative cases.

To illustrate this with an example, we want to identify animals that belong to the class "mammal". If we would like to determine the values of TP, TN, FP, and FN for this class, then:

  - TP would be the number of examples (animals) that are mammals and
    which the model correctly classified into the class of mammals.

  - TN would be the number of animals that are actually not mammals and
    that the model correctly assigned to a class other than "mammal."

  - FP would be the number of examples that do not belong to the class
    "mammal", but the model classified them in this class.

  - FN would be the number of animals that are mammals, but the model
    assigned them erroneously to another class of animals.

The following will describe all the indicators found in the "Capabilities of prediction for dataset" table for the classification problem.

**Balanced Accuracy** - Balanced accuracy in binary and multi-class classification problems is used to deal with unbalanced datasets. Instead of simply averaging the accuracy for all classes, balanced accuracy takes into account the percentage of correctly classified cases for each class. Ultimately, it is the average of these percentages for all classes that allows for a more objective assessment of classifier performance in the presence of unbalanced data. The best value is 1, and the worst is 0.

**Micro F1** - this is a variant of the F1 measure, which is always calculated based on the formula:

$$
F1 = \frac{2 \cdot TP}{2 \cdot TP + FN + FP}
$$

In the case of Micro F1, the value of the F1 measure is calculated globally by counting the total number of true positives (TP), false negatives (FN), and false positives (FP) for all classes. For the "Micro F1" measure, individual classes are not considered, but the F1 measure is calculated on a global level, treating all classes as one. The "Micro F1" value is used when we want to offset the impact of unbalanced classes on the F1 measure result. The "Micro F1" measure achieves the best value equal to 1 and the worst value equal to 0.

**Macro F1** - this is also the value of the F1 measure, which in this case is calculated as the F1 value for each class (label) separately, and then their unweighted arithmetic average is calculated. The "Macro F1" value takes into account the performance of the classifier for each class regardless of the size of that class. This means that each class has the same impact on the calculated F1 value, regardless of the number of instances in the class. The best value of this measure is 1, and the worst is 0.

**Weighted F1** - in this case, the value of the F1 measure is calculated by a weighted arithmetic average of the F1 values for each class. In contrast to "Macro F1", the weights are assigned on the basis of the support for each class, i.e. the number of real examples belonging to each class. This calculation of the F1 measure allows inequalities in class sizes to be taken into account when calculating the overall performance of the classifier. The best value of this measure is 1, and the worst is 0.

**Specificity** - is a measure that determines the ability of a classifier to correctly identify negative cases. In other words, specificity measures the ability of a classifier to avoid FP (false positive) errors by identifying truly negative cases as negative. The best value for this measure is 1, and the worst is 0.
Specificity is calculated as the ratio:

$$
Spec = \frac{\text{TN}}{TN + FP}
$$

**Micro Gmean** - this is a type of **Gmean (geometric mean)** measure, which is calculated as the root of the product of sensitivity for each class. This measure tries to maximize the accuracy for each class while maintaining a balance between these accuracies. For binary classification, the Gmean measure is calculated as the square root of the product of sensitivity and specificity (sensitivity and specificity). However, for multi-class problems, it is the higher degree root of the product of sensitivity for each class. The best value is 1, and the worst is 0.

**Micro Gmean** - calculates the value of the "geometric mean" measure (as described above), but globally by counting the total number of TP, TN, FP, FN. The best value is 1, and the worst value is 0.

**Macro Gmean** - is a type of Gmean measure (geometric mean). The Macro Gmean measure calculates the Gmean measure for each class separately, and the final result is the average of these results.

**Weighted Gmean** - in this case, the Gmean measure is determined separately for each class, and then a weighted average of these results is calculated. The weight is determined by the number of real examples belonging to each class. The best value is 1, and the worst is 0.

**Micro Recall** - this is a type of **Recall** measure, which is calculated based on the formula:

$$
Recall = \frac{\text{TP}}{TP + FN}
$$

It determines the ability of the classifier to identify all positive cases relative to all true positive cases. The higher the recall value, the better the classifier identifies all positive cases. The Micro Recall value is calculated globally by counting the total number of true positives (TP) and false negatives (FN) for all classes. The best value is 1, and the worst is 0.

**Recall macro**- is calculated as the arithmetic average of Recall measures calculated separately for each class. The best value is 1, and the worst value is 0.

**Weighted Recall** - In this case, the Recall measure is determined separately for each class, and then a weighted average of these results is calculated. The weight is determined by the number of real examples belonging to each class. The best value is 1, and the worst is 0.

![Capabilities of prediction for dataset.](https://github.com/ruleminer/ruleminer/assets/18016634/785efa96-b2ff-49ac-af58-f0f225b7bb88)


Based on the results obtained on the "zoo" training set, it can be seen that the obtained rule model has very good quality - all indicators have values above 0.95.

#### Predictive ability of rules – metrics for regression

The following will describe all the indicators found in the "Capabilities of prediction for dataset" table for the regression problem.

**MAE** - The MAE (Mean Absolute Error) measures the average absolute error between forecasted values and actual values.
MAE is calculated as the average of the absolute differences between predicted values ($y_i$) and actual values ($x_i$) for all observations ($n$) in the dataset. It is calculated as:

$$
MAE = \frac{1}{n}\sum_{i = 1}^{n}\left| y_{i} - x_{i} \right|
$$

MAE measures the average of forecast error in original units, which makes it easy to understand and interpret. The smaller the MAE value, the better the fit of the regression model to the data, as this means less skewness between forecasts and actual values.

**R<sup>2</sup>** - The R<sup>2</sup> measure (also called the coefficient of determination) describes how much of the variance in the values predicted by the model can be explained by the independent variables included in the model. This measure gives information about the fit of the model. The best value is 1 and indicates a perfect fit of the model to the data, i.e. that all variance in the target data is explained by the model. R<sup>2</sup> = 0 means that the model does not explain any variance in the target data; that is, the model does no better in predicting the data than the simple average of the target values. An R<sup>2</sup> value less than 0 means that the model is worse than the simple average of the target values. Formally, R<sup>2</sup> is calculated as 1 minus the ratio of the sum of squares of model errors (SSE - Sum of Squares Error) to the sum of squares of differences between the target values and their mean (SST - Total Sum of Squares). This can be represented by the formula:

$$
R^{2} = 1 - \frac{
\displaystyle\sum_{i = 1}^{n}\left( x_{i} - y_{i} \right)^{2}
}
{
\displaystyle\sum_{i = 1}^{n}\left( x_{i} - \overline{x} \right)^{2}
}
$$

where $x_i$ is the actual value of the i-th observation, $y_i$ is the predicted value of the i-th observation, $\overline{x}$ is the mean value of the decision column, and $n$ is the number of observations.

**MAPE** - The MAPE (Mean Absolute Percentage Error) measures the average percentage error between forecasted values and actual target values. MAPE is calculated as the average of the absolute values from the percentage differences between forecasted values ($y_i$) and actual values ($x_i$) for all observations $n$ in a dataset:

$$
MAPE = \frac{1}{n}\sum_{i = 1}^{n}\left| \frac{y_{\text{i }} - x_{i}}{x_{i}} \right| \cdot 100\%
$$

MAPE measures the average percentage error between predicted and actual values, allowing the accuracy of model predictions to be assessed in a way that is easy to understand and interpret. The smaller the MAPE error value, the better. However, it is worth remembering that MAPE has its limitations, and the measure is sensitive to situations in which the actual target values are close to zero. In such cases, the MAPE measure can tend toward infinity which makes it impossible to interpret.

**RMSE** - The Root Mean Squared Error measures the average error between forecasted values and actual target values, expressed in the same units as the target values. RMSE is calculated as the square root of the average of the squares of the differences between the forecast values ($y_i$) and the actual values ($x_i$) for all observations $n$ in the dataset:

$$
RMSE = \sqrt{
\frac{1}{n}\sum_{i = 1}^{n}\left( y_{i} - x_{i} \right)^{2}
}
$$

The smaller the value of the RMSE, the better the fit of the regression model to the data, since this means a smaller deviation between predictions and actual values.

**rMAE** – The Relative Mean Absolute Error metric measures the difference between actual values and those predicted by the model but is more robust to outliers. The value of this indicator can be calculated as:

$$
rMAE = \frac{\frac{1}{n}\sum_{i = 1}^{n}\left| x_{i} - y_{i} \right|}{\overline{x}}
$$

where $n$ is the number of observations in the dataset, $x_i$ is the actual value for the i-th observation, $y_i$ is the predicted value for the i-th observation, $\overline{x}$ is the average value of the actual values in the dataset.

The lower the rMAE value, the better the regression model fits the data, and the difference between the predicted and actual values is smaller compared to the average value of the actual data. This means, that the model has a smaller relative error with respect to the actual values, which suggests a better quality of model fit.

**rRMSE** - The Relative Root Mean Squared Error measure is a modification of the classic Root Mean Squared Error (RMSE) measure, which normalizes the RMSE by the maximum value from the actual target values. It is a useful measure for comparing forecast errors in the context of their range. Formally, rRMSE is calculated as the ratio of RMSE to the difference between the maximum and minimum values in a dataset:

$$
rRMSE = \frac{\text{RMSE}}{x_{\max} - x_{\min}}
$$

Where:

* RMSE is the root mean square error,
* $x_{max}$ is the maximum value in the dataset,
* $x_{min}$ is the minimum value in the dataset.

The lower the rRMSE value, the better the fit of the model to the data, as this means less deviation between predictions and actual values in relation to the variability of the data.

**Maximum error** - determines the maximum prediction error relative to actual values.

#### Predictive ability of rules – metrics for survival analysis

A single indicator, the Integrated Brier Score (IBS), is determined for
the survival analysis problem.

**Integrated Brier Score (IBS)** - is a measure used in survival analysis to assess the quality of a model's survival time prediction. The Integrated Brier Score includes the entire survival curve in the analysis. Unlike the standard Brier Score, which calculates error at time points, the IBS integrates (hence the name "Integrated") error across the entire survival curve, resulting in a more comprehensive measure of prediction quality. The interpretation of IBS is that the lower the value, the better the predictive ability of the model in survival analysis.

### Characteristics of the ruleset

Another part of the analysis of the resulting ruleset may be looking at a table with information on the characteristics of the ruleset.

![Ruleset characteristics.](https://github.com/ruleminer/ruleminer/assets/18016634/f50ceb36-711d-4e9a-b3a6-60558a8e0291)

It provides basic information about the rule model created, but not in terms of its predictive ability, but general characteristics. All indicators will be described below.

**Number of rules** - The number of rules that the created rule-based model consists of. In the event that we had two models with the same prediction performance, but with different numbers of rules, we would consider that the model that consists of fewer rules is better, because it is simpler, easier to interpret and the created rules are likely to be more general for this model.

**Average number of conditions - (per rule)** - describes the average number of conditions that are in the rule. The more conditions in a
rule, the more detailed the rule is and can be more difficult to interpret.

**Average rule precision** - describes the average precision of rules, i.e. the average effectiveness of rules in identifying examples that truly belong to the class the rule points to, relative to all examples that the rule assigns to the class. This parameter takes values from 0
to 1, where 1 is the best value. For detailed information on precision, see section [Description of the ruleset](./10-Description-of-the-results-obtained#description-of-the-rule-set).

**Average rule coverage** - describes the average value of the ratio of the number of examples correctly classified by the rule to all examples belonging to the class indicated in the conclusion of the rule. Coverage takes values from 0 to 1. The higher the value, the better. For detailed information on coverage, see section [Description of the ruleset](./10-Description-of-the-results-obtained#description-of-the-rule-set).

**Rule precision** - refers to the effectiveness of a rule in identifying examples that truly belong to the class the rule points to, relative to all the examples the rule assigns to the class. Precision can take values from 0 to 1, where the higher value means the better precision of the rule.

**Fraction of significant rules** - the ratio of the number of rules statistically significant at the significance level α = 0.05 to the number of all rules. This parameter takes values from 0 to 1. The higher the value, the better, because it means a higher number of significant
rules.

**Fraction of FDR-significant rules** - the ratio of the number of rules statistically significant at the significance level α = 0.05 with FDR (False Discovery Rate) correction to the number of all rules. This parameter takes values from 0 to 1. The higher the value, the better,
because it means a higher number of significant rules.

**Total number of conditions** - the number of all conditions found in the ruleset. The higher the value, the more extensive the rule-base model is.

### Importance of conditions and attributes

The system allows us to track which conditions and attributes are most relevant in a set of rules.

In the context of classification, we get information about which features and conditions are most important in recognizing each decision class. Let's look at the following example.

![Importance of conditions and attributes.](https://github.com/ruleminer/ruleminer/assets/18016634/8a13f075-ffd2-4e8c-8809-630f468c25e4)

In the first table, we have information about which conditions are most important for the correct classification of a class. For example, in the first column, we see the conditions needed to classify an animal as a bird. You can see that the only condition is feathers *= {True}*, that is, the information that the animal has feathers.

In the second table there is information about the most relevant attributes needed for correct classification. For example, in the second column we have information about the attributes relevant to classifying an animal as a fish. For this category, the most relevant attributes are whether the animal has fins and whether it lays eggs.

Next to each attribute and condition we also have information about its importance. The higher the value, the more important condition/attribute is.

For the set "zoo" the values in both tables are the same. However, this is not the case in every instance. Let's look at the importance of the conditions and attributes for a set of rules that classifies whether a Titanic passenger survived the disaster or not.

![Importance of conditions and attributes.](https://github.com/ruleminer/ruleminer/assets/18016634/815619dc-811e-4f5f-b807-2cebcb041c67)

It can be noted that the importance of conditions can take negative values. The importance of attributes, on the other hand, is the sum of the validities of the conditions describing the same attribute. For a detailed description of calculating the validity of features and attributes, see the following documentation:

[https://rulexai.readthedocs.io/en/latest/_static/theoretical_basis_description.pdf](https://rulexai.readthedocs.io/en/latest/_static/theoretical_basis_description.pdf)

In the case of the regression problem and survival analysis, we also have information about the importance of conditions and features, but without class division. An example is shown below:

![Importance of conditions and attributes for regression.](https://github.com/ruleminer/ruleminer/assets/18016634/261d9d70-5663-4b89-b03b-02cd24a60c8d)

The information contained in the "Condition importance" section allows us to better understand which features of the examples and their values are most relevant to the final decision.

### Rule comparison

Often in the course of research we obtain several different versions of models, for example, we run a rule algorithm with different parameter settings. In this case, it is useful to compare the two obtained sets of rules. The "Rule comparison" tab is used for this purpose.

![Rule comparison view.](https://github.com/ruleminer/ruleminer/assets/18016634/736c075a-deb6-4567-a654-1ad4a633604d)

Between the two rules, we can consider semantic and syntactic similarities. The type of comparison can be selected as the first option visible in the settings bar. Next, we can choose whether we want to compare one rule from our main ruleset to selected rules from a second set or whether we want to compare multiple rules from one set to multiple rules from a second set. The last setting is to select a comparison metric. These metrics will be described below.

The evaluation of the semantic similarity of rules 𝑟𝑖, 𝑟𝑗 is based on the information contained in the contingency table. Below is an example of such a contingency table.

<div class="tg-wrap">
  <table style="width: 100%; border-collapse: collapse;">
    <colgroup>
      <col style="width: 20%;">
      <col style="width: 20%;">
      <col style="width: 20%;">
      <col style="width: 20%;">
      <col style="width: 20%;">
    </colgroup>
    <tbody>
      <tr>
        <td style="text-align: center;">&nbsp;</td>
        <td style="text-align: center;">&nbsp;</td>
        <td colspan="2" style="text-align: center;">$r_j$</td>
        <td style="text-align: center;">&nbsp;</td>
      </tr>
      <tr>
        <td style="text-align: center;">&nbsp;</td>
        <td style="text-align: center;">&nbsp;</td>
        <td style="text-align: center;">yes</td>
        <td style="text-align: center;">not</td>
        <td style="text-align: center;">Σ</td>
      </tr>
      <tr>
        <td rowspan="2" style="text-align: center;">$r_i$</td>
        <td style="text-align: center;">yes</td>
        <td style="text-align: center;">a</td>
        <td style="text-align: center;">b</td>
        <td style="text-align: center;">a+b</td>
      </tr>
      <tr>
        <td style="text-align: center;">not</td>
        <td style="text-align: center;">c</td>
        <td style="text-align: center;">d</td>
        <td style="text-align: center;">c+d</td>
      </tr>
      <tr>
        <td style="text-align: center;">&nbsp;</td>
        <td style="text-align: center;">Σ</td>
        <td style="text-align: center;">a+c</td>
        <td style="text-align: center;">b+d</td>
        <td style="text-align: center;">a+b+c+d</td>
      </tr>
    </tbody>
  </table>
</div>


When testing **semantic similarity**, training examples are taken into account, covered by the rules being compared. The meaning of the cells in the contingency table is then as follows: $a$ is the number of examples covered by both rules, $b$ is the number of examples covered by the rule $r_{i}$ and not covered by the rule $r_{j}$, $c$ is the number of examples covered by the rule $r_{j}$ and not covered by the rule  $r_{i}$, finally $d$ is the number of examples not covered by any rule.

In _Tsumoto S., Hirano S.: Visualization of Rules\`s Similarity using_
_Multidimensional Scaling. Proc. of the 3rd IEEE Int. Conference on Data_
_Mining. IEEE, 2003, pp. 339÷346_, Tsumoto suggests using one of seven measures for this purpose. These measures include the Jaccard coefficient, the correlation coefficient and the Kulczynski’s measure. These measures are available for the user to choose from in the application when comparing a set of rules. Below are formulas describing the measures in question.

Jaccard coefficient:

$$
sim_{Jaccard}\left( r_{i}, r_{j} \right) = \frac{a}{a + b + c}
$$

Correlation coefficient:

$$
sim_{Corr}\left( r_{i}, r_{j} \right) = \frac{ad - bc}{\sqrt{\left( a + b \right)\left( c + d \right)\left( a + c \right)\left( b + d \right)}}
$$

Kulczynski’s measure

$$
sim_{Kulcz}\left( r_{i}, r_{j} \right) = \frac{1}{2}\left( \frac{a}{a + b} + \frac{a}{a + c} \right)
$$

The study of **syntactic similarity** involves analyzing the construction of premises. It is calculated based on the formula for a symmetric measure of syntactic similarity of rules. It takes into account to what extent there is overlap in the ranges of conditions built on the basis of the same attribute appearing in the premises of both rules.

Syntactic and semantic similarity takes values from 0 to 1, where a value of 1 means that the rules are identical (in terms of examples covered or in terms of rule construction).

Now let's look at a comparison of rules from two sets of rules that were created on the set "zoo". We want to make a syntactic comparison, that is, the comparison of the similarity of conditions in the premise. We make a comparison of one rule of the form

![Selected rule which will be compared with others.](./images/media/image227.png)

to the selected two rules from the second set of rules.

![Selected rules for comparison.](./images/media/image228.png)

When you select "Calculate similarity," you get similarity results calculated using a symmetric measure of syntactic rule similarity.

![Rule comparison results.](https://github.com/ruleminer/ruleminer/assets/18016634/913e03fc-d16b-4717-bc72-ec03ac881db6)

With the results from this tab, we can compare the similarity of two sets of rules. If we get a high value for semantic comparison, it means that the rules could be used to classify similar examples. If a high value is obtained for the syntactic comparison, it will mean that the rules are similar in terms of structure, i.e., they contain similar attributes, and the values of these attributes cover similar ranges.

### Prediction quality

Once we have a rule-based model, we can check how the model performs in making predictions on the selected set. A typical situation is to train the model on the training set and then verify it on the test set. This is what the "Prediction summary" tab is for.

In the case under consideration, we built a set of rules on the training set separated from the "zoo" set. The other examples formed our test set. In the prediction statistics tab, we pointed to this set as the test dataset.

![Prediction summary view.](https://github.com/ruleminer/ruleminer/assets/18016634/7537758c-4bdf-4369-9fe3-2ad1e032a6a5)


On the left side of the tab we get the results of the prediction statistics for the training set, and on the right side the statistics of the predictions obtained on the test set. The contents of these sections are the same, so we will trace the results obtained to the statistics for the test set.

The first statistical result is the prediction measures calculated on the selected set. For a description of the indicators presented, see
section [Predictive ability for rules](10-Description-of-the-results-obtained#predictive-ability-for-rules).

![Prediction summary metrics.](https://github.com/ruleminer/ruleminer/assets/18016634/23088feb-5941-46ae-9966-b25c12ea7da5)

The first step may be to check whether the results of the measures obtained on the test set differ significantly from the results of the measures obtained on the training set. If, on the training set, we obtained a very high quality of prediction, and on the test set, it is significantly lower, this may indicate overtraining of the model. In the case of the "zoo" set under consideration, on the test set, the Balanced Accuracy measure is 0.74, and on the training set, it is 0.96. This is a noticeable difference that may catch our attention.

Another component of prediction statistics is the confusion matrix. This is a table used in classification problems that shows the number of correct and incorrect classifications for each class. In the confusion matrix, the rows correspond to the actual classes, and the columns correspond to the predicted classes. Each cell (*i*, *j*) of the matrix contains the number of cases that belong to class *i* and have been classified as class *j*. If all the values in the confusion matrix greater than 0 are on the diagonal of the matrix it means that all examples have been classified into the correct class.

The confusion matrix allows a quick assessment of classifier performance by identifying which classes are correctly classified and which classes are more likely to lead to errors. It is an important tool in assessing the quality of a classification model. Below is the confusion matrix for the "zoo" test set.

![Confusion matrix.](https://github.com/ruleminer/ruleminer/assets/18016634/ac7384b0-e7cb-4054-9978-e5efa110251b)


We can see that most of the examples are on the diagonal of the matrix, that is, they were classified correctly. However, we can also see that 3 examples were incorrectly classified as a mammal. This situation occurred for one example from the insect class, one example from the invertebrate class and one example from the reptile class. The matrix helps us locate instances with wrong predictions and see the scale of model mispredictions.

Then, we can analyze the quality of classification for each specific class.

![Selection of a specific class for prediction summary.](./images/media/image233.png)

Below is a classification example for the class "insect". In this section, we treat the problem as if it was a two-class problem: we have examples from the selected class (in our case, the class "insect") and all other examples (the class "other").

![Prediction summary for a specific class.](https://github.com/ruleminer/ruleminer/assets/18016634/9a31308f-c145-4cd7-a6b0-b4973b875de2)

In the first part of this summary, we have a table with the results of the prediction measures. Each of these measures will be described below.

**TP (True Positives)** - True positive cases. In binary classification, TP means the number of cases that have been correctly classified as positive (true positives), that is, cases that belong to a positive class and have been correctly identified as such by the classifier. In a given case, we refer to the selected class as the positive class, in our case the "insect" class. For this class, the TP value specifies the number of examples from the "insect" class that have been classified into the "insect" class.

**FP (False Positives)** - False positive cases. In binary classification, FP stands for the number of cases that have been misclassified as positive (false positives), that is, cases that do not belong to the positive class but have been misidentified as positive by the classifier. In the example under consideration, FP means the number of examples that are not in the "insect" class, which were classified by the model into the "insect" class.

**TN (True Negatives)** - True negative cases. In binary classification, TN means the number of cases that were correctly classified as negative (true negatives), that is, cases that do not belong to the positive class and were correctly identified as negative by the classifier. In the example under consideration, TN means the number of non-insect examples that were not classified by the model into the insect class.

**FN (False Negatives)** - False negative cases. In binary classification, FN stands for the number of cases that have been misclassified as negative (false negatives), i.e., cases that belong to the positive class but have been misidentified as negative by the classifier. In the example under consideration, FN means the number of examples that belong to the "insect" class and that were not classified by the model into the "insect" class.

**Recall** - measures how many true positive cases were correctly identified out of all existing positive cases. It is the proportion of true positive cases divided by the sum of true positive and false negative cases. In short, the recall measure shows the model's ability to detect all existing positive cases. Recall is calculated as the ratio $\frac{TP}{TP + FN}$. It takes values from 0 to 1. The larger the value, the better.

**Specificity** - is a measure that determines the ability of a classifier to correctly identify negative cases. In other words, specificity measures the ability of a classifier to avoid FP (false positive) errors by identifying truly negative cases as negative. The best value of this measure is 1, and the worst is 0. Specificity is calculated as the ratio $\frac{TN}{TN + FP}$.

**F1\_score** - is the harmonic mean between precision and recall. This is particularly useful, when there is a need to balance between precision and recall, which can be important in different contexts, such as when the costs of false positive and false negative errors are different. The F1 measure is calculated based on the formula $2 \cdot \frac{Precision \cdot Recall}{Precision + Recall}$, where Precision is $\frac{TP}{TP + FP}$ and Recall is $\frac{TP}{TP + FN}$. It takes values from 0 to 1. The higher the value, the better.

**Gmean** - also known as geometric mean, is a measure used in evaluating the performance of models in classification tasks, especially for unbalanced data where there is a large difference between the number of positive and negative cases. The formula for G mean can be written as the square root of the product of recall and specificity: 
$Gmean = \sqrt{recall \cdot specificity}$.

It takes values from 0 to 1. The larger the value, the more balanced the model is, meaning that the model is equally effective in identifying both positive and negative cases.

**MCC** - Matthews correlation coefficient is a measure used to evaluate the performance of models in binary classification tasks. It is particularly useful for unbalanced classes, where the number of instances of one class is much greater than the number of instances of the other class. The formula for MCC can be written as:

$$
MCC = \frac{TP \cdot TN - FP \cdot FN}{\sqrt{\left( TP + FP \right)\left( TP + FN \right)\left( TN + FP \right)\left( TN + FN \right)}}
$$

It takes values from -1 to 1. MCC takes into account all elements of the confusion matrix and provides a single value that reflects the quality of the classification. Values close to 1 indicate a perfect match, values close to -1 indicate an inverse match, and values close to 0 indicate no relationship.

**PPV** - Positive Predictive Value, is a measure used in identifying positive cases. PPV measures the ratio of the number of true positive cases (True Positives, TP) to the sum of true positive cases and false positive cases (False Positives, FP). It can be written using the following formula: $$PPV = \frac{TP}{TP + FP}$. When the PPV value is high, it means that most cases the model classifies as positive are actually positive. This value is particularly important in situations where false positives can have serious consequences, such as in medical diagnostics. However, it is worth noting that PPV can be distorted by class imbalance, meaning that when the number of false positive (FP) cases is low compared to the number of true positive (TP) cases, PPV may be overestimated. Therefore, it is recommended that PPV be analyzed in the context of other measures, such as recall and F1 score, to gain a more complete understanding of the performance of the
classification model. It takes values from 0 to 1. The higher the value,
the better.

**NPV** - Negative Predictive Value, is a measure used to evaluate the effectiveness of a model in identifying negative cases. NPV measures the ratio of True Negatives (TN) to the sum of True Negatives and False Negatives (FN). It can be written using the following formula: 
$NPV = \frac{TN}{TN + FN}$. 
When NPV is high, it means that most of the cases that the model classifies as negative are actually negative. NPV is particularly important in situations where erroneous negative results can have serious consequences. As with positive predictive value (PPV), it is worth noting that NPV can be distorted by class imbalance. It takes values from 0 to 1. The higher the value, the better.

**LR\_plus (LR+)** - Likelihood Ratio Positive. A high value of LR+ suggests that the model distinguishes well between positive and negative cases, which translates into the model's effectiveness in correctly classifying positive cases. This ratio can be calculated based on the formula: $\frac{Recall}{1 - Specificity}$. It takes values from 0 to infinity.

**LR\_minus (LR-)** - Likelihood Ratio Negative. LR- is used to evaluate the model's ability to correctly identify negative cases. A lower value of LR- means that the model distinguishes well between negative and positive cases. This indicator can be calculated based on the formula: $\frac{1 - Recall}{Specificity}$. It takes values from 0 to infinity.

**Odd\_ratio (OR)** - in the context of binary classification, is the ratio of the chances for a positive test result to the chances for a negative test result. It is a form of comparison of the ratio between true positive and true negative cases and false positive and false negative cases. It is calculated using the formula

$$
OR = \frac{TP \cdot TN}{FP \cdot FN}
$$

It takes values from 0 to infinity. OR tells us the ratio of the chances of an event occurring in two different groups or test results. OR greater than 1 means increased chances, while OR less than 1 means decreased chances.

**Relative risk (RR)** - the indicator can be calculated based on the formula:

$$
RR = \frac{\left( \frac{TP}{TP + FP} \right)}{\left( \frac{FN}{FN + TN} \right)}
$$

In the case of binary classification models, it specifies the ratio of the proportion of positive cases among all cases that the model has classified as positive to the proportion of false negative cases among all truly positive cases. It takes values from 0 to infinity. RR tells us the ratio of the risk of an event occurring in two groups. An RR greater than 1 indicates an increased risk, while an RR less than 1 indicates a decreased risk.

The above indicators provide an in-depth look at how effective the classification is in the context of a single class.

The second part of the statistics for a specific class contains the confusion matrix for the selected class. As described above, we treat the problem as if it were a two-class problem: we have examples from the selected class (in our case, the "insect" class) and all other examples (the "other" class). We can check how many examples are correctly or incorrectly classified in the selected class "insect".

![Confusion matrix for a specific class.](https://github.com/ruleminer/ruleminer/assets/18016634/d56f003a-5351-45c5-8052-df4e3c7c533b)

For the regression problem, the "Prediction summary" tab also provides information about the quality of the prediction on the selected set.

![Prediction summary for a regression problem.](https://github.com/ruleminer/ruleminer/assets/18016634/0a9a7bf3-a49d-4a2e-938b-9a2aa4542fda)

The table shows the values of measures describing the quality and effectiveness of prediction. For a description of these indicators, see
[Predictive ability of rules – metrics for regression](10-Description-of-the-results-obtained#predictive-ability-of-rules--metrics-for-regression).

For survival analysis, the "Predictive quality" tab gives the Integrated Brier Score (IBS) value calculated on the selected dataset. The description and interpretation of this indicator are given in section [Predictive ability of rules – metrics for survival analysis](10-Description-of-the-results-obtained#predictive-ability-of-rules--metrics-for-survival-analysis).

![Prediction summary for a survival analysis.](https://github.com/ruleminer/ruleminer/assets/18016634/aae7de3c-3457-4c5b-8130-ade4048d350a)

