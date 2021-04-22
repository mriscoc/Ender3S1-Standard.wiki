## How to apply a color theme

You can change the color of many UI elements going to the "Select color" sub menu in "Advances Settings" or loading a g-code file with special color commands, after change a color you must to save settings to the EEPROM to make it permanent.

```
;Default theme file
;
C11 E2  R1 G2 B1     ;Screen Background
C11 E3  R29 G49 B15  ;Cursor
C11 E4  R2 G9 B5     ;Title Background
C11 E5  R31 G63 B31  ;Title Text
C11 E6  R31 G63 B31  ;Text
C11 E7  R6 G29 B27   ;Selected
C11 E8  R7 G19 B10   ;Split Line
C11 E9  R31 G63 B31  ;Highlight
C11 E10 R0 G20 B20   ;Status Background
C11 E11 R31 G56 B15  ;Status Text
C11 E12 R6 G15 B8    ;Popup Background
C11 E13 R26 G53 B26  ;Popup Text
C11 E14 R30 G0 B15   ;Alert Background
C11 E15 R31 G56 B15  ;Alert Text
C11 E16 R31 G49 B9   ;Percent Text
C11 E17 R2 G7 B4     ;Bar Fill
;
M500 ;Save to EEPROM
M997 ;Reboot
```

![Theme_Red](https://user-images.githubusercontent.com/2745567/115130960-a622d980-9fb9-11eb-850c-6d30399ff690.jpg)
```
;Red Theme file
;
C11 E2  R15 G0 B0    ;Screen Background
C11 E3  R31 G50 B23  ;Cursor
C11 E4  R31 G0 B0    ;Title Background
C11 E5  R31 G63 B31  ;Title Text
C11 E6  R31 G50 B23  ;Text
C11 E7  R31 G50 B23  ;Selected
C11 E8  R31 G49 B9   ;Split Line
C11 E9  R31 G50 B23  ;Highlight
C11 E10 R31 G0 B0    ;Status Background
C11 E11 R31 G49 B9   ;Status Text
C11 E12 R6 G15 B8    ;Popup Background
C11 E13 R26 G53 B26  ;Popup Text
C11 E14 R30 G0 B15   ;Alert Background
C11 E15 R31 G56 B15  ;Alert Text
C11 E16 R31 G49 B9   ;Percent Text
C11 E17 R8 G7 B4     ;Bar Fill
;
C11 E0  ;Preview changes
```

![Theme_Green](https://user-images.githubusercontent.com/2745567/115130966-b20e9b80-9fb9-11eb-9c3a-9798843676d1.jpg)
```
;Green Theme file
;
C11 E2  R0 G20 B0    ;Screen Background
C11 E3  R0 G63 B0    ;Cursor
C11 E4  R0 G31 B0    ;Title Background
C11 E5  R31 G63 B31  ;Title Text
C11 E6  R18 G63 B10  ;Text
C11 E7  R0 G10 B0    ;Selected
C11 E8  R31 G49 B9   ;Split Line
C11 E9  R0 G63 B0    ;Highlight
C11 E10 R0 G31 B0    ;Status Background
C11 E11 R31 G63 B31  ;Status Text
C11 E12 R6 G15 B8    ;Popup Background
C11 E13 R26 G53 B26  ;Popup Text
C11 E14 R30 G0 B15   ;Alert Background
C11 E15 R31 G56 B15  ;Alert Text
C11 E16 R31 G49 B9   ;Percent Text
C11 E17 R0 G10 B0    ;Bar Fill
;
C11 E0  ;Preview changes
```
## Green Theme
![](https://github.com/mriscoc/Marlin_Ender3v2/raw/ba3d3d4c8289cd6f2fc4feae9e0e0138816d6646/themes/Blue.jpg)
```
;Green Theme file
;
C11 E2  R0 G20 B0    ;Screen Background
C11 E3  R0 G63 B0    ;Cursor
C11 E4  R0 G31 B0    ;Title Background
C11 E5  R31 G63 B31  ;Title Text
C11 E6  R18 G63 B10  ;Text
C11 E7  R0 G10 B0    ;Selected
C11 E8  R31 G49 B9   ;Split Line
C11 E9  R0 G63 B0    ;Highlight
C11 E10 R0 G31 B0    ;Status Background
C11 E11 R31 G63 B31  ;Status Text
C11 E12 R6 G15 B8    ;Popup Background
C11 E13 R26 G53 B26  ;Popup Text
C11 E14 R30 G0 B15   ;Alert Background
C11 E15 R31 G56 B15  ;Alert Text
C11 E16 R31 G49 B9   ;Percent Text
C11 E17 R0 G10 B0    ;Bar Fill
;
C11 E0  ;Preview changes
```


