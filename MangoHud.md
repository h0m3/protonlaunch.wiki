# Compatibility

[MangoHud](https://github.com/flightlessmango/MangoHud) is a A Vulkan and OpenGL overlay for monitoring FPS, temperatures, CPU/GPU load and more.

Protonlaunch is compatible with MangoHud with the same compatiblity as proton itself

# Command order importance

Different than many common commands like `gamemoderun` and `mangohud` the sequence of commands on protonlaunch does matter.

Everything at the right of the `protonlaunch` command is treated as a launch option or as a Windows executable / script that should be launched with proton, similar to how wine works. So putting `protonlaunch mangohud executable.exe` wont work since `mangohud` is not a Windows program being executed by proton.

So in order to make protonlaunch works fine with MangoHud you should leave the protonlaunch command at the right of the mangohud command. For instance `mangohud protonlaunch mygame.exe` should work perfectly fine.

# Environment variables

You can mix and match environment variables from mangohud and protonlaunch without a problem. Since there's no overlapping variable for both software theres no issue mixing them.

For instance `env PROTONPREFIX="/my-cool-game" MANGOHUD_CONFIGFILE="/my-cool-config" mangohud protonlaunch my-cool-game.exe` is totally acceptable, although a bit long :)