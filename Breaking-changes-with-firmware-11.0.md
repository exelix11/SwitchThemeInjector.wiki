Firmware 11.0 added a new Switch Online applet button to the home menu. It is not part of the layout by default but it's enabled by the `RdtBase_SystemAppletPos.bflan` animation.

`RdtBase_SystemAppletPos` Will make all the applet buttons visible and shift them to the right so they're centered.

Since version 2.6 of the theme installer a flag called `HideOnlineBtn` (`Emulate 10.X layout on 11.0` in the layout editor) has been added to json layouts.


When this flag does not exist (old layouts) or it's set to true the theme installer will automatically remove RdtBase_SystemAppletPos, this makes all old layouts work as expected on 11.0 and makes developing layouts that work on all firmwares easier.


When the flag is set to false the animation is partly disabled. It will show the new button but will not shift the applet buttons, that will have to be done manually with the json. The reason for this is to make layouts more portable across firmwares, this behavior may change in case of issues.