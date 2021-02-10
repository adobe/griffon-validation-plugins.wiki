Welcome to the Project Griffon Validations wiki! Here you'll find resources to help you understand and write validations for your Project Griffon sessions!

## Frequently Asked Questions

__What is a validation?__
A single function with the intent to validate one thing and one thing only. Each function receives the events in a Project Griffon session. You can write functions to validate your client configuration, event conditions, tests and use cases.

__How do I write a validation?__
See [Writing a Validation Function](https://github.com/adobe/griffon-validation-plugins/wiki/Writing-a-Validation-Function).

__How can I test a validation?__
See [Using the Validation Summary View](https://github.com/adobe/griffon-validation-plugins/wiki/Using-the-Validation-Summary-View).

__Are there some examples of validations?__
See the index.js files in the [plugins](https://github.com/adobe/griffon-validation-plugins/tree/master/plugins) directory.

__What do the Project Griffon event structures look like?__
You can get a good sense of what events look like by viewing events in the **Raw Event** section of the **Events** view in your Project Griffon session. You can also try [Using the Validation Summary View](https://github.com/adobe/griffon-validation-plugins/wiki/Using-the-Validation-Summary-View) and `console.log(events)` and open your browser's developer console. Additionally, you can look at our [Project Griffon Toolkit](https://github.com/adobe/griffon-toolkit) library. This project has several of common schemas and helper functions for some of our common event structures. You can also review the top level structure of events in the [Event Definitions](https://github.com/adobe/griffon-validation-plugins/wiki/Event-Definitions) page.
