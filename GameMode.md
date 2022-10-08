# Compatibility

[GameMode](https://github.com/FeralInteractive/gamemode) is a daemon/lib combo for Linux that allows games to request a set of optimisations be temporarily applied to the host OS and/or a game process.

Protonlaunch is compatible with GameMode the same way proton is.

# Command order importance

Different than many common commands like `gamemoderun` and `mangohud` the sequence of commands on protonlaunch does matter.

Everything at the right of the `protonlaunch` command is treated as a launch option or as a Windows executable / script that should be launched with proton, similar to how wine works. So putting `protonlaunch gamemoderun executable.exe` wont work since `gamemoderun` is not a Windows program being executed by proton.

So in order to make protonlaunch works fine with GameMode you should leave the protonlaunch command at the right of the gamemode command. For instance `gamemoderun protonlaunch mygame.exe` should work perfectly fine.

# Environment variables

You can mix and match environment variables from gamemode and protonlaunch without a problem. Since there's no overlapping variable for both software theres no issue mixing them.

For instance `env PROTONPREFIX="/my-cool-game" GAMEMODERUNEXEC=optirun gamemoderun protonlaunch my-cool-game.exe` is totally acceptable, although a bit long :)
