# Module: [sharevitalsigns](https://github.com/part-cw/LNhealth/blob/master/modules/sharevitalsigns)

Module for sharing vital signs such as heart rate, respiratory rate, SpO2, or temperature between different apps. See ["Sharing Vital Signs between mobile phone applications"](https://www.ncbi.nlm.nih.gov/pubmed/25570781) and the [ShareVitalSigns repository](https://github.com/part-cw/sharevitalsigns/wiki/ShareVitalSigns-library) for more details.

### Functions in this module:

| Function | Used by vital sign: | Short Description |
|----------|---------|-------------------|
| [(svs-pass-vitalsign value quality vital)](svs-pass-vitalsign) | Provider | Send a result of measured vital sign to the android runtime so it can be shared to other apps |
| [(svs-confirmationdialog msg ok cancel)](svs-confirmationdialog) | Provider | Open a dialog window to end measurement send vital sign and close app (only available on Android) |
| [(svs-finish)](svs-finish) | Provider | Send vital sign and close app |
| [(svs-cancel)](svs-cancel) | Provider | Cancel measurement and return to requester |
| [(svs-get-vitalsign)](svs-get-vitalsign) | Provider | Ask for vital sign requested |
| [(svs-get-extras)](svs-get-extras) | Provider | Get extras sent by requester; returns a table |
| [(svs-register-vitalsign svs_sign)](svs-register-vitalsign) | Provider | Register a provided vital sign that we can export |
| [(svs-request-vitalsign svs_sign)](svs-request-vitalsign) | Requester | Send an intent to request a given vital sign |
| [(svs-retrieve-vitalsign svs_sign)](svs-retrieve-vitalsign) | Requester | Retrieve requested integral vital sign |
| [(svs-retrieve-vitalsign-string svs_sign)](svs-retrieve-vitalsign-string) | Requester | Retrieve requested string vital sign |
| [(svs-retrieve-vitalsign-quality svs_sign)](svs-retrieve-vitalsign-quality) | Requester | Retrieve quality measure or confidence value of requested vital sign. |
| [(svs-add-extras . xargs)](svs-add-extras) | Requester | Add extras to be sent to provider as optional parameters. |

### Constants

`svs_sign` is always one of the following defined constants:

| SVS Sign           | Value | Vital |
|--------------------|-------|-------|
| `VITALSIGN_HR`     | 1     | Heart rate |
| `VITALSIGN_RR`     | 2     | Respiratory rate |
| `VITALSIGN_SPO2`   | 4     | SpO2 (peripheral blood oxygen saturation) |
| `VITALSIGN_PO`     | 5     | Pulse oximetry (heart rate & SpO2) |
| `VITALSIGN_TEMP`   | 8     | Body temperature |
| `VITALSIGN_BPSYS`  | 16    | Blood pressure (systolic) |
| `VITALSIGN_BPDIA`  | 32    | Blood pressure (diastolic) |
| `VITALSIGN_BP`     | 48    | Blood pressure (systolic & diastolic) |
| `VITALSIGN_RRTAPS` | 64    | RRate tap times as a string |
| `VITALSIGN_RRATE`  | 66    | RRate full data (RR & RRTAPS) |

The optional parameters in `(svs-add-extras)` must be preceded by one of the following keys, and the values that can be retrieved from the table returned by `(svs-get-extras)` are always mapped from one of the following keys:

| Key | Extra |
|-----|-------|
| `'state` | The state in which the provider should start (see below) |

`svs_state` in `(svs-add-extras 'state svs_state)` and `(table-ref (svs-get-extras) 'state)` must be one of the following defined constants:

| SVS State | Value | Description |
|-----------|-------|-------------|
| `VITALSIGN_STATE_NEW`    | 1 | Tells the provider to start up in its initial state, discarding any previous measurements. |
| `VITALSIGN_STATE_RESUME` | 2 | Tells the provider to resume its most recent state, showing the previous measurement. |

### Example workflow:
#### Requester actions
1. *Optional:* The requester adds an extra it wants to send; for instance, `(svs-add-extras 'state VITALSIGN_STATE_NEW)` indicates the requester wants the provider to open up in a newly-initialized state.
2. The requester states the vital sign it wishes to obtain by calling `(svs-request-vitalsign VITALSIGN_RR)` (in this example, it wants a respiratory rate).
3. The requester periodically polls `(svs-retrieve-vitalsign VITALSIGN_RR)` to see if the respiratory rate has been provided yet.

#### Provider actions
1. The provider states that it can provide a respiratory rate by calling `(svs-register-vitalsign VITALSIGN_RR)`.
2. *Optional:* The provider can check if a respiratory rate has been asked for by checking if `(eq? (svs-get-vitalsign) VITALSIGN_RR)`, and check if it should show its old values by checking if `(eq? (table-ref (svs-get-extras) 'state) VITALSIGN_STATE_RESUME)`.
3. When the provider has obtained a measurement of the respiratory rate, it passes the value along by calling `(svs-pass-vitalsign 16 90 VITALSIGN_RR)`, where in this example it is passing a respiratory rate of 16 breaths per minute with a confidence of 90%.
4. The provider finalizes sending the vital sign and closes the app by calling `(svs-finish)`.
   * Alternatively, the provider can cancel the measurement and return to the requester by calling `(svs-cancel)`.
   * Alternatively, the provider can open a confirmation dialog box by calling `(svs-confirmationdialog "Measure finished. Send data?" "OK" "Cancel")`, which will call the equivalent of `svs-finish` if OK is pressed. Note that this is an Android dialog box.