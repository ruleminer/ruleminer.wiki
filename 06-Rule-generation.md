## Rule generation

One of the main functionalities of the application is the ability to
generate rules based on a dataset. To do this, right-click on the
dataset for which you want to generate rules, and then select "Generate
a rule set".

![06_generate_ruleset_option](https://github.com/ruleminer/ruleminer/assets/18016634/7f0d6ec1-a8b1-4b53-9b69-9a669a363035)

After clicking this option, a window will be displayed:

![06_generate_ruleset_window](https://github.com/ruleminer/ruleminer/assets/18016634/8bcc012d-2376-4771-a3ec-d6e47ce10881)

In the menu on the left, the user has two options for generating a set
of rules:

  - RuleKit - When this option is selected, rules will be generated
    automatically using the RuleKit algorithm.

  - Manually - When you select this option, you can create a rule set
    yourself. You can do this by creating more rules using the editor,
    or you can select rules from existing rule sets that match the
    dataset in question.

The following steps describe how to generate a set of rules with an
algorithm and manually.

### Generating rules using an algorithm

#### Naming a set of rules

In order to generate rules using the algorithm, the first step is to
specify the name that the generated rule set will bear. The default name
is: *dataset-name\_date\_hour.*![](./images/media/image34.png)

#### Selection of algorithm parameters

In the next step, the parameters of the algorithm are selected. You can
use a questionnaire and, based on the answers, the application itself
will select the appropriate parameters:

![06_04](https://github.com/ruleminer/ruleminer/assets/18016634/a83b50c4-7871-4659-b8f1-24f173defc3f)

![06_05](https://github.com/ruleminer/ruleminer/assets/18016634/831bcaf2-96e8-48cb-bbe2-19e0142dfdf4)

![06_06](https://github.com/ruleminer/ruleminer/assets/18016634/a9f6fc77-b662-4399-99c1-ca0e6055c0e5)

![06_07](https://github.com/ruleminer/ruleminer/assets/18016634/95b708d9-b668-4a4b-a0fa-a2bb1352c467)


The parameters of the algorithm are automatically selected based on the
answers provided in the survey. If the user does not complete the
survey, but initiates rule generation by clicking the Generate button,
the default answers will be sent.

A more advanced user can choose the parameters himself using Advanced
option

![06_08](https://github.com/ruleminer/ruleminer/assets/18016634/36f696f1-2e6d-43ae-a29e-10689e6a9cf0)

![06_09](https://github.com/ruleminer/ruleminer/assets/18016634/e01f683d-32c2-48c7-9488-bace6636087a)

#### Introducing user knowledge

Sometimes a user working with the system already has some knowledge of
the data, such as a doctor on what symptoms cause a disease. In the
"User driven rule induction" section, the user has the option of
inputting their knowledge. In this tutorial, this will be demonstrated
using the titanic collection:

![Obraz zawierający tekst, numer, zrzut ekranu, Równolegle Opis
wygenerowany automatycznie](./images/media/image48.png)

This collection contains the following columns:

  - Pclass - determines what class the person was travelling in,
    available values: 1st, 2nd, 3rd, crew

  - Age - specifies the age of the person, available values: adult,
    child

  - Sex - determines the sex of the person, available values: male,
    female

  - Class - decision attribute that determines whether a person survived
    the Titanic disaster, available values: yes, no

On the user's knowledge input view, the user has the following options
available:

![06_10](https://github.com/ruleminer/ruleminer/assets/18016634/d22ba654-18c8-4ce1-9d95-0a0fe818c955)

  - **User rules** - User-specified rules that describe the dataset.

  - **User forbidden conditions** - Conditions deemed by the user not
    permitted to apply.

  - **User preferred condition** - Conditions indicated by the user as
    relevant.

  - **User forbidden attributes** - Attributes deemed by the user not
    allowed to be used.

  - **User preferred attributes** - Attributes considered important by
    the user.

  - **Preferred number of attributes per rule** - The maximum number of
    preferred attributes in a rule. 0 means no restriction.

  - **Preferred number of conditions per rule** - The maximum number of
    preferred conditions in a rule. 0 means no restrictions.

  - **Consider other classes** - Boolean variable indicating whether
    rule induction should also be performed for classes for which user
    knowledge has not been defined (for which the user has not defined
    his own rules).

  - **Automatic rule extension** - Boolean variable indicating whether
    the initial rules should be extended using automatically generated
    conditions and features.

  - **Rule extension with preferred conditions** - Boolean variable
    indicating whether the initial rules should be extended using the
    user's preferred conditions and features.

  - **Generating rules using automatically generated conditions** -
    Boolean variable indicating whether new rules should be introduced
    (induced) using automatically selected conditions and features.

  - **Generating new rules with preferred conditions** - Boolean
    variable indicating whether new rules should be introduced (induced)
    using the user's preferred conditions and features.

Let's assume theoretically that the user knows that women survived the
crash. The user also guesses that the greatest impact on survival was
that the person was travelling first class. On the other hand, the user
wouldn't want the algorithm to take into account the age of the
traveller in case the person didn't survive the crash, because the user
doesn't think it's relevant. In addition to their knowledge, the user
would also like the algorithm to generate rules that they think best
describe the dataset, and they would like the algorithm to be able to
extend the user's rules with new conditions, such as that women who
travelled first and second class survived, but those travelling third
class did not (this will be new knowledge to the user, since to his
knowledge all women survived the crash). He would also like the
algorithm to generate rules for survivors and fatalities. The user's
knowledge input could thus look like the following:

1\. "The user knows that women lived through the disaster".

The user enters this rule as a User Rule:

![Obraz zawierający tekst, Czcionka, zrzut ekranu, biały Opis
wygenerowany automatycznie](./images/media/image51.png)

The "Do you specify?" option applies to numeric conditions and indicates
whether the algorithm can change the range of values in the condition.

In the table on the right, the user can see how many people who meet a
given rule (p) belong to each class in relation to the entire data set
(P). Here we can already see that 344 women survived and 126 did not. So
it is worthwhile for the algorithm to make this rule more precise by
adding more conditions (enable **Automatic rule extension**).

Added rule:

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image54.png)

2\. "The user also guesses that the biggest impact on the experience was
that the person was travelling first class."

In the case of such knowledge, the user can enter a preferred condition,
i.e. one that will be checked and entered into the ruleset first:

![06_11](https://github.com/ruleminer/ruleminer/assets/18016634/abd48ece-f3e9-4c93-8d16-32767199f061)

In the "In each rule" field, you can enter a number that specifies the
maximum number of times the preferred condition can appear in the rules.
This only affects the results if the user enables the "Extend rules with
preferred conditions" option. Note that this is the maximum number, so
for example, if the user enters 5 in this field and 4 rules are
generated, the condition will appear in 4 rules. If the user does not
know what maximum restriction to enter, he can enter nothing. Then there
will be no upper limit and the condition concerned will appear in each
rule.

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image57.png)

3\. " On the other hand, the user wouldn't want the algorithm to take
into account the age of the traveller in case the person didn't survive
the crash "

In the case of such knowledge, the user can enter a forbidden attribute,
that is, an attribute that will not be taken into account when
generating rules: 

![Obraz zawierający tekst, zrzut ekranu,
oprogramowanie, multimedia Opis wygenerowany
automatycznie](./images/media/image58.png)

4\. "In addition to their knowledge, the user would also like the
algorithm to generate rules that they think best describe the dataset,
and they would like the algorithm to be able to extend the user's rules
with new conditions, such as that women who travelled first and second
class survived, but those travelling third class did not (this will be
new knowledge to the user, since to his knowledge all women survived the
crash). He would also like the algorithm to generate rules for survivors
and fatalities. "

To meet these requirements, the user should enable the following
options:

![Obraz zawierający tekst, zrzut ekranu Opis wygenerowany
automatycznie](./images/media/image59.png)

Below is a description of what the options mean:

  - **Consider other classes** - indicates whether rule induction should
    also be performed for classes for which user knowledge has not been
    defined (for which the user has not defined his own rules). The
    parameter is available only in the case of classification.

  - **Automatic rule extension** - indicates whether the initial rules
    (entered by the user) should be extended using conditions and
    features automatically generated by the algorithm.

  - **Rule extension with preferred conditions** - indicating whether
    the initial rules (entered by the user) should be extended using the
    preferred conditions and features entered by the user.

  - **Generating rules using automatically generated conditions** -
    indicates whether new rules should be generated (induced) using
    automatically selected conditions and features, or only using
    conditions and features specified by the user.

  - **Generating new rules with preferred conditions** - indicating
    whether new rules should be generated (induced) using the user's
    preferred conditions and features, or only using conditions and
    features automatically generated by the algorithm.

#### Selection of attributes to be omitted

![06_12](https://github.com/ruleminer/ruleminer/assets/18016634/2ba826e0-64dd-45c9-8cd3-01ba2c4070ec)

In this section, it is possible to select attributes, that should not be
considered at all. The user may not enter their knowledge in the
"User-driven rule induction" section, but they know that it does not
make sense to take, for example, the user ID for further analysis. They
can also run the same algorithm several times, excluding different
attributes, and see what effect this has on the results.

#### k-fold cross-validation

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image62.png)

Cross-validation, is a statistical technique used in model analysis that
involves dividing a dataset into smaller subsets and then running a
series of tests, in which some of the data is used to train the model
and the rest to test it. This makes it possible to assess how well a
model will generalize on a previously unknown dataset, which can help
the user choose the best model and avoid the problem of over-fitting.
"k" indicates how many subsets the dataset should be divided into. The
more subsets, the longer the process will take. You will be able to see
the results of this process when completed on the "Prediction summary"
tab.

#### Rule generation

After completing the sections listed above, the user can click the
"Generate" button. When pressed, the current view will be closed. Active
rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the
application:

![Obraz zawierający tekst, zrzut ekranu, Czcionka, Grafika Opis
wygenerowany automatycznie](./images/media/image63.png)

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, numer Opis
wygenerowany automatycznie](./images/media/image64.png)

If the Generate button is inactive or nothing happens, when you click
it, check that you have named the ruleset and accepted the answers in
the survey.

### Manual rule set creation

After selecting this option, you can create a rule set yourself. You can
do this by creating more rules using the editor, or you can select rules
from existing rule sets that fit your dataset.

![Obraz zawierający tekst, linia, zrzut ekranu Opis wygenerowany
automatycznie](./images/media/image65.png)

#### Manual rule creation

After clicking the "Add rule" button, an editor will be displayed where
you can create a rule:

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, wyświetlacz
Opis wygenerowany automatycznie](./images/media/image66.png)

In the table to the right, the user can see how many people, who meet a
given rule (p) belong to each class in relation to the entire data set
(P). Here you can see that 141 women who travelled first class survived,
while 4 did not. For a detailed description of rule making, see [chapter 8](08-Editing-the-rule-set).

After clicking the "Add rule" button, the rule will be added to the
table:

![Obraz zawierający tekst, zrzut ekranu, linia, Czcionka Opis
wygenerowany automatycznie](./images/media/image67.png)

#### Adding rules from an existing rule set

You can also select rules from an existing rule set (which matches the
dataset, that is, consists of the same attributes). To do this, press
the "Select rules from existing rule set" button. After pressing it, a
tree will appear from which you can select the rule set you are
interested in:

![Obraz zawierający tekst, zrzut ekranu, Prostokąt Opis wygenerowany
automatycznie](./images/media/image68.png)

And then, after selecting a set of rules, select the rules of interest
from it:

![Obraz zawierający tekst, zrzut ekranu, numer, wyświetlacz Opis
wygenerowany automatycznie](./images/media/image69.png)

After clicking "Apply" these rules will be added to the table.

![Obraz zawierający tekst, linia, zrzut ekranu, numer Opis wygenerowany
automatycznie](./images/media/image70.png)

#### Rule generation

After completing the sections listed above, the user can click the
"Generate" button. When pressed, the current view will be closed. Active
rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the
application:

![Obraz zawierający tekst, zrzut ekranu, Czcionka, Grafika Opis
wygenerowany automatycznie](./images/media/image63.png)

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, numer Opis
wygenerowany automatycznie](./images/media/image64.png)

If the Generate button is inactive or nothing happens when you click it,
check that you have named the rule set and accepted the answers in the
survey.

