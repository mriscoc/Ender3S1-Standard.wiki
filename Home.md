# Welcome to the best Ender 3v2 firmware
This is a professional and optimized firmware for Ender 3v2 3D printers. It is based upon original Marlin repository and has many improvements from the bugfix branch. You can get the latest version here: https://github.com/mriscoc/Marlin_Ender3v2/releases/latest.

There are two main versions:

- **Manual Mesh**: if you have the printer near to stock then use this version.
- **BLTouch**: use this version if you installed the 3D/BLTouch level sensor.

If you are an advanced user, you can get the last experimental version at the Telegram firmware group: https://t.me/Ender3v2_Firmware where we test the firmware and has new features added. When this version gets tested enough is renamed to BETA and is available to be tested by anyone, at this time, the previous BETA is released as Ender3v2. 5x5 and 3x3 references are about of the number of points in the leveling mesh. 422 refers to the mainboard version 4.2.2, and 427 is for the 4.2.7 mainboard version.   

<img src="https://cdn.shopify.com/s/files/1/0046/3781/8929/files/1-11.jpg" width="320" height="320" />

You can download the __latest binaries__ from the assets at the bottom of the __[release page](https://github.com/mriscoc/Marlin_Ender3v2/releases/latest)__

To know if you have the last release go to the info page in the display of your printer and compare the release build date with the name of the binary file. The filename follows the convention:  
  
**Manual mesh version:** Ender3v2-422-ManualMesh5x5-**YYYYMMDD-HHMMSS**.bin  
**3D/BLTouch version:**  Ender3v2-422-BLTouch5x5-**YYYYMMDD-HHMMSS**.bin
  
Where YYYYMMDD-HHMMSS indicates the date and time of the build. 

![](https://user-images.githubusercontent.com/2745567/112700517-58083380-8e5c-11eb-9b7a-419c111cb6e1.jpg)

This firmware can be easily upgraded using a µSD card or trough binary file transfer protocol.

# Firmware features

* Improved support for Manual Mesh and 3D/BLTouch
* 4.2.2, 4.2.7 Boards and V6 Volcano hotends support
* Power Lost recovery enable by default (M413)
* Manual leveling assistant 
* Long filename support with scroll
* Baby Z-Stepping
* Firmware Retract
* Advanced pause feature
* Configurable park-head position (default x=240 y=220)
* Filament change support
* Filament management (load/unload/park head) in prepare menu
* Print Flow on Motion and Tune menu 
* Home axis after motor disabling
* Fastest Z feed rate
* Live move for all motors but extruder
* Support for S-curve Acceleration
* Reboot printer item on control menu
* Increase extruder feedrate limit to 150 for BMG users
* Selectable runout sensor active state (LOW/HIGH)
* Support for µSD extensions
* PID popup with temperature plot
* Lock screen
* Editable physical dimensions
* Mesh viewer
* Assisted Bed Tramming
* Custom pre-heat
* Enable/disable beeps sound
* Two decimal positions for axis coordinates value
* PID moves the head to the center for more accuracy

### Manual mesh
* Assisted manual mesh leveling menu
* Selectable mesh points from 2x2 to 7x7
* Mesh viewer

### 3D/BLTouch
* Safe Probe Z-Homing
* Bed auto level
* High speed probe
* Retry bed level on error
* Mesh viewer
* Assisted tramming
* Selectable mesh points from 2x2 to 7x7

Use the 2x2 mesh for first level you bed!

<a href="https://youtu.be/qzYJC2AHbW8"><img src="https://img.youtube.com/vi/qzYJC2AHbW8/maxresdefault.jpg" width="640" height="400" /></a>  
  
### G-Codes enhanced support
* Filament Load Unload G-codes (M701/M702)
* Support for M600 filament change
* Support for G-code M117 messages
* Enable M575 change baud rate by G-code
* Extended M75 with filename support, use M75 {{ event.name }} in g-code script
* Enable ARC and 'P' parameter to specify complete circles (G2/G3)
* G35 support
* M155 Geometry report
* Support for special nonstandard Creality C G-Codes
* Implemented C11 En Rn Gn Bn gcode for colorize UI elements
* Added enhanced C12 g-code to get the bed z-value of a given X, Y point with a probe

<img src="https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/2.0.x/themes/Select_Colors.jpg" width="270" height="480" /> 

### Advanced settings menu
* Home XYZ offsets menu
* Probe offsets menu (BLTouch version)
* Customizable park-head position
* Customizable bed size and z heigh up to 999 x 999 x 999
* Launch PID for nozzle and bed with graphical feedback
* Filament run-out sensor with active state setup (LOW/HIGH)
* Filament load and unload lengths menu items in run-out menu
* Power-loss recovery enable/disable option
* LCD Brightness control
* Select Color Sub Menu
* Beep/Sound enable/disable option
* Selectable mesh point (BLTouch version)
* Mesh viewer
* Lock screen

### Special Host print / Octoprint / Pronterface support
* High speed (250000 baud) serial communication
* In screen control of host printing (M73, M75-M77) 
* Display messages on status line (M117)
* Color change of UI elements for visual status report (C11)
* Binary file transfer for remote firmware upgrade
* List binary (.bin) files (M20) for flash firmware support with BFT
* Arc Welder Octoprint plugin support
* EEPROM Editor Octoprint plugin support
* Host action commands for filament runout
* Emergency Parser active
* Advanced OK

**Octoprint bed visualizer support**   

<img src="https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/Bed-visualizer.png" width="350" height="225" />

### Display enhancements
* Extended and fixed DWIN library
* Enhanced status messages
* Improved status bar with temperature, flow, fan, z-offset and xyz positions
* PID auto tune progress on display
* Leveling progress on display
* Boot screen for M997
* Transparent icons for better color theme adaptability

**A lot of additions and fixes from Bugfix development branch**

## More info on the wiki pages ##
- [**How to install the firmware**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/How-to-install-the-firmware)

- [**Octoprint settings**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Octoprint)

- [**How to make the Manual Mesh**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Manual-Mesh)

- [**How to install a 3D/BLTouch**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/3D-BLTouch)

- [**How to apply a color theme**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Color-Themes)

## Remarks ##
Please remember that it is a preliminary and bugfix release be careful.  
  
[<img src="https://www.paypalobjects.com/en_US/i/btn/btn_donateCC_LG.gif">](https://www.paypal.com/donate?business=85SPAAR6UZEE8&currency_code=USD)
