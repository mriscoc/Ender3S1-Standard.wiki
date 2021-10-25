Place the 3D/BLTouch following this guide:
   
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/BLTouch_position.png)

The retracted push-pin of the probe must be higher than the tip of the nozzle,
and when the probe is deployed, the push-pin must be lower.
   
Connect 3DTouch/BLTouch to the 5pin Probe port on the Ender 3v2 board as
indicated on (https://marlin.crc.id.au/images/bltouch_hookup_ender3_v2.jpg).
It is not necessary to disconnect the z-endstop.   

![](https://marlin.crc.id.au/images/bltouch_hookup_ender3_v2.jpg)

The NOZZLE_TO_PROBE_OFFSET X and Y values are defined for the support:
<https://www.thingiverse.com/thing:4605354> use M851 or the
[**Probe Offset menu**](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Probe-Offsets-menu)
on Advanced Settings to change according to your support, do not forget to save with M500.
For the indicated support the z-offset is about of -1.7 mm for the stock glass
bed and about of -3.5 for flex thin bed, but you need to adjust it according
to your setup.  

## Tutorials to get the z-offset: ##
Steps to set the Z Offset:
1. Level the bed with the leveling knobs, Menu Prepare / Manual Leveling (Bed tramming)
1. Menu Prepare / Auto home
1. Menu Prepare / Move Axis / Z &larr; 0.0
1. Menu Prepare / Probe Z Offset

* <https://www.youtube.com/watch?v=y_1Kg45APko>
* <https://www.webcarpenter.com/blog/162-3D-Print---How-to-calibrate-Z-offset-with-a-BLTouch-bed-leveling-probe-sensor>

**Put in the start Gcode script of the slicer (Cura, Simplify, Prusaslicer, Superslicer, etc.) after the `G28` the commands:**
```
G28 ; Home all axes
M420 S1 Z2 ; Use mesh level upto 2 mm
```
>  **Note**: if you have your printer connected to Octoprint, and you try to print a g-code with the `M420` without 
a valid mesh you can get an `M112` error. Please follow [this guide](https://github.com/mriscoc/Marlin_Ender3v2/wiki/Octoprint#error-handling)
to change the error handing in Octoprint.  
   
[![Watch the video](https://img.youtube.com/vi/qzYJC2AHbW8/maxresdefault.jpg)](https://youtu.be/qzYJC2AHbW8)

<https://youtu.be/qzYJC2AHbW8>

## Notes about CR-Touch
After checking it seems that the CR-Touch is not totally compatible with the HS mode, feed rate and the timings that this firmware uses for large mesh. If you have problems increase the value of the Z feed rate to 960 mm/min or disable the HS mode in the menu /Control/Advanced Settings/Probe Settings. https://github.com/mriscoc/Marlin_Ender3v2/issues/116