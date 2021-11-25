This firmware allows to show a preview of g-codes that have a thumbnail
automatically embedded using a script in the slicer. **Warning!** if you send
the g-code file to the µSD using Octoprint, the thumbnail and any other
information additional to pure g-code will be stripped.

![g-code preview](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/thumbnail1.jpg)

For be able to generate g-code with thumbnail it is necessary to install
[Python](https://www.python.org/downloads/) and a script/plugin in your slicer

First download the **correct** script/plugin:  

* [Prusa/Super Slicer](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/prusa-superslicer/CreateHeaderAndThumbnail.py)
* [Cura](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/cura/CreateJPEGThumbnail.py)

Use right-click and select "**save link as...**"

## Install the script/plugin  

### For Prusa/Super Slicer

Save the downloaded script in a **known location**  
  
![Prusa 2](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/prusa-superslicer/prusasettings2.png)  
  
Write the location of your Python installation and script on the slicer
**Print settings / Output options:**  
  
![Prusa 3](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/prusa-superslicer/prusasettings3.png)  
  
Requires expert mode to be enabled in the upper right corner of the program to see the setting. In **printer settings / General** write 230x180 for the G-code thumbnails.
The firmware **only recognizes** thumbnails with a size of **230x180** pixel   
  
![Prusa 1](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/prusa-superslicer/prusasettings1.png)  
  
  
### For Cura
  
Close Cura and save the downloaded script in the **custom script folder** of Cura
inside of your user profile folder: `C:\Users\NameOfUser\AppData\Roaming\cura\...`,
**AppData** could be a hidden folder, therefore, you must to write it on the
address bar of the file explorer.
  
![Cura 1](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/cura/curacopyscript.jpg)  
  
Open Cura, go to menu open Extensions > Post Processing > Modify G-Code and press "Add a script", then select the script from the **post
processing plugin popup**   

![Cura 2](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/cura/curasettings1.png)  
   
The firmware **only recognizes** thumbnails with a size of **230x180** pixel, Pay attention to the name of the selected script `Create JPEG Thumbnail`  
  
![Cura 3](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/slicer%20scripts/cura/curasettings2.png)   

## Octoprint
If you want to see the generated thumbnail in Octoprint, you must to install the plugin [Slicer Thumbnails](https://plugins.octoprint.org/plugins/prusaslicerthumbnails/)  

![Slicer Thumbnails](https://plugins.octoprint.org/assets/img/plugins/prusaslicerthumbnails/screenshot_thumbnail.png)
