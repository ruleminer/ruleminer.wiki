## Indicators recalculation

An important feature of the system is the ability to recalculate indicators, i.e. elements describing a set of rules. After the ruleset is generated and opened, information about it, such as a table describing the characteristics of the ruleset containing the number of rules or indicators describing the rules, is retrieved from the database. After the ruleset is edited (as described in [08 Editing the ruleset](./08-Editing-the-ruleset)), for example, by editing a rule by adding a new condition to it, the form of the ruleset changes, so that the indicators will not be up-to-date. In this case, in places where the values after the change are not valid, the icon appears:![Reloading icon.](./images/media/image211.png). After pressing it, the values from the given table are automatically recalculated. You can also use the button![Update all data icon.](./images/media/image212.png), which will recalculate all tables. After recalculation, when the results are up to date, the refresh icons will disappear.

To illustrate this, the following pictures show a situation where a rule is removed.

![1749456426769](image/09-Indicators-recalculation/1749456426769.png)

![1749456440043](image/09-Indicators-recalculation/1749456440043.png)

After removing the rule, the mentioned icon appears above the tables.

![1749456457710](image/09-Indicators-recalculation/1749456457710.png)

After clicking on it, the indicators are recalculated in the corresponding tables.

![1749456487464](image/09-Indicators-recalculation/1749456487464.png)

In this case, you can see that after the recalculation, the statistic for the number of rules in the table "Characteristics of the ruleset" changed—it dropped from 10 to 9, which coincides with the fact that one rule was removed from the ruleset.

It is also worth noting that after editing the ruleset in the tab next to its name, an asterisk appeared![Asterisk next to the name of a ruleset.](https://github.com/ruleminer/ruleminer/assets/18016634/ef68a609-e89a-4334-93f1-ec3b8c7596b7). This means that the ruleset has been edited and is not saved (recalculating the indicators does not cause them to be saved to the database). The process of saving the ruleset is described in [12 Saving the ruleset](12-Saving-the-ruleset).
