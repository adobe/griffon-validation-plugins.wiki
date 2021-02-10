A Project Griffon Validation Plugin is a single function with the intent to validate one thing and one thing only. You can write functions to validate your client configuration, event conditions, tests and use cases.

## Getting Started

Validation functions will be called with an array of Project Griffon events. These events may be a subset of all the events in a session. In order to write a validation it will help you to get familiar with the Project Griffon [Event Definition](https://github.com/adobe/griffon-validation-plugins/wiki/Event-Definitions#event-definition) and the client payload. 

```
function validateEvents(events) {
  console.log(events);
  return {
    message: 'PASSED!',
    events: [],
    result: 'matched'
  };
}
```