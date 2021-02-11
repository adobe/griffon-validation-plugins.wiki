# Validation Summary

## Overview

You may use the Validation Summary feature to quickly and easily manage JavaScript functions to validate events in a Project Griffon session. Each function receives the events in a Project Griffon session. You can write functions to validate your client configuration, event conditions, tests and use cases.

## Validation Management

When the view is loaded, it provides a panel on the left that contains a categorized list of validation results and a panel on the right to create and edit JavaScript validation functions.

![](https://github.com/adobe/griffon-validation-plugins/blob/master/.github/assets/screen-shot-2021-02-08-at-2.49.28-pm.png)

## Writing a Validation Function

This feature allows you to create, edit, or delete validation functions for your Project Griffon sessions. 

1. Select **Create a New Validation**.
2. Enter a **name** to identify the validation, then provide a **category** and a **description**.
3. Edit the code in the editor to validate the events for your Project Griffon session.
4. Click **Test** to preview the results of the function in the left panel.

![](https://github.com/adobe/griffon-validation-plugins/blob/master/.github/assets/screen-shot-2021-02-08-at-2.57.24-pm.png)

After you have tested your function, you can click **Upload** to save your validation.

## Viewing Results

The left panel displays the results of all enabled validations, including the tested function in the right panel.

When a validation result is `unknown` or `not matched` and the `events` array has one or more `uuids`, the left panel will render a link with the count of events that are not matched. Clicking on the link will render a popover that contains a list of views. Selecting one of the views will navigate you to that view and will select those events not matched.

![](https://github.com/adobe/griffon-validation-plugins/blob/master/.github/assets/screen-shot-2021-02-11-at-10.15.06-am.png)

## Troubleshooting

If an error occurs in the JavaScript code editor, an `ERROR` status is displayed, and the reason for the error is output to the browser's developer console.

Additionally, you can also reach out to our team on our Slack Channel at [https://projectgriffon.slack.com/](https://projectgriffon.slack.com/)
