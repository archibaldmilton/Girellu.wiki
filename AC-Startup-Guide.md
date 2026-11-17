<table align="center"><tbody><tr><td align="center"><strong>This is a guide on how to set up Assetto Corsa.</td></tr><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022446-23e431ab-c7c2-4dc3-94c3-bd96998246a7.png"></td></tr></tbody></table>

### Install Content Manager (CM)

|![latest](https://user-images.githubusercontent.com/90503800/151738875-e3363906-4820-46fc-9c3e-2da65ece8c62.png)|
|:---:|
|1. Go to Content Manager's [repository][1] and download its ZIP file with the "Latest" tag.|
|![folder](https://user-images.githubusercontent.com/90503800/138022441-a1aa03dc-0dc4-47fa-b68c-34f0d3dda11b.png)| 
|2. Unzip the ZIP file in the download folder.|

### Install Custom Shaders Patch (CSP)

<table align="center"><tbody><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022444-a0af16be-f587-4f74-ac6d-ed82681aa44c.png"></td></tr><tr><td align="center">1. Download Custom Shaders Patch through Content Manager.</td></tr><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022445-149426c8-daa8-4b6d-a30d-889931d2b36c.png"></td></tr><tr><td align="center">2. Click the most recent version to update CSP.</td></tr></tbody></table>

CM initially downloads the *recommended*  CSP version, which is typically outdated. Ignore the flags next to the version numbers, as they are inaccurate for describing CSP version stability. Ask in the [CSP Discord][2] server whether a CSP version is suitable for making screenshots.

### Install Sol WeatherFX

1. Download Sol through [RaceDepartment][3]. Sol supports drag and drop installation with Content Manager. Use Sol "Install Guide" PDF to set up Sol.
2. Go to Sol Discord server and download the "AC Texture Color Corrections" pack in `#ac-color-corrections`.

> For Sol troubleshooting, ask in the [Sol Discord][4] server. The Sol Discord server does have experimental versions, which are not released on RaceDepartment. Using an experimental Sol version will not negatively impact filter functionality.

### Install Filters and Files

Most filters have support for drag and drop installation with Content Manager. For manual installation, go to Assetto Corsa's Steam file directory (don't use the AC directory in Documents) and drag the following files into their respective location:

#### AC Directory

```
└───assettocorsa
    ├───extension
    │   └───weather - # Unzip WFX.ZIP here
    └───system
        └───cfg
            └───ppfilters - # Put filter .INI here
                └───sol_custom_configs - # Put filter .LUA here
```

#### Navigating to Local App Data

1. Press Windows + R
2. Type in %localappdata% and click OK.
```
└───AppData
    └───Local
        └───AcTools Content Manager
            └───Presets
                ├───Custom Shaders Patch Presets - # Put CSP settings .INI here
                └───Video Settings - # Put video settings .cmpreset here
```

___
## File Setup

<table align="center"><tbody><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022442-13e58b1f-8c96-4db3-af06-2653ef20f48f.png"></td></tr><tr><td align="center">Tick "Allow free camera," untick "Orbit mode for F5 Camera," and select PNG in "Screenshots format."</td></tr></tbody></table>

"assettocorsa.ini" must be set read-only to prevent CM from reverting its original settings. To do this, follow the steps below:
1. Navigate to `\assettocorsa\system\cfg` (the game file directory, not the document directory.)
2. Open "assettocorsa.ini"
3. Change the following parameters in the file:

<table align="center"><thead><tr><td align="center"><strong>Original</td><td align="center"><strong>Modified</td></tr></thead><tbody><tr><td>[SCREENSHOT]<br>FORMAT=JPG</td><td>[SCREENSHOT]<br>FORMAT=PNG</td></tr><tr><td>[CAMERA]<br>ALLOW FREE CAMERA=0</td><td>[CAMERA]<br>ALLOW FREE CAMERA=1</td></tr></tbody></table>

### Game Settings (Video and CSP preset)

Video presets change Assetto Corsa video settings and CSP presets change Custom Shaders Patch settings. It is recommended to have separate CSP and Video presets for high FPS and high graphics. For optimal filter performance, ask the filter's author for video and CSP presets. Refer to [Install Filters and Files](#install-filters-and-files) for preset installation.

___
# Force Feedback (FFB) and Pedal Settings

#### Notes

* Avoid FFB excessive clipping
	- Check clipping with an app that displays FFB forces, usually it is the 4th gray bar in a pedals display. The gray bar will turn red once it is filled up, indicating clipping.
	- Ephemeral clipping is OK; e.g., driving over an unusually large dip or crest.
* Do not use FFBClip app, it is an app made with flawed logic.

#### Prerequisite Settings

* AC FFB settings
	* Turn off all of "Effects" and "Miscellaneous" settings
		* Effects sliders start from a baseline of 100%, which is 0% in the slider. For example, having a slider at 23% would amplify the effect into 123% in total.
* CSP FFB Tweaks:
	* Turn on "More physically accurate gyro implementation."
	* For non-direct-drive wheels, and especially geared wheels, turn on "Range compression assist" in CSP FFB Tweaks.
		* It is recommended to not adjust "Range compression" (default value is 100%).

## FFB Settings for Wheel Types

#### Logitech/Geared Settings

* Use 50-70% gain to avoid excessive clipping
	* You can set a static baseline of 100% gain instead and then tweak the gain via numpad +/- on a per-car basis.
* FFB post-processing is optional
	- If you do use this option, make your own LUT with [WheelCheck](https://github.com/archibaldmilton/Girellu/files/9386275/WheelCheck_1_72.zip "WheelCheck_1_72.zip"). Then convert the output CSV file with [Steering Wheel Master](https://github.com/Luke460/steering-wheel-master), a CSV to LUT processor.
	
#### Thrustmaster/Belt Settings

* Use 60-80% gain to avoid excessive clipping
	* You can set a global baseline of 100% gain instead and then tweak the gain via numpad +/- on a per-car basis.
* Belt wheels are nearly linear in forces, so they have little improvement from FFB post-processing.

#### Direct Drive Settings

* AC FFB settings:
	* FFB gain: \
	 \
	```Target sustained steering force (nm) / Peak torque (nm) = FFB gain (%)```
	
		* Road cars on average output 6-7 nm during cornering. For example, the formula would follow as so for a 50 nm wheel: ```6.5 nm / 50 nm = 13%```.
		* These calculations are not absolute and should be used as a reference point if there was a need for adjustment.

* CSP FFB Tweaks:
	- Turn on output real steering forces to wheel and set the peak torque according to wheel base specification. Do not turn on "Override car setting."
* Wheel Base Software (road car style):
	- 100% Strength/Torque
	- 60-30% Friction (requires adjustment)
	- ~20% Damping
	- 0% inertia

## Pedal Settings

Pedals for the most part do not require much adjustment in general. However, additional setup is needed for load cell pedal sets as more car mods have configured CSP FFB Tweaks for their brakes.

#### Potentiometer sensor pedals:

* AC FFB settings:
  - Brake gamma: 2.4 (default)
    * If the brake pedal stack is changed from stock configuration, adjustment may be necessary to ensure linearity, e.g., a stiffer brake pedal that travels less may want lower gamma according to your preference and vice versa
  - Throttle and clutch gamma: 1.0
  - Do not add deadzones unless potentiometer sensors show erroneously high sensitivity with minimum input
* CSP Real Feel is not needed since they are not designed to work with potentiometer brake pedals

#### Load cell sensor pedals:
> Assuming the pedal set use hall effect sensors for throttle and clutch

Note: All forces are *measured at the brake pedal face* (in kgf), which is **not the same** as what the load cell sensor indicates. Load cell pedal sets will more than likely need to have its motion ratio measured to ensure correct FFB Tweaks values. An exception may be the Thrustmaster T-LCM pedal set, where its brake pedal has a 1:1 ratio between the pedal face and the load cell sensor.

```(Distance between brake pedal face and brake pedal pivot) / (Distance between load cell sensor and brake pedal pivot) = Motion Ratio```

* AC FFB settings:
  * Ensure all pedal gamma including the brake pedal are set to 1.0, do not use 2.4 brake gamma
  * Do not use any deadzone
* CSP FFB Tweaks:
	- Max percentage without data is set to user preference, setting a general value such as at n% is 70 or less kgf at pedal face will provide lee-way for per-car adjustment in-game
	- Max pedal force:\
	\
	```Max load cell sensor force (kgf) / Motion Ratio = Max pedal force (kgf)```

[1]: https://github.com/gro-ove/actools "GitHub Repository"
[2]: https://discord.gg/SWryb5V "CSP Discord Invite"
[3]: https://www.racedepartment.com/downloads/sol.24914/ "RaceDepartment"
[4]: https://discord.gg/7YVrS4ydaA "Sol Discord Invite"
