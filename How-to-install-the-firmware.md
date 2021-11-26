## Manual install  

1. Insert a blank and MBR, FAT32 and 4069 allocation unit formatted µSD in your PC/Mac
2. Copy the .bin file to the root of the card
3. Ensure that the name of the file was not previously used to update the printer.
   If necessary, rename the file.
4. Turn off the printer, disconnect any USB cable and insert the µSD card.
5. Turn on the printer, the upgrade firmware process will start automatically.
6. The display will be blank until the upgrade is finished (about of 15 seconds).
7. If you are upgrading from the original firmware or other fork, please restore
   defaults.
8. Make the PID adjust and put the other calibration parameters
   
If your display remains blank try with other µSD card, format it to MBR, FAT32
and 4069 allocation unit and put in a **renamed** .bin file.
Upgrade the display firmware is **not mandatory** for this release.  

https://user-images.githubusercontent.com/2745567/143180943-f69f5967-34c1-421f-86a1-466ecccab97d.mp4

If you did change the DWIN_SET before and got a display as this:  
  
![Incompatible DWIN_SET](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/display%20assets/Incompatible_DWIN_SET.jpg)  

Then you need to update to a **compatible** display firmware and DWIN_SET assets. You will find the instructions to download and install the `display assets` from here: https://github.com/mriscoc/Marlin_Ender3v2/tree/Ender3v2-Released/display%20assets

## Remote install  
If you have Octoprint, install the plugin [Firmware Updater](https://plugins.octoprint.org/plugins/firmwareupdater/), with this plugin you be able to transfer and flash the firmware automatically. Check the [requisites](https://github.com/OctoPrint/OctoPrint-FirmwareUpdater/blob/master/doc/marlinbft.md) of the plugin.  
  
![](https://raw.githubusercontent.com/mriscoc/Marlin_Ender3v2/Ender3v2-Released/screenshots/octoprint-firmware-update.jpg)

[![Watch the video](https://img.youtube.com/vi/Zv4aY6ALNLk/0.jpg)](https://youtu.be/Zv4aY6ALNLk)


<https://youtu.be/Zv4aY6ALNLk>
