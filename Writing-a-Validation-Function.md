A Project Griffon Validation Plugin is a single JavaScript function with the intent to validate one thing and one thing only. You can write JavaScript functions to validate your client configuration, event conditions, tests and use cases.

## Getting Started

Validation functions will be passed an array of Project Griffon events. These events may be a subset of all the events in a session. In order to write a validation it will help to get familiar with the Project Griffon [Event Definition](https://github.com/adobe/griffon-validation-plugins/wiki/Event-Definitions#event-definition) and the data your client sends in the payload.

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

_It is recommended you start in the [Validation Summary](https://github.com/adobe/griffon-validation-plugins/wiki/Using-the-Validation-Summary-View). There you can test your function with events from a session and debug and troubleshoot by logging to your browser's developer console._

### Optional Arguments

In addition to events, validations can receive an optional argument that can be configured in the Project Griffon UI [Validation Settings](https://github.com/adobe/griffon-validation-plugins/wiki/Validation-Settings#arguments).

### Returning Validation Results

A validation function is expected to return an object that contains the following:

| Key | Type | Description |
| :--- | :--- | :--- |
| `message` | String | The validation message to display. |
| `events` | Array | An array of event uuids to be reported as matched or not matched. |
| `result` | 'matched', 'not matched', 'unknown' | This is the validation result and is expected to be one of the enumerated strings. |

## Global Tools and Libraries

To assist you in writing validators, a number of global tools and libraries are available to help select, filter, and match events.

Currently this includes [JOI](https://joi.dev/api/) and the [Project Griffon Toolkit](https://github.com/adobe/griffon-toolkit). In the future, assertion helper functions and other libraries will be added!

The global tools and libraries can be found under the global `griffon` variable.

### Project Griffon Toolkit

The [Project Griffon Toolkit](https://github.com/adobe/griffon-toolkit) is a simple library to help Project Griffon Plugin Developers build plugins.

The toolkit is found in the `griffon.toolkit` global variable. There you can find the core functions and schemas.

#### Example

If you were validating an AEP v5 SDK Mobile client session and you wanted to find all track events your code might look something like the following:

```
function (events) {
  const analyticsTrackEvents = events.filter(event => event.payload.ACPExtensionEventType === 'com.adobe.eventtype.generic.track');
  ...
}
```

With the toolkit it becomes a little easier to filter the same events

```
function (events) {
  const { toolkit } = window.griffon;
  const toolkitEvents = toolkit.match(toolkit['aep-mobile'].genericTrack.matcher, events);
  ...
}
```
