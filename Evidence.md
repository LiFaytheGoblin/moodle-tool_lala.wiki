"Let's audit Learning Analytics" (LaLA) will try to collect the following evidence when creating a new model version for a model configuration:
| Type         | Description     | 
|--------------|-----------|
| dataset | The dataset lists all the [pseudonymized](Privacy) [sample](https://moodledev.io/docs/apis/subsystems/analytics#samples) ids, feature ("[indicator](https://docs.moodle.org/401/en/Learning_analytics_indicators)") values, and truth ("[target](https://docs.moodle.org/401/en/Learning_analytics_targets)") values of the samples collected on the Moodle instance for training the model. It is the data that a Moodle Learning Analytics model expects as input for training. The data is provided as a CSV file with a header row.  <br /> 💡 Note that the pseudonymized sample id consists of two parts separated by a dash, which aligns with the format that Moodle uses internally. The first part is the id of the analyzed entity, e.g. a user enrolment id. The second part is the [analysis interval](https://docs.moodle.org/401/en/Using_analytics#Analysis_intervals), e.g. when the model is trained with the analysis interval type "quarterly", a `0` would signify that this sample is calculated from the data in the first quarter of a course. | 
| training_dataset      |   | 
| test_dataset      |   | 
| model      |   | 
| predictions_dataset      |   | 
| related_data      |   | 

![Evidence displayed by the plugin](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/0e33434a-6a68-4746-8fd1-3cc0d60a7706)
