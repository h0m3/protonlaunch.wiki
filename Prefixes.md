Protonlaunch deviates a little from what you're used to standard proton do. Since proton is wrapped in steam some parts of the project are nicely packed together

And thats fine but since we want to run games and executables outside Steam some concepts need to be exposed and one of them are prefixes

# What are prefixes

Imagine a prefix like a container for your application, when you run a Windows application inside proton it creates a little container to simulate a Windows computer with its own "drive C:", windows folder, registry and all stuff that a Windows application may need to run.

And instead of using a single shared container for every single application since that makes fixing issues way harder each game you run has its own little "windows installation" called prefix.

Which is not more than a folder with some support files inside.

# Proton is wine

Under the hood proton runs Wine and one of the concepts of protonlaunch is to make proton behave similar to how wine behaves. Thats why prefixes are explicitily exposed to the user. For that reason a good 90% of what applies to [wine prefixes](https://wiki.winehq.org/FAQ#Wineprefixes) also applies to proton prefixes

# Setting prefix

When you run `protonlaunch your-awesome-app.exe` protonlaunch will assume that you want to use the default prefix thats located at `/home/your-user/.proton` and for simple applications thats fine. But for complex games you really want to run each game on its own isolated prefix.

And thats what the PROTONPREFIX variable is for. Basically it allows you to setup whatever folder you want as a prefix, as long you have write permissions to it. Proton will take care of creating all the necessary structure inside that folder and you can install your games there.

Also, when you change your proton version the prefix will automatically update its file to the correct version.

# Structure of a proton prefix

Proton prefixes are very similar to wine prefix, they also are somewhat compatible between each other.

Inside a proton prefix normally there are 4 files and a folder

## pfx folder

the `pfx` folder is basically the wine prefix, if you point wine itself for that folder you can convert your proton prefix for a wine prefix, thats is even a way to run `winetricks` under proton.

inside the `pfx` folder there are two folders and three files

### dosdevices folder

Inside `pfx/dosdevices` there are symbolic links to the disk drive letters on windows. Thats how wine / proton tracks what letters it has to put for your windows application. Since unix systems dont use letters this is necessary to map the windows / dos concept with the unix concept.

When you change your mappings in `winecfg` you're literally changing this links

### drive_c folder

Thats the star of the show, basically thats what your application will see as the `C:` drive. Inside it there are some support files to allow your application to run and the classic Windows `C:` drive structure. If you install your program in the `C:` drive it will be installed on this folder.

### system.reg user.reg and userdef.reg

Those three files are basically the Windows Registry equivalent for your application. Inside wine the Windows registry is stored in those three `.reg` files similar to Windows Registry files.

## tracked_files

Different from wine proton does track all the file creation for your prefix / application. That makes some of the proton work easy and makes proton a little more secure than wine. And thats saved on the `tracked_files` folder.

## version

To allow proton to keep track and update your prefix there is a `version` file with a single line that defines what version of proton that profile is updated to.

# Security

Although wine / proton prefixes looks a lot like containers or sandboxes that isolate your application and i've compared prefix to containers in this very article thats could not be further than the truth. Windows applications running inside a prefix have full access to your unix system with the same privileges as the user running the program.

Most of the time windows applications dont know what to do with that data but that doesn't make those prefixes safe. You should avoid at all cost running software from unknown sources like you would on any computer unless you're running another protection layer like a restricted user with minimal write permission and access to no external processes on your machine. For instance, a proper container / vm.

In conclusion **PREFIXES ARE NOT CONTAINERS OR SANDBOXES AND WONT ISOLATE YOUR APPLICATION**