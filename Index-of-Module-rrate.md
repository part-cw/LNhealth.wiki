# Module: [rrate](../blob/master/modules/rrate)
Module for measuring and confirming respiratory rate.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rrate-init x y w h store cancelproc doneproc)](rrate-init) | Initializes the Respiratory Rate module graphics |
| [(rrate-run t)](rrate-run) | Render the rrate display and handle inputs |
| [(rrate-reset)](rrate-reset) | Resets the display back to the cleared tap page |
| [(rrate-store-clear)](rrate-store-clear) | Clears the data saved in the external store |

The next few functions are used to set/get internal flags to turn on or off certain features.

| Function | Flag and Default | Short Description |
|----------|------|-------------------|
| [(rrate-use-settings use?)](rrate-use-settings) | rrate:no-settings? #f | Displays the settings button on the first page; default is to display settings |
| [(rrate-use-language-settings use?)](rrate-use-language-settings) | rrate:no-language? #f | Allows setting the language of the app; default is to allow |
| [(rrate-set-mute-headset mute?)](rrate-set-mute-headset) | rrate:muteheadset #f | Mutes the volume (e.g. during breathing); default is not muted |
| [(rrate-is-muted-headset)](rrate-is-muted-headset) | | Gets whether volume is muted |
| [(rrate-set-oneminute oneminute?)](rrate-set-oneminute) | rrate:oneminute #f | Records taps for one minute instead of using the tap number and consistency to determine when to stop; default is to use the consistency algorithm |
| [(rrate-set-timeonbuttondown onbuttondown?)](rrate-set-timeonbuttondown) | rrate:timeonbuttondown? #f | Records timestamps for taps on button down rather than on button up; default is on button up |