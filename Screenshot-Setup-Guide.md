<table align="center"><tbody><tr><td align="center"><strong>This is a guide on how to set up Assetto Corsa for making screenshots.</td></tr><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022446-23e431ab-c7c2-4dc3-94c3-bd96998246a7.png"></td></tr></tbody></table>

### Install Content Manager (CM)
<table align="center"><tbody><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022440-c76402df-9511-4533-9a10-4ed08e7bfe72.png"></td></tr><tr><td align="center">1. Go to Content Manager [GitHub Releases][1] and look for a release with the *Latest release* tag, then download its ZIP file.</td></tr><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022441-a1aa03dc-0dc4-47fa-b68c-34f0d3dda11b.png"></td></tr><tr><td align="center">2. Unzip the ZIP file in the Downloads folder.</td></tr></tbody></table>

### Install Custom Shaders Patch (CSP)
<table align="center"><tbody><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022444-a0af16be-f587-4f74-ac6d-ed82681aa44c.png"></td></tr><tr><td align="center">1. Download Custom Shaders Patch through Content Manager.</td></tr><tr><td align="center"><img src="https://user-images.githubusercontent.com/90503800/138022445-149426c8-daa8-4b6d-a30d-889931d2b36c.png"></td></tr><tr><td align="center">2. Click the most recent version to update CSP.</td></tr></tbody></table>

> CM initially downloads the *recommended*  CSP version, which is typically outdated. Disregard the flags next to the version numbers, as they are inaccurate for describing CSP version stability. Ask in the [CSP Discord][2] server whether a CSP version is suitable for making screenshots.

### Install Sol WeatherFX

1. Download Sol through [RaceDepartment][3]. Sol supports drag and drop installation with Content Manager. Use Sol "Install Guide" PDF to set up Sol.
2. Go to Sol Discord server and download the "AC Texture Color Corrections" pack in `#ac-color-corrections`.

> For Sol troubleshooting, ask in the [Sol Discord][4] server. The Sol Discord server does have experimental versions, which are not released on RaceDepartment. Using an experimental Sol version will not negatively impact filter functionality.

### Install Filters and Files
Most filters have support for drag and drop installation with Content Manager. For manual installation, go to Assetto Corsa's Steam file directory (do not use the AC directory in Documents) and drag the following files into their respective location:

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

Video presets change Assetto Corsa video settings and CSP presets change Custom Shaders Patch settings. It is recommended to have separate CSP and Video presets for high FPS and high graphics. For optimal filter performance, consult the filter's author for video and CSP presets. Refer to [Install Filters and Files](#install-filters-and-files) for preset installation.

___
## In-Game Workflow
Prerequisite information for making screenshots:
* Do not use Assetto Corsa's `PHOTO MODE`; Only use CSP Photo app.
* Screenshots must be made **in-game** with `REPLAY MODE`.
	- Motion shots are not possible without Replay mode
	- CSP graphical features do not work in AC Showroom

There are two free roam cameras which are activated by pressing F5 and F7 key. F5 camera directly links the camera to the car, while F7 camera is unlinked from the car. Both cameras have different movement and controls. It is recommended to use F7 camera rather than F5 camera.

<h4 align="center">Camera Controls</h4>

<table align="center"><thead><tr><td align="center"><strong>Movement</strong></td><td align="center"><strong>F5 Camera</strong></td><td align="center"><strong>F7 Camera</strong></td></tr></thead><tbody><tr><td align="center">Roll</td><td align="center">WASD</td><td align="center">Arrow keys</td></tr><tr><td align="center">Up/Down</td><td align="center">C/Z</td><td align="center">Page Up/Page Down</td></tr><tr><td align="center">FOV</td><td align="center">Numpad +/-</td><td align="center">Scroll wheel Up/Down</td></tr><tr><td align="center">Speed</td><td align="center">Shift/Tab</td><td align="center">Ctrl/Shift</td></tr><tr><td align="center">Focus Camera<br>(focus on mouse cursor)</td><td align="center" colspan="2">Ctrl and Left Mouse Button or End key only</td></tr></tbody></table>


[1]: https://github.com/gro-ove/actools/releases "GitHub Repository"
[2]: https://discord.gg/SWryb5V "Discord Invite"
[3]: https://www.racedepartment.com/downloads/sol.24914/ "RaceDepartment"
[4]: https://discord.gg/7YVrS4ydaA "Discord Invite"