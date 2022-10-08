Wine includes a battery of common commands to help you manage your prefix and applications. This commands aren't limited of protonlaunch not even proton, and will even work on pure wine. There's no need to install any application on your prefix.

# Wine Config

This is probably the most important configuration tool for wine and proton. It allows you to setup the Windows API used, allows you to map disk letters, allows you to override DLLs with custom versions and much more.

You can call it with `protonlaunch winecfg`

# Register Editor

Wine has a full registry editor very similar to the Windows Version. Just try `protonlaunch regedit`

# Control Panel

If you need to access a specific option that a application put in the control panel (looking at you Java), you can use `protonlaunch control` to open a simulation of the control panel. This is most useful for tird party applications since most settings are stored in `winecfg`

# Command Prompt

You can launch a command prompt similar to Windows Command Prompt running `protonlaunch cmd`. It also includes a battery of standard commands such as `reg` and `robocopy`.

# Internet Explorer

To improve compatiblity wine / proton ships with a stripped down browser based on the Gecko Engine to replace Internet Explorer. I don't see anyone using it as a daily driver but its available for compatiblity reasons. Try `protonlaunch iexplore`

# Notepad

Like iexplore wine also bundles a version of the notepad. Try `protonlaunch notepad`.

# Windows Explorer

There is a simplified version of the Windows Explorer that allows file picking by applications but it also may be useful in very specific scenarios. Also available at `protonlaunch explorer`

# Task Manager

Although its far simpler to kill the entire wine enviornment using `wineserver -k` you can run a simplified task makager with `protonlaunch taskmgr`

# Program Uninstaller

Although the recomendation is to create a brand new prefix wine has a equivalent of "Add or remove programs", the uninstaller that can be called with `protonlauch uninstaller` and it allows for uninstalling software under that prefix.

# Wineboot

If you want just to bootstrap your prefix and dont wanna call any application wine presents to you wineboot. Its what `protonlaunch` calls to initialize a new prefix and wont do anything besides setup a new prefix.

# WordPad

Wine has a compatible Wordpad built-in. You can call it with `protonlaunch write`.

# Mine Sweeper

This one I have no idea why it exists but its present since the dawn of wine. Wine has a application called winemine which is a clone of the Minesweeper game for windows.

You can call it with `protonlaunch winemine`