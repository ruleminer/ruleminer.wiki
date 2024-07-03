## Process tracking

Generating rules, recalculating all metrics during manual ruleset creation and saving rulesets, generating reports are computationally demanding processes. For this reason, these tasks are sent to the process queue, and then, when computational power is available, they are processed. Active tasks and the list of all completed tasks can be viewed in the Processes view. After clicking the button in the lower left corner of the application:

!["Processes" button.](https://github.com/ruleminer/ruleminer/assets/18016634/f68fa81f-4ed3-464a-bd0e-23b17450e521)

a "Processes" tab will open:

!["Processes" tab.](https://github.com/ruleminer/ruleminer/assets/18016634/347ee33d-f99d-4bd2-8d7d-eebadc24b5e8)

It consists of the following parts:

* **List of active processes**: All currently active tasks – waiting in the queue or started – are displayed here.
* **List of completed processes**: All completed tasks are displayed here.

Each task is described by the following elements:

1. **Type**: Specifies the type of task. The task can be of type:
  * **Generating ruleset**: A task in which a ruleset is generated.
  * **Cross-validation**: A task in which cross-validation is performed.
  * **Saving ruleset**: A task in which metrics are recalculated for a given set, and results are saved in the database. This task type is related to saving the edited ruleset (described in [chapter 12](12-Saving-the-ruleset)) and in the case of manual ruleset creation (described in section [Manual ruleset creation](06-Rule-generation#manual-ruleset-creation)).
  * **Filtering ruleset**: A task in which the ruleset is filtered using the selected algorithm; the filtering process is described in [Filtering a ruleset](08-Editing-the-ruleset#filtering-a-ruleset) section.
  * **Generating report**: A task in which a report is generated.
2. **Status**: The task can have the following statuses:
  * **Waiting**: The task is waiting in the queue for resources to be allocated for its execution.
  * **Started**: The task has started, rules/metrics are being generated/calculated, the report is being generated.
  * **Completed**: The task has been successfully completed, and the task results have been saved.
  * **Stopping**: The status appears when ruleset generation has been stopped (described in the [Tracking the progress of ruleset generation](06-Rule-generation#tracking-the-progress-of-ruleset-generation) section).
  * **Canceled**: The task has been canceled; no results will be saved for this task.
  * **Error**: The task ended with an error; this error can be reported via the contact form on the ruleminer.ai website.
3. **Start Date**: The time the task was assigned.
4. **End Date**: The time the task ended.
5. **Operations**: Currently, the only operation available is canceling the task. When a task is canceled, no results will be saved.
6. **Effect**: A link to the task result, e.g., in the case of generating a ruleset, a link to the generated ruleset.

Clicking on a task allows you to see its details:

![Process details.](https://github.com/ruleminer/ruleminer/assets/18016634/ef10ff4d-3428-4f1b-b368-bcbe885d7c77)

The process lists are refreshed every minute. The time until the next refresh is displayed in the upper right corner of the section. Next to the time, there is a button to manually refresh the list: ![Refresh timer.](https://github.com/ruleminer/ruleminer/assets/18016634/b9920986-6f3e-4a12-8ab7-56b2c229c8a4).
When a task is completed, the project tree will also be automatically refreshed.  
