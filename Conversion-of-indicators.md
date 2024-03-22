## Conversion of indicators

An important feature of the system is the ability to recalculate
indicators, i.e. elements describing a set of rules. After the ruleset
is generated and opened, information about it, such as a table
describing the characteristics of the ruleset containing the number of
rules or indicators describing the rules, is retrieved from the
database. After the ruleset is edited (as described in Section 1.8), for
example, by editing a rule by adding a new condition to it, the form of
the rule set changes, so that the indicators will not be up-to-date. In
this case, in places where the values after the change are not valid,
the icon appears:![](./images/media/image168.png) . After pressing it,
the values from the given table are automatically recalculated. You can
also use the button![](./images/media/image169.png) , which will
recalculate all tables. After recalculation, when the results are up to
date the refresh icons will disappear. This will mean that the results
are up to date.

To illustrate this, the following shows a situation in which a rule is
removed:

![Obraz zawierający tekst, zrzut ekranu, numer, Czcionka Opis
wygenerowany automatycznie](./images/media/image170.png)

![Obraz zawierający tekst, zrzut ekranu, wyświetlacz, numer Opis
wygenerowany automatycznie](./images/media/image171.png)

After removing the rule, the mentioned icon appears next to the tables

![Obraz zawierający tekst, zrzut ekranu, numer, Czcionka Opis
wygenerowany automatycznie](./images/media/image172.png)

After clicking on it, the indicators are overflowing in the
corresponding tables

![Obraz zawierający tekst, zrzut ekranu, numer, Równolegle Opis
wygenerowany automatycznie](./images/media/image173.png)

In this case, you can see that after the recalculation in the table
"Characteristics of the rule set" the statistic for the Number of rules
changed - it dropped from 14 to 13, which coincides with the fact that
one rule was removed from the rule set.

It is also worth noting that after editing the ruleset in the tab next
to its name an asterisk appeared![](./images/media/image174.png) . This
means that the ruleset has been edited and is not saved (recalculating
the indicators does not cause them to be saved to the database). The
process of saving the ruleset is described in section 1.12.

