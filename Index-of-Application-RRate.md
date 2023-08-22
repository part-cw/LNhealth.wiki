# Application: [RRate](../blob/master/apps/RRate)
See our [research website](https://bcchr.ca/dhil/our-research/past-projects/respiratory-rate-counter-rrate-app) for more information about this project, including links to download the app, our publications, information on the algorithm used, and the study data.

RRate - an app for measuring and confirming respiratory rate. This is a thin wrapper around the [rrate](../blob/master/modules/rrate) module

## Uploading data to REDCap
You will need a REDCap project with an instrument with exactly the following text fields:

| Field | Description |
|-------|-------------|
| `rrate_rate` | The recorded respiratory rate, rounded to the nearest integer. The rrate_rate field can have validation integer. |
| `rrate_time` | The time at which the data was uploaded to REDCap. The rrate_time field can have validation Datetime w/ seconds (Y-M-D H:M:S) |
| `rrate_taps` | A list of tap times separated by semicolons. The first value is the date and time of the first tap; the remaining values are the seconds elapsed since the first tap. This field should be a Notes field. |

Remember that if your project is longitudinal, you will need to designate the instrument for the event you wish to record to in `Project Settings > Define your events and designate instruments for them > Designate Instruments for My Events`.

### REDCap settings

In the last page of the settings in RRate, there is an option to save data to upload to REDCap. Checking the top checkbox will reveal a form that needs to be filled out. Below are description of the required fields.

![](images/redcap_settings.png) ![](images/redcap_settings_long_rep.png)

| Field | Description |
|-------|-------------|
| Host  | The domain name of your REDCap application without the protocol prefix (e.g. `rc.bcchr.ca`). |
| URL   | The path to your REDCap application API with slashes. For instance, if your REDCap application frontend can be found at https://rc.bcchr.ca/redcap/, then the URL is likely to be at `/redcap/api/`.|
| API Token | The token that can be found on the API page under Applications in the project sidebar. It is a string of 32 alphanumeric characters. If you do not see "API" listed in the sidebar, you do not have User Rights to use it. If you do see API listed, you may still need to request for a token on the API page. |
| Longitudinal project? | If your REDCap project is longitudinal, as set in `Project Setup > Main project settings > Use longitudinal data collection with defined events?`, please check this checkbox. |
| Event | The event for which you wish to record data. The instrument containing the three `rrate` fields must be configured for this event. This textbox is required only for longitudinal projects. Event names can be viewed at `Project Setup > Define your events and designate instruments for them > Define My Events`, and often follow the format `example_event_name_1_arm_1` (if the event is named "Example Event Name" and has one arm). |
| Repeatable events? | If the event for which you are recording is repeatable, please check this checkbox so that all data will be recorded to separate instances of this event. Repeatable events or instances can be turned on at 'Project Setup > Enable optional modules and customizations > Repeatable instruments and events'.
| Repeatable instruments? | If the instrument containing the three `rrate` fields is repeatable in the event for which you are recording, please check this checkbox so that all data will be recorded to separate instances of the instrument in the event. |
| Instrument | The instrument containing the three `rrate` fields. Because field names are unique across a project, there is no need to provide the name of the instrument; however, if your instrument is repeatable, the name is required to find the next available instance index. This textbox is therefore required only when repeatable instruments has been checked. The instrument names can be viewed at `Project Setup > Design your data collection instruments > Online Designer` and follow the format `example_instrument_name` (if the instrument is named "Example Instrument Name"). |
| Upload all on save? | If checked, all data will be attempted to be uploaded to REDCap when pressing save (see next app screenshot). Otherwise, once you have saved some data, a red Upload button will appear at the bottom of the REDCap settings page (see bottom screenshots), and can be pressed to upload the data and erase it from local memory once the upload succeeds. |

For example, with the following settings, if I want to upload to Evaluation 1, I will need to provide the event name `evaluation_1_arm_1` and check the repeatable events box; if I want to upload to Evaluation 2 or 3, I will need to provide the event name, check the repeatable instruments box, and provide the instrument name `rrate_test`. Of course, it is not possible to check the repeatable instruments and events checkboxes simultaneously. 

![](images/redcap_project_repeatable.png)

### Saving data for REDCap

If you have checked the upload to REDCap box, after you have taken a respiratory rate measurement and pressed the yes button, you will be taken to the REDCap save page. Here, enter a numerical record number (i.e. study ID, patient number, etc.) and press the Save button to save your data to disk. If you have checked the upload on save option in the settings, it will begin to upload your data to REDCap. 

![](images/redcap_save.png)

### Uploading data to REDCap

When you press the Upload button (or the Save button with Upload all on save? enabled), the screen will display the progress of your upload and show a final popup. If the upload was successful, the popup in the screenshot on the left will be displayed; if the upload had failed, the popup in the screenshot on the right will be displayed. There are many reasons why an upload may have failed; make sure that your fields are all correct and properly formatted (no trailing spaces, URL begins with a leading forward slash, Host has no prefix or slashes, etc.), and that you have checked the appropriate checkboxes in terms of being a longitudinal or repeatable project.

Note that if you don't check repeatable events or instruments when your event or instrument is repeatable, it will upload only the latest data for each record number to the very first instance and overwrite it, and if you check repeatable events or instruments when it is not repeatable, the upload will fail.

![](images/redcap_upload_success.png) ![](images/redcap_upload_failed.png)