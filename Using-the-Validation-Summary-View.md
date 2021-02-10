# Validation Summary

## Overview

You may use the Validation Summary feature to quickly and easily manage JavaScript functions to validate events in a Project Griffon session. Each function receives the events in a Project Griffon session. You can write functions to validate your client configuration, event conditions, tests and use cases.

## Validation Management

When the view is loaded, it provides a panel on the left that contains a categorized list of validation results and a panel on the right to create and edit JavaScript validation functions.

## Writing a Validation Function

This feature allows you to create, edit, or delete validation functions for your Project Griffon sessions. 

1. Select **Create a New Validation**.
2. Enter a **name** to identify the validation, then provide a **category** and a **description**.
3. Edit the code in the editor to validate the events for your Project Griffon session.
4. Click **Test** to preview the results of the function in the left panel.

After you have tested your function, you can click **Upload** to save your validation.

### Returning Validation Results

To execute the function in the code editor, click **Test**. The function is expected to return an object that contains the following:

| Key | Type | Description |
| :--- | :--- | :--- |
| `message` | String | The validation message to display in the summary results. |
| `events` | Array | An array of event uuids to be reported as matched or not matched. |
| `result` | 'matched' or 'not matched' or 'unknown' | This is the validation result and is expected to be one of the enumerated strings. |

## Troubleshooting

If an error occurs in the JavaScript code editor, an `ERROR` status is displayed, and the reason for the error is output to the browser's developer console.

Additionally, you can also reach out to our team on our Slack Channel at [https://projectgriffon.slack.com/](https://projectgriffon.slack.com/)
