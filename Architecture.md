## Main components
"Let's audit Learning Analytics" (LaLA) consists mainly of the following classes: 
[![laaudit classes](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e7b3c119-a7e0-43c1-a508-045121d4a8de)](https://github.com/LiFaytheGoblin/moodle-tool_laaudit/assets/5471273/e7b3c119-a7e0-43c1-a508-045121d4a8de)
_LaLA class diagram exported from PHPStorm_

These components, their relationships and how they interact with the Moodle Learning Analytics system are described in the following.

### Model configurations

### Model version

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