# Module: [sharevitalsigns](https://github.com/part-cw/LNhealth/blob/master/modules/sharevitalsigns)

Module for sharing vital signs such as heart rate, respiratory rate, SpO2, or temperature between different apps. See ["Sharing Vital Signs between mobile phone applications"](https://www.ncbi.nlm.nih.gov/pubmed/25570781) and the [ShareVitalSigns repository](https://github.com/part-cw/sharevitalsigns/wiki/ShareVitalSigns-library) for more details.

### Functions in this module:

| Function | Used by vital sign: | Short Description |
|----------|---------|-------------------|
| [(svs-pass-vitalsign value quality vital)](svs-pass-vitalsign) | Provider | Send a result of measured vital sign to the android runtime so it can be shared to other apps |
| [(svs-confirmationdialog msg ok cancel)](svs-confirmationdialog) | Provider | Open a dialog window to end measurement send vital sign and close app |
| [(svs-finish)](svs-finish) | Provider | Send vital sign and close app |
| [(svs-cancel)](svs-cancel) | Provider | Cancel measurement and return to requester |
| [(svs-get-vitalsign)](svs-get-vitalsign) | Provider | Ask for vital sign requested |
| [(svs-get-extras)](svs-get-extras) | Provider | Get extras sent by requester; returns a table |
| [(svs-register-vitalsign svs_sign)](svs-register-vitalsign) | Provider | Register a vital sign that can be provided |
| [(svs-request-vitalsign svs_sign . xargs)](svs-request-vitalsign) | Requester | Send an intent to request a given vital sign; `xargs` are extras sent as optional parameters marked by symbols |
| [(svs-retrieve-vitalsign svs_sign)](svs-retrieve-vitalsign) | Requester | Retrieve requested integral vital sign |
| [(svs-retrieve-vitalsign-string svs_sign)](svs-retrieve-vitalsign-string) | Requester | Retrieve requested string vital sign |
| [(svs-retrieve-vitalsign-quality svs_sign)](svs-retrieve-vitalsign-quality) | Requester | Retrieve quality measure or confidence value of requested vital sign. |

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

The optional parameters in `(svs-request-vitalsign sign . xargs)` must be preceded by one of the following keys, and the values that can be retrieved from the table returned by `(svs-get-extras)` are always mapped from one of the following keys:

| Key | Extra |
|-----|-------|
| `'state` | The state in which the provider should start (see below) |

`svs_state` in `(svs-request-vitalsign sign 'state svs_state)` and the value of `(table-ref (svs-get-extras) 'state)` must be one of the following defined constants:

| SVS State | Value | Description |
|-----------|-------|-------------|
| `VITALSIGN_STATE_NEW`    | 1 | Tells the provider to start up in its initial state, discarding any previous measurements. |
| `VITALSIGN_STATE_RESUME` | 2 | Tells the provider to resume its most recent state, showing the previous measurement. |

### Example workflow:
![](images/sharevitalsigns_example_workflow.png)
#### Requester actions
1. The requester states the vital sign it wishes to obtain and adds any extras by calling `(svs-request-vitalsign VITALSIGN_RR 'state VITALSIGN_STATE_NEW)` (in this example, it wants a respiratory rate, and it wants the provider to open up in a newly-initialized state).
2. The requester periodically polls `(svs-retrieve-vitalsign VITALSIGN_RR)` to see if the respiratory rate has been provided yet.

#### Provider actions
1. The provider states that it can provide a respiratory rate by calling `(svs-register-vitalsign VITALSIGN_RR)`.
2. *Optional:* The provider can check if a respiratory rate has been asked for by checking if `(eq? (svs-get-vitalsign) VITALSIGN_RR)`, and check if it should show its old values by checking if `(eq? (table-ref (svs-get-extras) 'state) VITALSIGN_STATE_RESUME)`.
3. When the provider has obtained a measurement of the respiratory rate, it passes the value along by calling `(svs-pass-vitalsign 16 90 VITALSIGN_RR)`, where in this example it is passing a respiratory rate of 16 breaths per minute with a confidence of 90%.
4. The provider finalizes sending the vital sign and closes the app by calling `(svs-finish)`.
   * Alternatively, the provider can cancel the measurement and return to the requester by calling `(svs-cancel)`.
   * Alternatively, the provider can open a confirmation dialog box by calling `(svs-confirmationdialog "Measure finished. Send data?" "OK" "Cancel")`, which will call the equivalent of `svs-finish` if OK is pressed. Note that these are native Android and iOS dialog/alert boxes.

<!--
The sequence diagramme was made using https://sequencediagram.org/ with the following source:
```
fontfamily Georgia
title Example ShareVitalSign Workflow
participantspacing equal
participant Requester
participant rSVS
participant pSVS
participant Provider
fontfamily monospace

#Requester-#tomato>rSVS:(svs-add-extras 'state svs-state)
#parallel
#note left of Requester#tomato:1.
#Requester<#tomato--rSVS:
#parallel off

entryspacing 2
Requester-#sandybrown>rSVS:(svs-request-vitalsign\n  svs-sign 'state svs-state)
entryspacing 1
parallel
rSVS->pSVS:startActivityForResult(Intent) / \nopenURL() with UIPasteboard
note left of Requester#sandybrown:1.
parallel off
Requester<#sandybrown--rSVS:

fontfamily Georgia
pSVS->>Provider:launch app
fontfamily monospace

parallel
entryspacing 2
Provider-#lightgreen>pSVS:(svs-register-vital-sign svs-sign)
fontfamily Georgia
note over Requester,rSVS:Requester continually polls for vital sign data 
fontfamily monospace
parallel off
parallel

entryspacing 1
note right of Provider#lightgreen:1.
pSVS--#lightgreen>Provider:
parallel off

entryspacing 2
Provider-#mediumturquoise>pSVS:(svs-get-vitalsign) or \n(svs-get-extras)
entryspacing 1
parallel
note right of Provider#mediumturquoise:2.
pSVS--#mediumturquoise>Provider:svs-sign or table with svs-state
parallel off

entryspacing 2
Provider-#lightskyblue>pSVS:(svs-pass-vitalsign \n  value quality svs-sign)
entryspacing 1
parallel
note right of Provider#lightskyblue:3.
pSVS--#lightskyblue>Provider:
parallel off

entryspacing 2
Provider-#royalblue>pSVS:(svs-finish), (svs-cancel), or \n(svs-confirmationdialog msg ok no)
entryspacing 1
parallel
note right of Provider#royalblue:4.
pSVS->rSVS: setResult(Intent) and finish() / \nopenURL() with UIPasteboard
parallel off
pSVS--#royalblue>Provider:

Requester-#plum>rSVS:(svs-retrieve-vitalsign\n  [-string, -quality] svs-sign)
parallel
note left of Requester#plum:2.
rSVS--#plum>Requester:value (int or string) or quality
parallel off
```
-->