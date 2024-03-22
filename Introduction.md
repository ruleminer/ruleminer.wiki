## Introduction

RuleMiner is an analytical tool that helps model data using rules. It
easily allows users to create, test and evaluate the effectiveness of
rules, even without programming knowledge. Thanks to RuleMiner's
user-friendly interface, all analysis can be done intuitively. What sets
the solution apart is the ability to create rules based on the user's
unique knowledge and previous knowledge of the problem being analyzed.
Select the rules you are interested in, visualize the obtained
knowledge, make predictions and create reports - all in one place\!

RuleMiner allows three types of analysis to be performed:
classification, regression and survival analysis. In addition to
generating rules, analyzing them and using them to predict new examples,
RuleMiner also allows visualizing the results in the form of extensive
reports.

### Rules

RuleMiner is a system based on rule models. To begin with, we will trace
what a rule is.

A decision rule is a set of conditions that must be met to make a
particular decision. Decision rules can be represented in the form
"if.... then...". The English notation is also often used, i.e. "IF....
THEN..." (literally "if... then..."). For example, in a medical
classification problem, a decision rule could read: "If the patient's
temperature exceeds 38 degrees Celsius and there is a sore throat, then
we diagnose an upper respiratory tract infection." A more formal
notation of such a rule could look as follows:

**IF** *temp \> 38* **AND** *pain\_throat = {Yes}* **THEN** *Infection*

The part of the rule that comes between IF and THEN is called the
***premise***, and the part of the rule that comes after THEN is called
***the conclusion of the rule**.* Thus, we can describe the rule as the
expression "if the premise of the rule is met, then the conclusion of
the rule occurs".

It can be noted that the premise of the rule consists of several
elements. These are ***the elementary conditions***.

An elementary condition is a condition that applies to a specific
characteristic (attribute) of an example. In our case, we have 2
elementary conditions:

  - *"temp \> 38" -* indicates what value the temperature should take.
    Thus, this is a condition for the temperature attribute (feature).

  - *"pain\_throat = {Yes}"* - indicates the condition that the
    "sore\_throat" feature must satisfy. For the rule to occur, a sore
    throat must be present.

Between the elementary conditions there is ***conjunction*** . This
means that all elementary conditions must occur for the rule to be
satisfied, i.e. for it to work for a given observation.

For example, if there will be a patient with a temperature above 38
degrees Celsius, but no sore throat, such a patient according to our
rule will not be diagnosed for upper respiratory tract infection. All
conditions must be met for the rule to work.

***The conclusion of the*** rule can take different forms, depending on
the type of analysis performed. This will be shown when describing the
types of analysis. In our example, the rule in the conclusion has a
specific class to which the patient would be assigned - this would be
the class of people suffering from an upper respiratory tract infection.

In summary, the rule consists of the following:

![](./images/media/image1.png)

When talking about rules, we often use certain formulations. Some of
them will be described below:

  - **The example satisfies the rule** - if we say that the example
    satisfies the rule, or that it satisfies the premise of the rule, it
    means that all the conditions described in the premise of the rule
    occur for the example.

  - **Covering the** rule - when we say that the rule covers the
    selected examples, it means that the given examples (observations)
    meet the conditions in the premise of the rule.

  - **Coverage of the** rule - these are all examples that the rule
    covers, that is, all examples that meet the conditions in the
    premise of the rule.

  - **The rule occurs for an example** - this means that the example
    satisfies the rule, that is, the rule "can work" for such an
    example.

When we have several such rules we usually speak of a rule ***set*** or
***rule model**,* although formally a rule model and rule set can also
consist of a single rule.

### Types of analysis

The RuleMiner application allows for three types of analysis:

  - Classification

  - Regression

  - Survival analysis

#### Classification

Classification is the process of assigning objects to specific
categories based on the characteristics of examples. For example, given
a dataset describing patient test results and a decision class
indicating whether a patient is sick or not, a rule model can learn
which test results indicate a patient's illness. In the case of
classification, the conclusion of the decision rule will indicate the
assignment of the example to the selected category (class).

#### Regression

Regression is a process used to understand how selected variables
(characteristics) affect another variable. It allows building a model to
predict the value of one numerical variable based on other variables. An
example of regression analysis might be to see how the amount of time
spent in physical activity affects blood cholesterol levels. Another
example of a regression-type analysis might be to examine how the
characteristics of an apartment being sold, such as price, location,
year of construction, affect the final selling price of that apartment.
In the case of regression, the rule's conclusion will point to a
specific numerical value.

#### Survival analysis

Survival analysis is used to study the amount of time until a given
event occurs. This method examines how different factors can affect the
probability of survival over a specific time frame. An example of such
an analysis might be to understand how long patients survive after heart
surgery and how various factors, such as age, gender or pre-operative
health status, affect that survival. Survival analysis can be applied
not only to medical data, but also to product reliability analysis,
time-to-event economic studies and others. In the case of survival
analysis, in the conclusion of the rule there is an estimator of the
survival function, most often the Kaplan-Meier estimator. Such a
function tells us how the probability of occurrence of the event under
study changes over time.

### Dataset

A rule model is created based on a set of data. RuleMiner uses data in
tabular form. In the rows of the table we have consecutive observations
(a.k.a. examples or records), while the columns contain attributes,
a.k.a. characteristics or variables. For example, we might have a
dataset with patient information in consecutive rows. The columns, on
the other hand, describe various characteristics of that patient and the
results of his tests.

Among attributes, we distinguish ***conditional attributes***, or
explanatory variables. These can be various characteristics, attributes
or parameters that are available for analysis and from which further
conclusions can be drawn. These attributes may appear in the premise of
the rule and based on their value a value may be inferred in the
conclusion of the rule. For example, a patient's test results
(conditional attributes) indicate whether the patient has a disease.

We also distinguish between target values, which are those in the
conclusion of the rule. In the case of classification and regression, we
talk about ***the decision attribute,** which is the independent
variable*. In a classification problem, it contains information about
the category to which the example belongs (for example, whether the
patient is sick or not). In a regression, the decision attribute
contains a numerical value that specifies the characteristic of interest
(e.g., the selling price of an apartment). In survival analysis, we
distinguish two special attributes, which are independent variables:

  - **Survival status** - Is a binary attribute that determines the
    occurrence of the event under study (e.g., the occurrence of disease
    recurrence). It is assumed that if the event has occurred, the
    survival status is equal to 1. Otherwise, it is equal to 0.

  - **Survival time** - If the observation is among the examples for
    which the studied event did not occur then the survival time
    determines the observation time. Otherwise, it is the elapsed time
    until the event occurred.

