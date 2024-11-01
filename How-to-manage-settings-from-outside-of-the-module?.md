Nice to see you! You can check this wiki to toggle this module's functions.

## Current valid settings keys

These key-value pairs are saved in system settings.

| Key                                 | Values            | Description                                                        |
| :---------------------------------- | :---------------  | :----------------------------------------------------------------- |
| spsd_smart_pixels_enable            | 0 or 1            | Toggle the Smart Pixels                                            |
| spsd_smart_pixels_on_power_save     | 0 or 1            | Toggle the Smart Pixels on power save                              |
| spsd_smart_pixels_system_bars_shift | 0 or 1            | Toggle the system bars shifting                                    |
| spsd_smart_pixels_pattern           | Between 0 and 7   | Change the Smart Pixels pattern                                    |
| spsd_smart_pixels_shift_timeout     | Between 0 and 8   | Change the pixel shift timeout                                     |
| spsd_smart_pixels_dim               | Between 0 and 90  | Change the percentage of dim to apply on transparent pixels        |
| spsd_smart_pixels_bars_alpha        | Between 0 and 100 | Change the opacity of the system bars                              |
| spsd_smart_pixels_dim_drag          | 0 or 1            | Toggle the dim control when dragging your finger on the status bar |

**NOTE:** If you send an invalid data then its min/max values can be applied.

## Apply methods
- Apply by using `am` command

  `am broadcast -a com.android.systemui.action.SMART_PIXELS_REFRESH --ei spsd_smart_pixels_enable 0`