# Module: [rrate](../blob/master/modules/rrate)
Module for measuring and confirming respiratory rate.

### Functions in this module:

| Function | Short Description |
|--------|-------------------|
| [(rrate-reset)](rrate-reset) | Resets the display back to the cleared tap page |
| [(rrate-init x y w h store cancelproc doneproc)](rrate-init) | Initializes the Respiratory Rate module graphics |
| [(rrate-run t)](rrate-run) | Render the rrate display and handle inputs |
| [(rrate-store-clear)](rrate-store-clear) | Clears the data saved in the external store |
| [(rrate-use-settings use?)](rrate-use-settings) | Displays the settings button on the first page; default is true |
| [(rrate-use-language-settings use?)](rrate-use-language-settings) | Allows setting the language of the app; default is true |
| [(rrate-set-mute-headset mute?)](rrate-set-mute-headset) | Mutes the volume (e.g. during breathing); default is false |
| [(rrate-is-muted-headset)](rrate-is-muted-headset) | Gets whether volume is muted |
| [(rrate-set-oneminute oneminute?)](rrate-set-oneminute) | Records taps for one minute instead of using the tap number and consistency to determine when to stop |
| [(rrate-set-timeonbuttondown onbuttondown?)](rrate-set-timeonbuttondown) | Records timestamps for taps on button down rather than on button up; default is false |