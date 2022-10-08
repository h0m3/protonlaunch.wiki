This guide will help you install Epic Games using protonlaunch

# Download Epic Gamer Launcher installer

The [Epic Games](https://store.epicgames.com/) webpage will download the Windows version of the installer even if you're downloading from Linux. So just go to the [Epic Games](https://store.epicgames.com/) page and download the msi installer.

# Installing the Epic Gamer Launcher

Remember to setup your own [prefix](https://github.com/h0m3/protonlaunch/wiki/Prefixes) before installing the Epic Launcher. The commands below wont include any prefix.

Assuming your installer is in your Home Downloads folder, use the follow to start the Epic Launcher Installer `protonlaunch "${HOME}/Downloads/EpicInstaller-14.2.1.msi"`

The specific version *14.2.1* may change by the time you're reading this, you should change if necessary.

![image](https://user-images.githubusercontent.com/3425853/194726912-23969a39-c5aa-4a0e-a7c5-e3c926e08678.png)

Different from Windows once the msi finished it wont open the Epic Launcher automatically, you have to call it manually. If you've installed it in the default directory you should be able to call it by `protonlaunch "C:\\Program Files (x86)\\Epic Games\\Launcher\\Portal\\Binaries\\Win32\\EpicGamesLauncher.exe"`

After the update completes you can login into your Epic account and see your library / store

![image](https://user-images.githubusercontent.com/3425853/194727019-0bf5b871-9989-469c-9684-c14c2c1e29e3.png)

# Opening the launcher (again?)

Before you install your game you should close the Epic Gamer Launcher and reopen it with the command `protonlaunch "C:\\Program Files (x86)\\Epic Games\\Launcher\\Portal\\Binaries\\Win64\\EpicGamesLauncher.exe"`

That is because the msi only install a small package that actually downloads the full launcher later, thats why the first time you run you see the "Updating" Window. The command `protonlaunch "C:\\Program Files (x86)\\Epic Games\\Launcher\\Portal\\Binaries\\Win64\\EpicGamesLauncher.exe"` can be used for all subsequent launches of the Epic Games Launcher.

# Installing games

Now you can start downloading your favorite game, the install process should be the same as you're expecting on a Windows machine. Choose the title and follow the installation assistant.

Both your library and the store page seems to work without issues.

![image](https://user-images.githubusercontent.com/3425853/194727246-dbfe1f4b-1bb1-4940-9a95-594391607885.png)

# Disabling notifications

Before you run your game I recommend you to disable the Epic Games notification. On proton the notification can stick above all other windows (including the game itself) and can get in the way of your gameplay.

For that, go into Epic Settings, scroll down to *Desktop Notifications* and unmark *Show Free Games Notifications* and *Show News and Special Offer Notifications*

# Running your game

As of right now you can just click in the *Launch* button under your game and start playing

A note on compatibility: Although the Epic Launcher works fine thats not applicable for every game, some games wont run or have features disabled. The best places to check compatiblity with the game you wanna play are the [ProtonDB](https://www.protondb.com/) database and the Wine [AppDB](https://appdb.winehq.org/) database, both of which are maintained by volunteers and your experience may be different than the reports.

