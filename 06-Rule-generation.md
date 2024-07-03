## Rule generation

One of the main functionalities of the application is the ability to generate rules based on a dataset. To do this, right-click on the dataset for which you want to generate rules and then select "Generate a ruleset".

![Generate a ruleset option.](https://github.com/ruleminer/ruleminer/assets/18016634/bfdb9921-4c77-4623-b5ad-193b952f96b0)

After clicking this option, a window will be displayed:

![Generate new rules for the set window.](https://github.com/ruleminer/ruleminer/assets/18016634/f845d7ea-5428-4fbf-88a8-68fde16a061f)

In the menu on the left, the user has two options for generating a set of rules:

  - RuleKit - When this option is selected, rules will be generated
    automatically using the RuleKit algorithm.

  - Manually - When you select this option, you can create a ruleset
    yourself. You can do this by creating more rules using the editor,
    or you can select rules from existing rulesets that match the
    dataset in question.

The following steps describe how to generate a set of rules with an algorithm and manually.

### Generating rules using an algorithm

#### Naming a set of rules

The first step in generating rules using the algorithm is to specify the name of the generated ruleset. The default name is *dataset-name_date_hour*.

![Example of a name of a ruleset.](https://github.com/ruleminer/ruleminer/assets/18016634/829fb0d9-9da2-42f4-a0fa-1e2ee23f55aa)

#### Selection of algorithm parameters

In the next step, the parameters of the algorithm are selected. You can use a questionnaire, and based on the answers, the application itself will select the appropriate parameters:

![First step of a questionnaire for ruleset generation.](https://github.com/ruleminer/ruleminer/assets/18016634/a83b50c4-7871-4659-b8f1-24f173defc3f)

![Second step of a questionnaire for ruleset generation.](https://github.com/ruleminer/ruleminer/assets/18016634/831bcaf2-96e8-48cb-bbe2-19e0142dfdf4)

![Third step of a questionnaire for ruleset generation.](https://github.com/ruleminer/ruleminer/assets/18016634/a9f6fc77-b662-4399-99c1-ca0e6055c0e5)

![Fourth step of a questionnaire for ruleset generation.](https://github.com/ruleminer/ruleminer/assets/18016634/95b708d9-b668-4a4b-a0fa-a2bb1352c467)


The parameters of the algorithm are automatically selected based on the answers provided in the survey. If the user does not complete the survey, but initiates rule generation by clicking the Generate button, the default answers will be sent.

A more advanced user can choose the parameters himself using Advanced option.

![Selection of a configuration type.](https://github.com/ruleminer/ruleminer/assets/18016634/36f696f1-2e6d-43ae-a29e-10689e6a9cf0)

![Window of a configuration for advanced ruleset generation.](https://github.com/ruleminer/ruleminer/assets/18016634/acce3516-d04f-4ff0-9e4a-0b3684f7a533)

#### Introducing user knowledge

Sometimes a user working with the system already has some knowledge of the data, such as a doctor on what symptoms cause a disease. In the "User-driven rule induction" section, the user has the option of
inputting their knowledge. In this tutorial, this will be demonstrated using the Titanic dataset:

![Exemplary dataset.](./images/media/image48.png)

This collection contains the following columns:

  - Pclass - determines what class the person was traveling in,
    available values: 1st, 2nd, 3rd, crew

  - Age - specifies the age of the person, available values: adult,
    child

  - Sex - determines the sex of the person, available values: male,
    female

  - Class - decision attribute that determines whether a person survived
    the Titanic disaster, available values: yes, no

On the user's knowledge input view, the user has the following options available:

![User-driven rule induction window.](https://github.com/ruleminer/ruleminer/assets/18016634/65c5d296-7a19-4c4d-a918-91478e60fe98)

  - **User-defined rules** - User-specified rules that describe the dataset.

  - **User forbidden conditions** - Conditions not allowed; these conditions can not appear on the rule premises.

  - **User preferred condition** - Conditions the user indicates as important. The conditions should be included in the rule premise in the first place.

  - **User forbidden attributes** - Attributes deemed by the user to be forbidden. The generated rules cannot include conditions built based on these attributes.

  - **User preferred attributes** - Attributes indicated by the user as important. The elementary conditions of the generated rules should primarily be built based on these attributes.

  - **The maximum number of conditions built based on preferred attributes (per rule)** - The maximum number of conditions built based on preferred attributes (per rule). 0 indicates no restriction.

  - **The maximum number of preferred conditions per rule** - The maximum number of preferred conditions in a rule. 0 indicates no restrictions.

  - **Induce rules for the remaining classes (pertains to classification)** - Boolean variable indicating whether automatic induction should be performed for classes for which no user's knowledge has been defined (classification only).

  - **Add conditions to the existing rules** - Enabling this option will allow the existing rules to be expanded with new elementary conditions.

  - **Add preferred conditions to the existing rules** - Enabling this option will allow the existing rules to be expanded with conditions and attributes preferred by the user.

  - **Allow the induction of new rules in a fully automatic manner** - Boolean variable indicating whether new rules should be generated in a fully automatic manner without using user preference information.

  - **Allow induction of new rules that contain preferred conditions or are based on preferred attributes** - Boolean variable indicating whether new rules should be induced with the use of preferred conditions and attributes.

Let's assume theoretically that the user knows that women survived the crash. The user also guesses that the greatest impact on survival was that the person was traveling first class. On the other hand, the user wouldn't want the algorithm to take into account the age of the traveler in case the person didn't survive the crash because the user doesn't think it's relevant. In addition to their knowledge, the user would also like the algorithm to generate rules that they think best describe the dataset, and they would like the algorithm to be able to extend the user's rules with new conditions, such as those women who traveled first and second class survived, but those traveling third class did not (this will be new knowledge to the user, since to his knowledge all women survived the crash). He would also like the algorithm to generate rules for survivors and fatalities. The user's knowledge input could thus look like the following:

1\. "The user knows that women lived through the disaster".

The user enters this rule as a User Rule:

![Add user-defined rules option.](https://github.com/ruleminer/ruleminer/assets/18016634/633a4132-f62d-4246-ac0d-6892e7565dbb)

![Window for defining a new rule by the user.](https://github.com/ruleminer/ruleminer/assets/18016634/84ac1c1c-7d53-4845-a697-8ae34269bf2e)


The "Let the algorithm refine the values" option applies to numeric conditions and indicates
whether the algorithm can change the range of values in the condition.

In the table on the right, the user can see how many people who meet a given rule (p) belong to each class in relation to the entire dataset (P). Here, we can already see that 344 women survived and 126 did not. So it is worthwhile for the algorithm to make this rule more precise by adding more conditions (enable **Automatic rule extension**).

Added rule:

![User-defined rule.](https://github.com/ruleminer/ruleminer/assets/18016634/cc23be79-b4b1-4a13-b5bb-46096f311154)

2\. "The user also guesses that the biggest impact on the experience was that the person was traveling first class."

In the case of such knowledge, the user can enter a preferred condition, i.e. one that will be checked and entered into the ruleset first:

![Specify a preferred condition window.](https://github.com/ruleminer/ruleminer/assets/18016634/8c0f05ac-4069-4c8d-96a4-1f7a00c659db)

In the "In each rule" field, you can enter a number that specifies the maximum number of times the preferred condition can appear in the rules. This only affects the results if the user enables the "Extend rules with preferred conditions" option. Note that this is the maximum number, so for example, if the user enters 5 in this field and 4 rules are generated, the condition will appear in 4 rules. If the user does not know what maximum restriction to enter, he can enter nothing. Then, there will be no upper limit, and the conditions concerned will appear in each rule.

![User preferred conditions.](https://github.com/ruleminer/ruleminer/assets/18016634/fdf1b999-8868-4507-89be-58dc6254098e)

3\. " On the other hand, the user wouldn't want the algorithm to take into account the age of the traveler in case the person didn't survive the crash"

In the case of such knowledge, the user can enter a forbidden attribute, that is, an attribute that will not be taken into account when generating rules:

![Window for selecting the class for forbidden attributes.](https://github.com/ruleminer/ruleminer/assets/18016634/b6bf856e-d9a7-471d-acbc-6a5ec2492077)

4\. "In addition to their knowledge, the user would also like the algorithm to generate rules that they think best describe the dataset, and they would like the algorithm to be able to extend the user's rules with new conditions, such as those women who traveled first and second class survived, but those traveling third class did not (this will be new knowledge to the user, since to his knowledge all women survived the crash). He would also like the algorithm to generate rules for survivors
and fatalities."

To meet these requirements, the user should enable the following options:

![Options for user-driven rule induction.](https://github.com/ruleminer/ruleminer/assets/18016634/c2291851-f9e7-4ef4-8c3a-6bc4138977ea)

Below is a description of what the options mean:

  - **Induce rules for the remaining classes (pertains to classification)** - Boolean variable indicating whether automatic induction should be performed for classes for which no user's knowledge has been defined (classification only).

  - **Add conditions to the existing rules** - Enabling this option will allow the existing rules to be expanded with new elementary conditions.

  - **Add preferred conditions to the existing rules** -  Enabling this option will allow the existing rules to be expanded with conditions and attributes preferred by the user.

  - **Allow the induction of new rules in a fully automatic manner** - Boolean variable indicating whether new rules should be generated in a fully automatic manner without using user preference information.

  - **Allow induction of new rules that contain preferred conditions or are based on preferred attributes** - Boolean variable indicating whether new rules should be induced with the use of preferred conditions and attributes.

#### Selection of attributes to be omitted

![Selection of attributes to be omitted.](https://github.com/ruleminer/ruleminer/assets/18016634/89c5311d-1279-40af-9e97-7326b7604c59)

In this section, it is possible to select attributes that should not be considered at all. The user may not enter their knowledge in the "User-driven rule induction" section, but they know that it does not make sense to take, for example, the user ID for further analysis. They can also run the same algorithm several times, excluding different attributes, and see what effect this has on the results.

#### k-fold cross-validation

![K-fold cross-validation option.](https://github.com/ruleminer/ruleminer/assets/18016634/5c7a3e2a-6490-4c35-bd87-ca699082affc)

Cross-validation is a statistical technique used in model analysis that involves dividing a dataset into smaller subsets and then running a series of tests, in which some of the data is used to train the model and the rest to test it. This makes it possible to assess how well a model will generalize on a previously unknown dataset, which can help the user choose the best model and avoid the problem of over-fitting. "k" indicates how many subsets the dataset should be divided into. The more subsets, the longer the process will take. You will be able to see the results of this process when completed on the "Prediction summary" tab.

#### Rule generation

After completing the sections listed above, the user can click the "Generate" button. When pressed, the current view will be closed. Active rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the application:

!["Processes" button.](./images/media/image63.png)

![List of active processes.](./images/media/image64.png)

If the Generate button is inactive or nothing happens, when you click it, check that you have named the ruleset and accepted the answers in the survey.

### Manual ruleset creation

After selecting this option, you can create a ruleset yourself. You can do this by creating more rules using the editor, or you can select rules from existing rulesets that fit your dataset.

![Selection of manual rules creation.](./images/media/image65.png)

#### Manual rule creation

After clicking the "Add rule" button, an editor will be displayed where you can create a rule:

![Window for manual rule creation.](https://github.com/ruleminer/ruleminer/assets/18016634/4db32248-c67c-43e1-b89f-8f4522b5fbb4)

In the table to the right, the user can see how many people who meet a given rule (p) belong to each class in relation to the entire dataset (P). Here, you can see that 141 women who traveled first class survived, while 4 did not. For a detailed description of rulemaking, see [chapter 8](08-Editing-the-ruleset).

After clicking the "Add rule" button, the rule will be added to the table:

![View of a new rule added manually.](./images/media/image68.png)

#### Adding rules from an existing ruleset

You can also select rules from an existing ruleset (which matches the dataset, that is, consists of the same attributes). To do this, press the "Select rules from existing ruleset" button. After pressing it, a tree will appear from which you can select the ruleset you are interested in:

![Tree view of rulesets.](./images/media/image68.png)

And then, after selecting a set of rules, select the rules of interest from it:

![Selection of rules from a ruleset.](https://github.com/ruleminer/ruleminer/assets/18016634/a4b217c4-3fa5-4b72-b366-083cfa892962)

After clicking "Accept", these rules will be added to the table.

![View of added rules to a ruleset.](https://github.com/ruleminer/ruleminer/assets/18016634/998f5f51-6b56-4852-b08a-75db29e3118c)

If a ruleset is selected that is linked to a different dataset than the one for which the creation of a new ruleset is taking place, it will be possible to select on which dataset the displayed metrics describing the rules should be counted:

![The selection of a dataset for displayed metrics.](https://github.com/ruleminer/ruleminer/assets/18016634/1c9b4eff-3f58-4376-a31f-0444e062b93e)

Thanks to this functionality, the user will be able to choose the best rules generated on a given set (Original dataset) or those that will be the best on the set for which the new ruleset is being created (Currently selected dataset).

#### Rule generation

After completing the sections listed above, the user can click the "Generate" button. When pressed, the current view will be closed. Active rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the application:

!["Processes" button.](./images/media/image63.png)

![List of active processes.](./images/media/image64.png)

If the Generate button is inactive or nothing happens when you click it, check that you have named the ruleset and accepted the answers in the survey.

### Tracking the progress of ruleset generation

Generating rules is a complex process. Depending on the size of the dataset and the parameters set, generation can take from a few seconds to several hours. To ensure the user does not have to wait several hours for results in a pessimistic scenario, an option to track the progress of ruleset generation and the ability to interrupt generation while retaining the rules generated so far has been added.  

After starting the rule generation process (described in the [*Generating rules using an algorithm*](06-Rule-generation#generating-rules-using-an-algorithm) section), a new task will appear in the Processes tab:

![List of active processes.](https://github.com/ruleminer/ruleminer/assets/18016634/66eec63a-1e13-49e4-8d49-12757dae6849)

By clicking on a task line, you can expand it and see the details:

![List of active processes.](https://github.com/ruleminer/ruleminer/assets/18016634/86a8ab2e-7d00-4728-9c62-0d8d5b934a24)

In the first phase of the task, the dataset is loaded and processed. Therefore, there is no information about rule generation yet. When generation starts, an additional section will appear in the task details (this section will show after refreshing the view - after the time displayed on the timer expires or after manually refreshing the button in the upper right corner of the section):

![Additional information about the rule generation process.](https://github.com/ruleminer/ruleminer/assets/18016634/8c16e21a-a9dd-40ad-a27b-cd3a5eb728cc)

In this section, information about the number of rules generated so far, the number of uncovered examples, and the total number of examples in the dataset is displayed. This information is not updated in real-time but at a set interval. This functionality is intended for sets that generate over a longer period, so it was decided that real-time updates are not necessary. By analyzing this data, the user can see that X rules have been generated, covering X percent of the dataset. They may then decide that such a set is satisfactory and no longer want to wait for the results. They can then click the Stop button, and the generation will be interrupted while retaining the rules generated so far. After clicking the Stop button, the task status will change to "stopping":

!["Stopping" task status.](https://github.com/ruleminer/ruleminer/assets/18016634/629fa4b5-8de9-4e18-9b14-54d61c0c93e7)

During the stopping process, all necessary metrics will be recalculated for the generated ruleset and saved to the database. Therefore, stopping may take a moment. When the stopping process is complete, the task will move to the List of completed processes with the status "stopped":

!["Stopped" task status.](https://github.com/ruleminer/ruleminer/assets/18016634/33beeb6f-560a-4e9f-8811-9b717a750d8f)
