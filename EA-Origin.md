This guide will help you install Electronic Arts Origin trough protonlaunch

# Download Origin

When you try to download Origin from a Linux Browser the window wont show a Windows download option.

![image](https://user-images.githubusercontent.com/3425853/194766373-2293216d-127d-4806-b3cb-a7aed08a9726.png)

To circunvent that issue you need to use a [User agent switcher](https://www.online-tech-tips.com/computer-tips/what-does-a-browser-user-agent-switcher-do-what-are-its-advantages/) browser plugin, i've also did that and got the [direct link](https://www.dm.origin.com/download) to download origin for Windows.

# Installing origin

If you've downloaded origin to you Downloads folder you can simply `protonlaunch "${HOME}/Downloads/OriginThinSetup.exe"`

![image](https://user-images.githubusercontent.com/3425853/194767881-f78a26ae-0e71-447a-bcd9-4224c8641e8c.png)

# Buggy UI

Just like Ubisoft Connect, EA Origin has a buggy UI. Its usable but it has some graphical glitches.

![image](https://user-images.githubusercontent.com/3425853/194768050-01a133a8-a6fe-4ada-9566-6a6a649bccfa.png)

## Opening the store again

Once you close Origin there wont be a obvious way to open it again. But you can easily open it again using `protonlaunch "C:\\Program Files (x86)\\Origin\\Origin.exe"`

## Closing origin

The right click on the taskbar wont work for origin and if you press the X button on the origin windows all it does is close it to the taskbar.

To proper close Origin open the main window by double clicking the taskbar icon if not already open, go to *Origin* on the menu bar and click on *Exit*. Origin will gracefuly exit.

## Login every time

Looks like even if you mark *Keep me signed in* on the login screen every time you open Origin again you will be prompted by the login username and password

![image](https://user-images.githubusercontent.com/3425853/194768861-2a4f7d5a-026c-4ed5-8095-c094f106afa9.png)

Fortunately it doesn't ask for the two-factor authentication, just email and password

# Installing games

## Set language to english

Origin has problems downloading files for games that have special characters that prevents download of files telling you that it has permissions issues. This bug is probably caused by the conversion between the local encoding vs UTF-8. If your language (like mine) has special character words like "acentuação" you should change the Origin app language and games download language to english.

For that click on *Origin* at the top menu bar and go to *Application Settings*. Once the settings window is shown set *Language* to English.

![image](https://user-images.githubusercontent.com/3425853/194768238-0ae5daaa-a4c9-46de-85e8-2778e50d38f3.png)

## Downloading games

Outside the language bug you shoudn't have any issue downloading games

![image](https://user-images.githubusercontent.com/3425853/194768340-894752c5-1baf-4862-882b-393c00a4b754.png)

# Running the game

As of right now you can just click on your game and press the play button to start playing.

## Launching the game directly

Origin uses the game executable to bootstrap itself. Thats means that when you launch a game executable installed from origin origin will pop up and launch your game without special arguments like other stores.

So to launch your game directly you can just locate the game executable and call it. By default origin install your games on `your-prefix/pfx/drive_c/Program Files (x86)/Origin Games`.

For example you can call your installation of The Sims 4 with `protonlaunch "C:\\Program Files (x86)\\Origin Games\\The Sims 4\\Game\\Bin\\TS4_x64.exe"`