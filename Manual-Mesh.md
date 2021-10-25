## How to make the Manual Mesh

In latest version it is possible to launch the manual mesh from the screen, it
automatically preheats the bed and allows you precisely adjust Z and go to the
next point. Do not forget to save the mesh at the end.

Put in the start Gcode script of the slicer (Cura, Simplify, Prusaslicer,
Superslicer, etc.) after the `G28` the commands:

```
G28 ; Home all axes
M501 ; Get data from eeprom.
M420 S1 Z2 ; Use mesh level upto 2 mm
```
[![Watch the video](https://img.youtube.com/vi/vcxM7-VK44k/maxresdefault.jpg)](https://youtu.be/vcxM7-VK44k)
<https://youtu.be/vcxM7-VK44k>
