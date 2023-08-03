## Main components
"Let(')s audit Learning Analytics" (LaLA) consists mainly of the following classes: 
[![laaudit classes](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e7b3c119-a7e0-43c1-a508-045121d4a8de)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e7b3c119-a7e0-43c1-a508-045121d4a8de)
_LaLA class diagram exported from PHPStorm_

These components, their relationships, and how they interact with the Moodle Learning Analytics (LA) system are described in the following.

### Model configurations and versions
The original Moodle model (see the [Moodle LA API diagram](https://moodledev.io/docs/apis/subsystems/analytics#api-classes-diagram)) is re-interpreted by LaLA in two parts: The model configuration (class `model_configuration`) and the model versions that can be produced with this configuration (class `model_version`). 

Upon first access to the plugin page, for each existing Moodle model a LaLA model configuration is automatically created and stored in the database. 

⚠️ LaLA ignores [static models](https://moodledev.io/docs/apis/subsystems/analytics#static-models) that do not use machine learning.

#### Model configuration
The model configuration saves a loose reference to the Moodle model and copies its properties and settings: [target](https://moodledev.io/docs/apis/subsystems/analytics#target), [predictions processor](https://moodledev.io/docs/apis/subsystems/analytics#machine-learning-backends), [analysis interval type](https://moodledev.io/docs/apis/subsystems/analytics#analysis-intervals) and [indicators](https://moodledev.io/docs/apis/subsystems/analytics#indicator). If some properties are not set for the Moodle model, meaningful defaults are chosen. The currently set context ids that limit the scope of the Moodle model are stored as the default context ids in the model configuration.

🛠️ In a future version of LaLA, one will be able to set the scope by context id for a model version when creating it. This is to help selecting which data from the Moodle instance to use as training and testing data.

🛠️ LaLA will currently always train a Linear Regression model, no matter which predictions processor is configured to be used. In a future version, LaLA will be able to used different predictions processors.

#### Model version
The `model version` is one possible model that is created from a `model configuration`. One can create multiple model versions of the same configuration and each time, the model will be a bit different, due to the random selection of training data from the overall data and the nature of machine learning. The model version i.a. stores the relative test set size (by default `0.2`, like for the Moodle models), the included context ids (or null if all contexts are in the scope), and whether an error occurred when creating the model version.

The model version creation is split into multiple steps, that each add a piece of evidence for the concerned model version. The process makes use of object-oriented programming: The evidence types inherit directly or indirectly from an abstract class `evidence` and each implement `collect(array $options)` and `store()`. So, for each step in the model version creation, an options array is constructed, then the `collect(array $options)` method of the evidence is triggered, then there might be some post-processing for anonymization, before finally calling the evidence's `store()` method. The `collect($options)` and `store()` methods are described below under "evidence". 

The model version creation follows the following steps (after each of which the evidence is stored). 
1. First, `gather_dataset(bool $anonymous = true)` triggers the collection of data from the Moodle platform, that will be used for the model version. If necessary, an ID-map is created, and the collected data is [anonymized](Privacy) with it. 
2. Then, `split_training_test_data()` triggers the splitting of the previously collected data into training and testing data sets. Note that the data is shuffled first, in order to create a random split. 
3. In the third step, `train()` triggers the training of a Linear Regression model using the training data gathered before.
4. Fourth, `predict()` triggers the generation of predictions of the trained model for the test dataset.
5. The final step is the collection of data related to the dataset gathered in step #1 with the method `gather_related_data(bool $anonymous = true)`. First is analyzed which tables relate to the main table, recursively. Then for each of these tables the relevant data is collected. If necessary, ID-maps are created for each table and each table is [anonymized](Privacy).

#### Immutability
The model configuration is immutable, and so is the model version once it is trained. If a Moodle model is updated, a new model configuration is added with properties copied from the updated Moodle model. If a Moodle model is deleted, the model configuration continues to exist. Model versions are not affected by Moodle model updates or deletions. This is to ensure reproducible and trustworthy audits.

#### Helper class
The logic of creating model configurations is currently handled by the `model_configurations` class.

### Evidence

### Anonymization components

### Helpers

## Other components
Additionally, the following features are implemented and can be found in LaLA's source code:
- Mustache [templates](https://moodledev.io/docs/guides/templates) (in the `templates` folder) and output [renderers](https://moodledev.io/docs/guides/templates#rendering-in-php) (in the `output` folder).
- A plugin page (`index.php`) that sets some page properties and loads the root renderer. All available model configurations, versions and evidence are available on this page.
- The addition of the link to the plugin page to the admin menu under `analytics` (in `settings.php`) and for auditors on the front page (in `lib.php`).
- An endpoint `/admin/tool/laaudit/modelversion.php?configid=<configid>` for creating a new version of a model configuration. After accessing the endpoint, one is redirected to the new version on the index page.
- An [event](https://docs.moodle.org/dev/Events_API) `model_version_created` (in the `event` folder) that logs who created a new version of which model configuration.
- Three new capabilities `tool/laaudit:viewpagecontent`, `tool/laaudit:downloadevidence` and `tool/laaudit:createmodelversion`, as well as a new role `auditor` (See [Security](Security)) (in `/db/`).
- The capability to serve files (in `lib.php`).
- [Translatable strings](https://docs.moodle.org/402/en/Translating_plugins) (in `/lang/en/`).
- Development branches of the plugin on GitHub additionally contain a `test` directory for [PHPUnit tests](https://moodledev.io/general/development/tools/phpunit). This folder is removed in release branches.