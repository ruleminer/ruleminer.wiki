## Report generation

The application focuses on rule-based models and this is its main purpose.
However, in order to meet the expectations of users who may want to
check other ML models on their data and draw other conclusions from the
data, a report module has been prepared.

RuleMiner allows users to create three types of reports. These are:

  - Explorative data analysis report - the report gives insight into
    basic data statistics.

  - Knowlegde discovery report - the report helps discover patterns of
    interest contained in the data.

  - Predictive analysis report - the report allows you to assess the
    predictive ability of various models, not just rule-based models.

To generate a report, right-click in the project tree on the dataset for
which you want to generate a report:

![](https://github.com/ruleminer/ruleminer/assets/18016634/45796898-262d-4c06-ac2e-b82d133c5e61)

When this option is selected, a view will appear on which the user can
select the report he is interested in.

![](./images/media/image245.png)

### "Explorative data analysis" report

After selecting this report, a window will appear in which the user
should enter the name of the report. The auto-generated name appears in
the name entry field. For this type of report, the user does not need to
set any parameters.

![](./images/media/image246.png)

After clicking "Generate report", the current view will be closed and
the view of active processes will open. The generated report will appear
on the project tree in the "Reports" section.

### "Knowlegde discovery" report

After selecting this report, a window will appear in which the user
should enter the name of the report. The auto-generated name will appear
in the name entry field. For this type of report, the user can edit the
report generation parameters and select the sections that should appear
in the report:

![](./images/media/image247.png)

Parameter changes and enabling/disabling individual report sections are
optional and not required. These are options for advanced users.

After clicking "Generate report", the current view will be closed and
the view of active processes will open. The generated report will appear
on the project tree in the "Reports" section.

### "Predictive Analysis" report

After selecting this report, a window will appear in which the user
should enter the name of the report. The auto-generated name will appear
in the name entry field. For this type of report, the user can edit the
report generation parameters and select the ML models they want to be
included in the report.

![](./images/media/image248.png)

Parameter changes and enabling/disabling individual ML models are
optional and not required. These are options for advanced users.

After clicking "Generate report", the current view will be closed and
the view of active processes will open. The generated report will appear
on the project tree in the "Reports" section.
