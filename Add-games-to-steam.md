Adding protonlaunch games to Steam as Non-Steam Games is very easy.

# Adding the shortcut

First open your steam account and go to your library.

On the bottom left corner click on *ADD A GAME* then select *Add a Non-Steam Game...*

![image](https://user-images.githubusercontent.com/3425853/194770388-937dd2f3-18fc-4c11-8205-bdbb9b57311e.png)

After that, instead of browsing for an executable select any program of the detected list and click *Add Selected Program*

![image](https://user-images.githubusercontent.com/3425853/194770431-8867b958-c5b0-44da-9142-fcb71d83fb61.png)

# Launch your game

Get the complete command to launch your game and try it out directly in your computer CLI. For example `env PROTONPREFIX="${HOME}/origin" protonlaunch "C:\\Program Files (x86)\\Origin Games\\The Sims 4\\Game\\Bin\\TS4_x64.exe"`.

Its very difficult to debug games launched from Steam, so I encourage you to try on the console first and check thats working.

# Apply your game

Go to the shortcut you've just added and right click into it selecting the *Properties...* option. Here you can replace the name of the application with the name of your game and the *TARGET* option will be the command to launch your game like above.

![image](https://user-images.githubusercontent.com/3425853/194770628-6c775eae-8aa0-4310-9ad1-94cba208b564.png)

## Set working directory

Due to the way [proton / wine works with working directories](https://github.com/h0m3/protonlaunch/wiki/Getting-Started#change-the-current-directory) you should set the *START IN* option to the directory where your game / launcher executable is. For most games that option is irrelevant but some games / launchers wont work without setting this option correctly.

## Dont set any compatiblity inside steam

You'll be tempted to set *Force the use of a specific Steam Play compatibility tool* inside the *COMPATIBILITY* tab but doing that makes Steam launch protonlaunch inside proton, which will not work. You want to call protonlaunch as a Linux executable with no layers.

![image](https://user-images.githubusercontent.com/3425853/194770745-a59a9465-9462-4fd1-9e4f-d2df7d633d96.png)


Protonlaunch will handle calling proton and setting the correct proton version and prefix.

# Test you game

Now you can close the properties windows and  test to check if your game is running from steam

# Artwork

Like any Non-Steam game your protonlaunch game will look ugly compared to native steam apps. Steam allows you to make this better by setting a custom background and icon.

![image](https://user-images.githubusercontent.com/3425853/194770855-b8d9f376-53f0-422e-a17a-9ecbc3bf4957.png)

But I prefer to go another route. By using [steamgriddb](https://www.steamgriddb.com/) which is a website filled with banners, icons, logos and everything you need to make your Non-Steam (and even steam) games pretty. 

![image](https://user-images.githubusercontent.com/3425853/194770958-c08001bf-a5d7-4b9a-a906-76b648d575ab.png)

And SteamGridDB has a tool available for Windows and Linux called [SGDBoop](https://www.steamgriddb.com/boop) that allows you to apply any logo directly to your steam from your browser with a couple of clicks.

![image](https://user-images.githubusercontent.com/3425853/194770976-41f931c9-914c-47ff-adf4-0f99448d6cfc.png)

After a reboot your non-steam game looks awesome. With even animation privileges if you choose.

![image](https://user-images.githubusercontent.com/3425853/194771075-e975a449-d16a-4083-969d-87409ca87b8e.png)
