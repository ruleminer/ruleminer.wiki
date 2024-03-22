## Rule generation

One of the main functionalities of the application is the ability to
generate rules based on a dataset. To do this, right-click on the
dataset for which you want to generate rules, and then select "Generate
a rule set".

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie Opis
wygenerowany automatycznie](./images/media/image28.png)

After clicking this option, a window will be displayed:

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, Strona
internetowa Opis wygenerowany automatycznie](./images/media/image29.png)

In the menu on the left, the user has two options for generating a set
of rules:

  - RuleKit - When this option is selected, rules will be generated
    automatically using the RuleKit algorithm.

  - Manually - When you select this option, you can create a rule set
    yourself. You can do this by creating more rules using the editor,
    or you can select rules from existing rule sets that match the data
    set in question

The following steps describe how to generate a set of rules with an
algorithm and manually

### Generating rules using an algorithm

#### Naming a set of rules

In order to generate rules using the algorithm, the first step is to
specify the name that the generated ruleset will bear. The default name
is: name\_set\_data\_data

![](./images/media/image30.png)

#### Selection of algorithm parameters

In the next step, the parameters of the algorithm are selected. You can
use a questionnaire and, based on the answers, the application itself
will select the appropriate parameters:

![Obraz zawierający tekst, zrzut ekranu, linia Opis wygenerowany
automatycznie](./images/media/image31.png)

![Obraz zawierający tekst, zrzut ekranu, linia, Czcionka Opis
wygenerowany automatycznie](./images/media/image32.png)

![Obraz zawierający zrzut ekranu, tekst, linia, Czcionka Opis
wygenerowany automatycznie](./images/media/image33.png) ![Obraz
zawierający tekst, zrzut ekranu, linia, Czcionka Opis wygenerowany
automatycznie](./images/media/image34.png)

Be sure to click the "Accept" button after answering the questions.
Without this it will not be possible to generate rules. After clicking
"Accept", the view will show information about the system's
determination of the parameters with which the rule generation will be
carried out. Only the parameters selected on the basis of the answers
are displayed, the rest of the parameters have default values (you can
see them on the advanced view).

![Obraz zawierający tekst, zrzut ekranu, linia, Czcionka Opis
wygenerowany automatycznie](./images/media/image35.png)

A more advanced user can choose the parameters himself using the switch

![](./images/media/image36.png)

![Obraz zawierający tekst, zrzut ekranu, numer Opis wygenerowany
automatycznie](./images/media/image37.png)

#### Introducing user knowledge

Sometimes a user working with the system already has some knowledge of
the data, such as a doctor on what symptoms cause a disease. In the
"User driven rule induction" section, the user has the option of
inputting their knowledge. In this tutorial, this will be demonstrated
using the titanic collection:

correctly classified by the rule ![Obraz zawierający tekst, numer, zrzut
ekranu, Równolegle Opis wygenerowany
automatycznie](./images/media/image38.png)

This collection contains the following columns:

  - Pclass - determines what class the person was traveling in,
    available values: 1st, 2nd, 3rd, crew

  - Age - specifies the age of the person, available values: adult,
    child

  - Sex - determines the sex of the person, available values: male,
    female

  - Class - decision attribute that determines whether a person survived
    the Titanic disaster, available values: yes, no

On the user's knowledge input view, he has the following options
available:

![](./images/media/image39.png)

  - **User rules** - User-specified rules that describe the data set

  - **User forbidden conditions** - Conditions deemed by the user not
    permitted to apply

  - **User preferred condition** - Conditions indicated by the user as
    relevant

  - **User forbidden attributes** - Attributes deemed by the user not
    allowed to be used

  - **User preferred attributes** - Attributes considered important by
    the user

  - **Preferred number of attributes per** rule - The maximum number of
    preferred attributes in a rule. 0 means no restriction.

  - **Preferred number of conditions per rule** - The maximum number of
    preferred conditions in a rule. 0 means no restrictions.

  - **Consider other classes** - Boolean variable indicating whether
    rule induction should also be performed for classes for which user
    knowledge has not been defined (for which the user has not defined
    his own rules)

  - **Automatic rule extension** - Boolean variable indicating whether
    the initial rules should be extended using automatically generated
    conditions and features

  - **Rule extension with preferred conditions** - Boolean variable
    indicating whether the initial rules should be extended using the
    user's preferred conditions and features

  - **Generating rules using automatically generated conditions** -
    Boolean variable indicating whether new rules should be introduced
    (induced) using automatically selected conditions and features

  - **Generating new rules with preferred conditions** - Boolean
    variable indicating whether new rules should be introduced (induced)
    using the user's preferred conditions and features

Let's assume theoretically that the user knows that women survived the
crash. He also guesses that the greatest impact on survival was that the
person was traveling first class. On the other hand, he wouldn't want
the algorithm to take into account the age of the traveler in case the
person didn't survive the crash, because the user doesn't think it's
relevant. In addition to his knowledge, the user would also like the
algorithm to generate rules that he thinks best describe the set, and he
would like the algorithm to be able to extend the user's rules with new
conditions, such as that women who traveled first and second class
survived, but those traveling third class did not (this will be new
knowledge to the user, since to his knowledge all women survived the
crash). He would also like the algorithm to generate rules for survivors
and fatalities. The user's knowledge input could thus look like the
following:

1\. "The user knows that women lived through the disaster".

So the user enters this rule as a User Rule:

![Obraz zawierający tekst, Czcionka, zrzut ekranu, biały Opis
wygenerowany automatycznie](./images/media/image40.png)

![Obraz zawierający tekst, zrzut ekranu, wyświetlacz, oprogramowanie
Opis wygenerowany automatycznie](./images/media/image41.png)

The "Do you specify?" option applies to numeric conditions and indicates
whether the algorithm can change the range of values in the condition

In the table on the right, the user can see how many people who meet a
given rule (p) belong to each class in relation to the entire data set
(P). Here we can already see that 344 women survived and 126 did not. So
it is worthwhile for the algorithm to make this rule more precise by
adding more conditions (enable **Automatic rule extension**)

Added rule:

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image42.png)

2\. "He also guesses that the biggest impact on the experience was that
the person was traveling first class."

In the case of such knowledge, the user can enter a preferred condition,
i.e. one that will be checked and entered into the rulebook first:

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, Ikona
komputerowa Opis wygenerowany automatycznie](./images/media/image43.png)

In the "In each rule" field, you can enter a number that specifies the
maximum number of times the preferred condition can appear in the rules.
This only affects the results if the user enables the "Extend rules with
preferred conditions" option. Note that this is the maximum number, so
for example, if the user enters 5 in this field and 4 rules are
generated, the condition will appear in 4 rules. If the user does not
know what maximum restriction to enter, he can enter nothing. Then there
will be no upper limit and the condition concerned will appear in each
rule

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image44.png)

3\. "On the other hand, he would not want the algorithm to take into
account the age of the person traveling, in case the person did not
survive the disaster."

In the case of such knowledge, the user can enter a forbidden attribute,
that is, an attribute that will not be taken into account when
generating rules: ![Obraz zawierający tekst, zrzut ekranu,
oprogramowanie, multimedia Opis wygenerowany
automatycznie](./images/media/image45.png)

4\. "In addition to his knowledge, the user would like the algorithm to
also generate rules that he thinks best describe the set, and for the
algorithm to be able to extend the user's rules with new conditions,
such as that women who traveled first and second class survived, but
those traveling third class did not (this will be new knowledge to the
user, because to his knowledge all women survived the crash). He would
also like the algorithm to generate rules for survivors and fatalities.
"

To meet these requirements, the user should enable the following
options:

![Obraz zawierający tekst, zrzut ekranu Opis wygenerowany
automatycznie](./images/media/image46.png)

Below is a description of what the options mean:

  - **Consider other classes** - indicates whether rule generation
    (induction) should also be performed for classes for which user
    knowledge has not been defined (for which the user has not defined
    his own rules). The parameter is available only in the case of
    classification

  - **Automatic rule extension** - indicates whether the initial rules
    (entered by the user) should be extended using conditions and
    features automatically generated by the algorithm

  - **Rule extension with preferred conditions** - indicating whether
    the initial rules (entered by the user) should be extended using the
    preferred conditions and features entered by the user.

  - **Generating rules using automatically generated conditions** -
    indicates whether new rules should be generated (induced) using
    automatically selected conditions and features, or only using
    conditions and features specified by the user

  - **Generating new rules with preferred conditions** - indicating
    whether new rules should be generated (induced) using the user's
    preferred conditions and features, or only using conditions and
    features automatically generated by the algorithm

#### Selection of attributes to be omitted

![Obraz zawierający tekst, zrzut ekranu, numer, Czcionka Opis
wygenerowany automatycznie](./images/media/image47.png)

In this section, it is possible to select attributes that should not be
considered at all. The user may not enter his knowledge in the "User
driven rule induction" section, but he knows that it does not make sense
to take, for example, the user id for further analysis. He can also run
the same algorithm several times excluding different attributes and see
what effect this has on the results

#### k-fold cross-validation

![Obraz zawierający tekst, zrzut ekranu, Czcionka, linia Opis
wygenerowany automatycznie](./images/media/image48.png)

Cross-validation, is a statistical technique used in model analysis that
involves dividing a data set into smaller subsets and then running a
series of tests in which some of the data is used to train the model and
the rest to test it. This makes it possible to assess how well a model
will generalize on a previously unknown data set, which can help the
user choose the best model and avoid the problem of over-fitting. "k"
indicates how many subsets the dataset should be divided into. The more
subsets, the longer the process will take. You will be able to see the
results of this process when completed on the "Prediction summary" tab.

#### Rule generation

After completing the sections listed above, the user can click the
"Generate" button. When pressed, the current view will be closed. Active
rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the
application

![Obraz zawierający tekst, zrzut ekranu, Czcionka, Grafika Opis
wygenerowany automatycznie](./images/media/image49.png)

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, numer Opis
wygenerowany automatycznie](./images/media/image50.png)

If the Generate button is inactive or nothing happens when you click it,
check that you have definitely named the rulebook and accepted the
answers in the survey

### Manual rulebook creation

After selecting this option, you can create a rule set yourself. You can
do this by creating more rules using the editor, or you can select rules
from existing rule sets that fit your dataset

![Obraz zawierający tekst, linia, zrzut ekranu Opis wygenerowany
automatycznie](./images/media/image51.png)

#### Manual rule creation

After clicking the "Add rule" button, an editor will be displayed where
you can create a rule:

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, wyświetlacz
Opis wygenerowany automatycznie](./images/media/image52.png)

In the table to the right, the user can see how many people who meet a
given rule (p) belong to each class in relation to the entire data set
(P). Here you can see that 141 women who traveled first class survived,
while 4 did not. For a detailed description of rule making, see 1.8.1.

After clicking the "Add rule" button, the rule will be added to the
table:

![Obraz zawierający tekst, zrzut ekranu, linia, Czcionka Opis
wygenerowany automatycznie](./images/media/image53.png)

#### Adding rules from an existing rulebook

You can also select rules from an existing ruleset (which matches the
dataset, that is, consists of the same attributes). To do this, press
the "Select rules from existing ruleset" button. After pressing it, a
tree will appear from which you can select the ruleset you are
interested in:

![Obraz zawierający tekst, zrzut ekranu, Prostokąt Opis wygenerowany
automatycznie](./images/media/image54.png)

And then, after selecting a set of rules, select the rules of interest
from it:

![Obraz zawierający tekst, zrzut ekranu, numer, wyświetlacz Opis
wygenerowany automatycznie](./images/media/image55.png)

After clicking "Apply" these rules will be added to the table

![Obraz zawierający tekst, linia, zrzut ekranu, numer Opis wygenerowany
automatycznie](./images/media/image56.png)

#### Rule generation

After completing the sections listed above, the user can click the
"Generate" button. When pressed, the current view will be closed. Active
rule generation processes can be seen on the processes tab, after
clicking the Processes button in the lower left corner of the
application

![Obraz zawierający tekst, zrzut ekranu, Czcionka, Grafika Opis
wygenerowany automatycznie](./images/media/image49.png)

![Obraz zawierający tekst, zrzut ekranu, oprogramowanie, numer Opis
wygenerowany automatycznie](./images/media/image50.png)

If the Generate button is inactive or nothing happens when you click it,
check that you have definitely named the rulebook and accepted the
answers in the survey

