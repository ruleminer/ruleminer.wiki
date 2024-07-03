## Prediction for a new dataset without a decision attribute

A ruleset is generated on a dataset with a label (decision attribute). This label can be text (classification) or a number (regression). The application allows for uploading datasets without a label for prediction using a previously generated ruleset.  

The uploaded dataset must contain the same attributes as the ruleset. This process proceeds as follows:

1. **Uploading the dataset**: The data file is uploaded from the user's computer to the application server.
2. **Making predictions**: Predictions are made on the server based on the uploaded dataset using the previously created ruleset.
3. **Downloading the file with predictions and deleting the dataset**: After making the predictions, the uploaded dataset with the added prediction column is downloaded to the user's computer, and the dataset is then deleted from the server.

A user who created their rule model can use this functionality to make predictions on new data, which is particularly useful in situations where new data is regularly collected. For example:

* **Own Company**: A business owner can create an ML model to predict product demand. After creating the model, they can regularly upload new sales data to get current demand forecasts, which helps better manage inventory and optimize purchasing processes.

* **Scientific Research**: A scientist can create an ML model to analyze data from experiments. After collecting new data, they can upload it to the application to get immediate prediction results, accelerating the analysis process and allowing for faster conclusions.Dzięki tej funkcjonalności, użytkownicy mają możliwość efektywnego wykorzystania swoich modeli regułowych do uzyskiwania wartościowych prognoz na podstawie nowych, nieetykietowanych danych, co znacząco zwiększa użyteczność i wszechstronność aplikacji.

Thanks to this functionality, users can effectively use their rule models to obtain valuable forecasts based on new, unlabeled data, significantly increasing the application's usability and versatility.

To make predictions for an external dataset without a decision attribute, go to the Prediction tab. Then, in the Prediction for external/temporary datasets provided by the user section, set the information about the dataset. This information is identical to the information filled in when uploading a dataset in the usual path, described in point [Data loading - Step *Data format*](03-Data-loading#step-data-format).

![Prediction for external/temporary datasets provided by the user window.](https://github.com/ruleminer/ruleminer/assets/18016634/92aa318e-4f8d-45e0-8c1a-9f6de85b6865)

After filling in the information and selecting the dataset, click the button:

![Add dataset and perform prediction button.](https://github.com/ruleminer/ruleminer/assets/18016634/c10b5e8b-c674-46c7-99ab-a5eff0405011)

During the prediction process, the button will be grayed out, and an icon will spin.

![Generating icon.](https://github.com/ruleminer/ruleminer/assets/18016634/5cb3c87c-739e-4c2c-a192-0ac399d7909f)

After the prediction is complete, a message will be displayed in the application:

![Prediction complete message.](https://github.com/ruleminer/ruleminer/assets/18016634/3bf11944-098e-4628-986c-62610875308e)

and the dataset with the added prediction column will be automatically downloaded.
