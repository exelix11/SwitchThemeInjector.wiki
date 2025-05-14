# Changes in 20.0

20.0 introduced new applet icons and broke most layouts available at the time of release.

Installing a non-compatible theme on version 20.0 will produce a result such as this:
![](https://github.com/user-attachments/assets/8ada66b6-4d31-4332-9c21-f7f5eef9ebde)

# Fixing old layouts

As for previouos firmware with breaking changes we implemented some hot patching of old layouts by hardcoding using the [`NewFirmFixes` class](https://github.com/exelix11/SwitchThemeInjector/blob/master/SwitchThemesCommon/NewFirmFixes.cs)

The nxtheme format was extended with a new property called `TargetFirmware` with values indicating the firmware of the source layout when the json was created. This field can only have a [specific range of values](https://github.com/exelix11/SwitchThemeInjector/blob/master/SwitchThemesCommon/FirmwareDetection.cs#L9) that represents the "compatibility level" of that firmware until the next one that brings breaking changes.

When installing a layout that doesn't have the `TargetFirmware` field, it is assumed to be intended for 11.0. In that case the theme installer will try to "downgrade" the home menu `rdtbase` layout to be as similar as possible to the one in 19.0, this is enough to make most layouts work fine.
Additionally some specific popular layouts will be upgarded in place with some fixes [hardcoded in the source](https://github.com/exelix11/SwitchThemeInjector/blob/master/SwitchThemesCommon/NewFirmFixesJsons.cs).

# Making new layouts

If you're making custom layouts, this firmware will mark a compatibility breaking point. All layouts made before 20.0 will work mostly fine on 20.0 except that the home menu will lack the new applet buttons.

If you wish have the new applets in your themes you will need a layout that targets 20.0 specifically. In this case it will only show up fine on 20.0 since older on firmware versions they will have empty space in place of the new icons.

It is still possible to make layouts that display properly on every firmware but they must not move the individual icons in the `N_System` pane. You can scale and move around the `N_System` pane itself.

If you made a custom theme for 20.0 before the 2.8 release it might not work well anymore due to the compatibility fixes applied during install, you will have to diff the layout again using the just released update for the [layout editor](https://github.com/FuryBaguette/SwitchLayoutEditor/releases)

You can read the full discussion in the relevant [issue thread](https://github.com/exelix11/SwitchThemeInjector/issues/156)