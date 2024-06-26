## Report generation

The application focuses on rule-based models, and this is its main purpose. However, in order to meet the expectations of users who may want to check other ML models on their data and draw other conclusions from the data, a report module has been prepared.

RuleMiner allows users to create three types of reports. These are:

  - Explorative data analysis report - the report gives insight into basic data statistics.

  - Knowledge discovery report - the report helps discover patterns of interest contained in the data.

  - Predictive analysis report - the report allows you to assess the predictive ability of various models, not just rule-based models.

To generate a report, right-click in the project tree on the dataset for which you want to generate a report:

![Generate reports option from the context menu.](https://github.com/ruleminer/ruleminer/assets/18016634/0e9bd5e5-4e17-4922-8728-5249f65a8a29)

When this option is selected, a view will appear where the user can select the report he is interested in.

![Selection of a report.](https://github.com/ruleminer/ruleminer/assets/18016634/5d4f318a-a28e-46e9-a88b-9a10e1c97a37)

### "Explorative data analysis" report

After selecting this report, a window will appear in which the user should enter the report's name. The auto-generated name appears in the name entry field. For this type of report, the user does not need to set any parameters.

![Explorative data analysis report configuration.](https://github.com/ruleminer/ruleminer/assets/18016634/b6a68aaf-6cf3-40d9-95ce-39c1377c8858)

After clicking "Generate report", the current view will close, and the view of active processes will open. The generated report will appear on the project tree in the "Reports" section.

### "Knowledge discovery" report

After selecting this report, a window will appear in which the user should enter the report's name. The auto-generated name will appear in the name entry field. For this type of report, the user can edit the report generation parameters and select the sections that should appear in the report:

![Knowledge discovery report configuration.](https://github.com/ruleminer/ruleminer/assets/18016634/e84c11b4-ff07-4400-99fa-de4824b0cf46)

Parameter changes and enabling/disabling individual report sections are optional and not required. These are options for advanced users.

After clicking "Generate report", the current view will close, and the view of active processes will open. The generated report will appear on the project tree in the "Reports" section.

### "Predictive Analysis" report

After selecting this report, a window will appear in which the user should enter the name of the report. The auto-generated name will appear in the name entry field. For this type of report, the user can edit the report generation parameters and select the ML models they want to be included in the report.

![Predictive Analysis report configuration.](https://github.com/ruleminer/ruleminer/assets/18016634/40ffa7ac-c218-47f5-bcc1-5d632047cec8)

Parameter changes and enabling/disabling individual ML models are optional and not required. These are options for advanced users.

After clicking "Generate report", the current view will close, and the view of active processes will open. The generated report will appear on the project tree in the "Reports" section.
