This guide will help you install the Ubisoft Connect through protonlaunch

# Download Ubisoft Connect

The [Ubisoft](https://ubisoftconnect.com/en-US/) webpage will download the Ubisoft Connect for Windows even on a Linux browser. You can go to the [Ubisoft Connect](https://ubisoftconnect.com/en-US/) page and click *Download for PC* to download the installer executable.

# Installing Ubisoft Connect

Remember to setup your own [prefix](https://github.com/h0m3/protonlaunch/wiki/Prefixes) before installing Ubisoft Connect. The commands below wont include any prefix.

Assuming your installer is in your Home Downloads folder, use the follow to start the Ubisoft Connect installer `protonlaunch "${HOME}/Downloads/UbisoftConnectInstaller.exe"`

![image](https://user-images.githubusercontent.com/3425853/194729168-421eccc6-34a9-4052-b8dc-de881f0326fb.png)

After the installation process is done Ubisoft Connect will open and ask for your login credentials and after entering your store page and library will show up.

## Buggy UI

The Ubisoft Connect UI is buggy on Linux, its totally usable but it has some graphical glitches

![image](https://user-images.githubusercontent.com/3425853/194729182-edc2965e-2fb4-4c4c-8366-79f522f0637b.png)

## Opening the store again

Once you close Ubisoft Connect there wont be a obvious way to open it again. But you can easily open it again using `protonlaunch "C:\\Program Files (x86)\\Ubisoft\\Ubisoft Game Launcher\\UbisoftGameLauncher.exe"`

# Installing games

Now you can start downloading your favorite game, the install process should be the same as you're expecting on a Windows machine. Choose the title and follow the installation assistant.

![image](https://user-images.githubusercontent.com/3425853/194729298-2c7847b4-2a9c-446b-839c-a9302d62163c.png)

# Running the game

As of right now you can just click in the down arrow and use the *Play* button under your game and start playing

## Launching the game directly

Sometimes you want to launch your game directly without first opening Ubisoft Connect and there's a trick to do just that. Open Ubisoft Connect, go to the down arrow on the bottom of your game and select *Create desktop shortcut*.

Then go to `your-prefix/pfx/drive_c/users/steamuser/Desktop`. A `.url` file with the name of your game should be present. If you open that file with your text editor of preference you should see two lines

![image](https://user-images.githubusercontent.com/3425853/194730071-21c7d465-14f2-48e6-b57c-2e70881e368f.png)

The line that interest us is the one with `URL`. Copy everything to the right of the equal sign. In this example `uplay://launch/4553/0` and you can use that as a protonlaunch parameter to open ubisoft connect and launch your game directly. For example `protonlaunch uplay://launch/4553/0`

## Compatibility

Although Ubisoft Connect works fine thats not applicable for every game, some games wont run or have features disabled. The best places to check compatiblity with the game you wanna play are the [ProtonDB](https://www.protondb.com/) database and the Wine [AppDB](https://appdb.winehq.org/) database, both of which are maintained by volunteers and your experience may be different than the reports.