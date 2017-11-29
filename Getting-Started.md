### Clone The Repository
First, make a local copy of the `dplug` repository

```shell
git clone https://github.com/AuburnSounds/dplug
```

Open the `dplug/` directory and navigate to `examples/distort`

It is recommended to make a copy of this folder and rename it.

Inside the folder, you will find several directories and files. Below is a breakdown of important items and what they are used for.

- `main.d` (contains the non-gui code for the plugin, such as audio processing, parameters, etc.)
- `gui.d` (contains all of the UI code)
- `dub.json` (configuration file for dub)
- `plugin.json` (contains `pluginInfo` that is parsed during compilation)
- `gfx` (directory which contains images used for the gui)
- `fonts` (directory to place font files in)

## Building

### Windows

To build the plugin you will need dub along with either dmd or ldc installed on your system.
- [Dub](https://code.dlang.org/download)
- [dmd](https://dlang.org/download.html#dmd)
- [ldc](https://github.com/ldc-developers/ldc/releases)

Note that both dmd and ldc come with their copy of the `dub` utility. You should be able to use either one.
 
Open a terminal in the same directory as `distort.d` and type `dub --compiler=dmd` or `dub --compiler=ldc2`

If the build is successful, it will generate a new file called distort.dll in the current directory.

### macOS

Building on macOS is slightly more complicated as it requires the use of the included `release` tool.
Indeed, the generated `.dylib` binary needs an application bundle for most hosts except Reaper.

Open a terminal in the `tools/release` directory and type `dub` to build it with the default compiler.

To put it in your PATH:

```shell
sudo ln -s /my/path/to/dplug/tools/release/release /usr/local/bin/release
```

To build the distort example, navigate to the `examples/distort` directory.
Type `release --help` to print the details of available parameters.

`release` is also useful for:
  - building Universal Binaries
  - building a plugin in all bitness
  - building a plugin in different versions ("configurations" as defined by `dub.json`)

So it's also useful for Windows builds.

### Linux
Building on Linux is similar to windows.  It is recommended to use dub and ldc2 since there seems to be a bug when using DMD currently.

To build the distort example, navigate to the `examples/distort` directory and open a new terminal.
Type `dub` into the terminal, and the example should build.

The result is a file called `libdistort.so`