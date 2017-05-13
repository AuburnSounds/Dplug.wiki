### Clone The Repository
The first step is to make a local copy of the repository

`git clone https://github.com/AuburnSounds/dplug`

Open dplug and navigate to `examples/distort`

It is recommended to make a copy of this folder and rename it.

Inside the folder you will find a few directories and files. Here is a breakdown of the ones you need to know and what they are used for.

- distort.d (contains the main source code for the plugin)
- dub.json (configuration file for dub to build the project)
- plugin.json (contains the pluginInfo that is parsed during compilation)
- gfx (directory which contains images used for the gui)
- fonts (directory to place font files in)

## Building

### Windows

To build the plugin you will need dub and either dmd or ldc installed on your system.
- [Dub](https://code.dlang.org/download)
- [dmd](https://dlang.org/download.html#dmd)
- [ldc](https://github.com/ldc-developers/ldc/releases)

Open a terminal in the same directory as `distort.d` and type `dmd --compiler=dmd` or `dub --compiler=ldc2`

If the build is successful, it will generate a new file called distort.dll in the current directory.

### Mac OSX

Building on OSX is slightly more complicated since it requires the use of the included `release` tool.

