## Saving the ruleset

As described in chapter [08 Editing the ruleset](../08-Editing-the-ruleset), it is possible to edit a set of rules. Changes made by the user are not continuously saved and inserted into the database. If a user edits a ruleset and does not save it, it will be edited only on the user’s computer. Edited rulesets that have not yet been saved in the database are marked with an asterisk ![Asterisk next to the ruleset name.](./images/media/image217.png).

The user's work with the system should look like this: they work with the ruleset by changing the form of rules, adding rules, deleting rules,
etc., and recalculating the indicators on an ongoing basis. When they reach a satisfactory result, they should click the icon![Saving icon.](./images/media/image242.png). Then, the ruleset will be saved and can be returned from any computer. If the user finds that the changes made are not satisfactory in their opinion, they can close the given tab of the ruleset without saving. When they reopen it, the last saved version of the ruleset will be displayed.

![Saving a ruleset window.](https://github.com/ruleminer/ruleminer/assets/18016634/5cca37e9-f62e-4819-acdb-dad20c9faf3e)

There are two ways to save:

1.  Saved as a new set of rules - then the tab with the modified set of rules will still be opened without changes, and a new set of rules will be added to the application. After saving it (which may take a while), a new tab with this set will be opened.

2.  Overwrite ruleset - when the user overwrites the ruleset, the tab with its current form will be closed. After successful saving, the user will be asked if they want to open this tab back.

Important note: When saving, all indicators related to the ruleset are automatically recalculated. So you do not have to worry that if you do not recalculate something after editing and before saving, the data will be outdated.

