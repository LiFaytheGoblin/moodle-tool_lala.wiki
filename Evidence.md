"Let's audit Learning Analytics" (LaLA) will try to collect the following evidence when creating a new model version for a model configuration:
| Type | Description | 
|------|-------------|
| dataset | The dataset lists all the [pseudonymized](Privacy) [sample](https://moodledev.io/docs/apis/subsystems/analytics#samples) ids, feature ("[indicator](https://docs.moodle.org/401/en/Learning_analytics_indicators)") values, and truth ("[target](https://docs.moodle.org/401/en/Learning_analytics_targets)") values of the samples collected on the Moodle instance for training the model. It is the data that a Moodle Learning Analytics model expects as input for training. The data is provided as a CSV file with a header row.  <br /> 💡 Note that the pseudonymized sample id consists of two parts separated by a dash, which aligns with the format that Moodle uses internally. The first part is the id of the analyzed entity, e.g. a user enrolment id. The second part is the [analysis interval](https://docs.moodle.org/401/en/Using_analytics#Analysis_intervals), e.g. when the model is trained with the analysis interval type "quarterly", a `0` would signify that this sample is calculated from the data in the first quarter of a course. | 
| training_dataset | The training dataset contains that part of the dataset, that has been selected for training the model version. Structure-wise, it looks like the dataset CSV. | 
| test_dataset | The test dataset contains that part of the dataset, that has been selected for getting test predictions for of the model version. Structure-wise, it looks like the dataset CSV. | 
| model | The model trained with the training data is a Linear Regression model and consists of configuration properties and weights. Currently, it is the [serialized Moodle "model" object](https://www.php.net/manual/en/function.serialize.php) and comes as a SER file.  <br /> 🛠️ The SER file is not yet useful for analysis during an audit. The next version of LaLA will provide model information in CSV form. | 
| predictions_dataset |   | 
| related_data |   | 

The evidence will be presented to auditors together with the start and end time of the evidence collection. 

<img src="https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/0e33434a-6a68-4746-8fd1-3cc0d60a7706" alt="Evidence displayed by the plugin" width="600"/>


_Evidence provided by LaLA for download._

## Errors
Sometimes, collecting evidence fails. This is when not enough of the right data is available on the Moodle instance. See also the note on data in the [Quick Start](Quick-Start) Guide. If an error occurs during the evidence collection process, the error is displayed on the model version, registered in the model version data base table, and the model version creation is stopped. The started evidence that failed is cleaned up.