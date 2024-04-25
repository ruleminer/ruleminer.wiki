## Indicators recalculation

An important feature of the system is the ability to recalculate
indicators, i.e. elements describing a set of rules. After the ruleset
is generated and opened, information about it, such as a table
describing the characteristics of the rule set containing the number of
rules or indicators describing the rules, is retrieved from the
database. After the ruleset is edited (as described in [08 Editing the rule set](./08-Editing-the-rule-set)), for
example, by editing a rule by adding a new condition to it, the form of
the rule set changes, so that the indicators will not be up-to-date. In
this case, in places where the values after the change are not valid,
the icon appears:![](./images/media/image211.png) . After pressing it,
the values from the given table are automatically recalculated. You can
also use the button![](./images/media/image212.png) , which will
recalculate all tables. After recalculation, when the results are up to
date, the refresh icons will disappear.

To illustrate this, the following pictures show a situation in which a rule is
removed.

![Obraz zawierający tekst, zrzut ekranu, numer, Czcionka Opis
wygenerowany automatycznie](./images/media/image213.png)

![Obraz zawierający tekst, zrzut ekranu, wyświetlacz, numer Opis
wygenerowany automatycznie](./images/media/image214.png)

After removing the rule, the mentioned icon appears next to the tables.

![Obraz zawierający tekst, zrzut ekranu, numer, Czcionka Opis
wygenerowany automatycznie](./images/media/image215.png)

After clicking on it, the indicators are recalculating in the
corresponding tables.

![Obraz zawierający tekst, zrzut ekranu, numer, Równolegle Opis
wygenerowany automatycznie](./images/media/image216.png)

In this case, you can see that after the recalculation in the table
"Characteristics of the ruleset" the statistic for the Number of rules
changed - it dropped from 13 to 12, which coincides with the fact that
one rule was removed from the rule set.

It is also worth noting that after editing the rule set in the tab next
to its name, an asterisk appeared ![](https://github.com/ruleminer/ruleminer/assets/18016634/ef68a609-e89a-4334-93f1-ec3b8c7596b7). This
means that the rule set has been edited and is not saved (recalculating
the indicators does not cause them to be saved to the database). The
process of saving the rule set is described in [12 Saving the rule set](./12-Saving-the-rule-set).

