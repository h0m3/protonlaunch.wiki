> This section is related to the development version of protonlaunch and those launch options aren't available yet on the main release. Try `protonlaunch --help` on main release for more information.

Protonlaunch has some ~~simple~~ launch options that you can append to launch proton.

# protonlaunch order

Different from most applications protonlaunch is very strict about the order of arguments that you pass to it and theres a reason to it.

First, anything that should be running directly on your unix machine like `mangohud`, `gamemoderun` or `primusrun` should be called before, on the left, of `protonlaunch`. Thats because anything to the right of protonlaunch is considered an launch option or a Windows program to run. Thats very similar to how wine works. So `mangohud protonlaunch` is fine, `protonlaunch mangohud` is not.

Then you should add every launch options right after `protonlaunch`, thats because anything to the right of any windows program is considered as an argument to that program, not `protonlaunch` itself. Anything to the right of the first "non-argument" will be right pass to the program you're calling. So you should always use the protonlaunch [proton options] program.exe [program options]. So `protonlaunch --steam-path "/my-steam" hl.exe -console` is fine but `protonlaunch hl.exe --steam-path "/my-steam" -console` is not.

Also, protonlaunch will exit with an error if any invalid argument is passed, thats to avoid you accidentally passing an argument on the wrong place.

## But why?

Protonlaunch has a lot to handle in term of arguments, you have anything that you want to run on your unix machine to wrap proton with, like mangohud. That should be ran as a unix executable outside proton. Theres also the arguments that your windows software will use inside proton like the `-console` flag to the hl.exe program. And the arguments for protonlaunch itself like the `--steam-path` that you specify a custom steam installation path. So protonlaunch cannot assume anything and mistake something. Thats why the launch order is restricted to `unix-stuff protonlaunch --protonlaunch-options windows-stuff.exe --windows-options`. That way protonlaunch knows exactly what is what.

# Launch options

Here are all currently support launch options and the environment variable corresponding to it

Launch option | description | correspoding variable
-|-|-
--help|show the help message and exit|
--version|show protonlaunch version and exit|
--steam-path "path"|set the current steam installation path|PL_STEAM_PATH
--proton-version "version"|set the version of proton to be used|PL_PROTON_VERSION
--proton-version-list|show all detected / available proton versions and exit|
--quiet|Show only warning and error protonlaunch messages|
--debug|Also show debug messages, useful for issue tracking|