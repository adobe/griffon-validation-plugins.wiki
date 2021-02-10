Welcome to the Project Griffon Validations wiki! Here you'll find resources to help you understand and write validations for your Project Griffon sessions!

## Frequently Asked Questions

_What is a validation?_  
A single function with the intent to validate one thing and one thing only. Each function receives the events in a Project Griffon session. You can write functions to validate your client configuration, event conditions, tests and use cases.

_How do I write a validation?_  
See [Writing a Validation Function](https://github.com/adobe/griffon-validation-plugins/wiki/Writing-a-Validation-Function).

_How can I test a validation?_  
See [Using the Validation Summary View](https://github.com/adobe/griffon-validation-plugins/wiki/Using-the-Validation-Summary-View).

_Are there some examples of validations?_  
See the index.js files in the [plugins](https://github.com/adobe/griffon-validation-plugins/tree/master/plugins) directory.

_What do the Project Griffon events look like?_  
You can get a good sense of what events look like by viewing events in the **Raw Event** section of the **Events** view in your Project Griffon session. You can also try [Using the Validation Summary View](https://github.com/adobe/griffon-validation-plugins/wiki/Using-the-Validation-Summary-View) and `console.log(events)` and open your browser's developer console. Additionally, you can look at our [Project Griffon Toolkit](https://github.com/adobe/griffon-toolkit) library. This project has several of common schemas and helper functions for some of our common event structures. You can also review the top level structure of events in the [Event Definitions](https://github.com/adobe/griffon-validation-plugins/wiki/Event-Definitions) page.

_Where do the validation results go?_  
The Project Griffon UI will load validations into an iFrame and collect the results for each function. The results are then published to all views via the [receiveValidation API](https://github.com/adobe/griffon-plugin-bridge#receivevalidation). This is how the **Validation Summary** view collects and displays the results of validations. Each view can implement the API and choose to display validation results relevant to its context.

_Can I turn off validations?_  
Yes. See [Validation Settings](https://github.com/adobe/griffon-validation-plugins/wiki/Validation-Settings).