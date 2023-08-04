"Let(')s audit Learning Analytics" (LaLA) will try to collect the different types of evidence when creating a new model version for a model configuration. The evidence will be presented to auditors together with the start and end time of the evidence collection. 

<img src="https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/0e33434a-6a68-4746-8fd1-3cc0d60a7706" alt="Evidence displayed by the plugin" width="600"/>

_Evidence provided by LaLA for download._

## Evidence types
The different types of evidence are described in the following.

### dataset
The dataset lists all the [pseudonymized](Privacy) [sample](https://moodledev.io/docs/apis/subsystems/analytics#samples) ids, feature ("[indicator](https://docs.moodle.org/401/en/Learning_analytics_indicators)") values, and truth ("[target](https://docs.moodle.org/401/en/Learning_analytics_targets)") values of the samples collected on the Moodle instance for training the model. It is the data that a Moodle Learning Analytics model expects as input for training. The data is provided as a CSV file with a header row.

💡 The pseudonymized sample id consists of two parts separated by a dash, which aligns with the format that Moodle uses internally. The first part is the id of the analyzed entity, e.g. a user enrolment id. The second part is the [analysis interval](https://docs.moodle.org/401/en/Using_analytics#Analysis_intervals), e.g. when the model is trained with the analysis interval type "quarterly", a `0` would signify that this sample is calculated from the data in the first quarter of a course.

[![dataset evidence](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/fcf0d532-cbe8-4091-809c-5b491bfc2c40)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/fcf0d532-cbe8-4091-809c-5b491bfc2c40)

_Example for a LaLA dataset evidence CSV_

### training_dataset
The training dataset contains that part of the dataset, that has been selected for training the model version. Structure-wise, it looks like the dataset CSV.

[![training dataset evidence](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/96f2073c-51e4-4538-ba75-cbc5a193e0a6)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/96f2073c-51e4-4538-ba75-cbc5a193e0a6)

_Example for a LaLA training dataset evidence CSV_

### test_dataset
The test dataset contains that part of the dataset, that has been selected for getting test predictions for of the model version. Structure-wise, it looks like the dataset CSV.

[![test dataset evidence](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/d4c9c3c7-41ca-4312-a025-9f5c2a810396)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/d4c9c3c7-41ca-4312-a025-9f5c2a810396)

_Example for a LaLA test dataset evidence CSV_

### model
The model trained with the training data is a Linear Regression model and consists of configuration properties and weights. Currently, it is the [serialized Moodle "model" object](https://www.php.net/manual/en/function.serialize.php) and comes as a SER file. 

🛠️ The SER file is not yet useful for analysis during an audit. The next version of LaLA will provide model information in CSV form.

### predictions_dataset
The predictions dataset contains the predictions made by the trained model for the test data. For each sample id, it lists the truth value and the prediction. The data is provided as a CSV file with a header row.

[![predictions dataset evidence](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e9ed5c52-986d-4d3b-a8a0-de1445f3907a)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e9ed5c52-986d-4d3b-a8a0-de1445f3907a)

_Example for a LaLA predictions dataset evidence CSV (excerpt)_

### related_data
Related data contains anonymized data collected from the Moodle instance that is recursively referenced by the sample origin database table. 

💡 For example, if the analyzed entities are user enrolments, data in tables referenced in the user enrolments table is collected (`user_enrolments` references `user` and `enrol`). However, due to the recursive collection of related data, not only data from those two is returned, but also from all tables referenced by them (`enrol` references `course` and `role`). If `role` or `course` referenced any other tables, those would be returned as well, and so on. 

For each referenced table, only those rows are returned that are relevant, that is where the id is referenced by the "previous" table. 

💡 For example, if `enrol` references only one type of role, only the row for that type of role is returned in the related data evidence for the `role` table.

[![related data evidence](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/947bc366-f2c7-4a7b-bce2-fbce01231b12)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/947bc366-f2c7-4a7b-bce2-fbce01231b12)

_Example for a LaLA related data evidence CSV (extracted from the user table) (excerpt)_

## Errors
Sometimes, collecting evidence fails. This is when not enough of the right data is available on the Moodle instance. See also the note on data in the [Quick Start](Quick-Start) Guide. If an error occurs during the evidence collection process, the error is displayed on the model version, registered in the model version data base table, and the model version creation is stopped. The started evidence that failed is cleaned up.