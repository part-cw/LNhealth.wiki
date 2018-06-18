# Application: [RRate](../blob/master/apps/RRate)
RRate - an app for measuring and confirming respiratory rate. This is a thin wrapper around the [rrate](../blob/master/modules/rrate) module

## Uploading data to REDCap
In the last page of the settings in RRate, there is an option to save data to upload to REDCap. Checking the top checkbox will reveal a form that needs to be filled out.

![](images/redcap_settings.png) ![](images/redcap_settings_long_rep.png)

| Field | Description |
|-------|-------------|
| Host  | The domain name of your REDCap application without the protocol prefix (e.g. `rc.bcchr.ca`). |
| URL   | The path to your REDCap application API with slashes. For instance, if your REDCap application frontend can be found at https://rc.bcchr.ca/redcap/, then the URL is likely to be at `/redcap/api/`.|
| API Token | The token that can be found on the API page under Applications in the project sidebar. You may need to [request for a token](https://rc.bcchr.ca/redcap_demo/api/help/?content=tokens). It will be a string of 32 alphanumeric characters. |
| Longitudinal project? | |
| Repeatable instruments? | |
| Upload all on save? | |