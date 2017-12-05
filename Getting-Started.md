### Clone The Repository
First, make a local copy of the `Dplug` repository

```shell
git clone https://github.com/AuburnSounds/Dplug.git
```

Open the `Dplug/` directory and navigate to an example like `examples/distort` or `examples/clipit`.

When making a new plug-in it is recommended to start from a Dplug example.

Inside the folder, you'll find several directories and files. Below is a breakdown of important items and what they are used for.

- `main.d` (audio processing, parameters)
- `gui.d` (UI code)
- `dub.json` (configuration file for DUB)
- `plugin.json` (contains `pluginInfo` that is parsed during compilation)
- `gfx` (images used by the gui)
- `fonts` (font used by the gui)

## Building

### Windows

To build the plugin you will need DUB, and either dmd or ldc installed on your system.
- [DUB](https://code.dlang.org/download)
- [dmd](https://dlang.org/download.html#dmd)
- [ldc](https://github.com/ldc-developers/ldc/releases)

Note that both dmd and ldc come with their copy of the `dub` utility. You should be able to use either one.
 
Open a terminal in the same directory as `distort.d` and type `dub --compiler=dmd` or `dub --compiler=ldc2`

If the build is successful, it will generate a new file called distort.dll in the current directory.

### macOS

Building on macOS is slightly more complicated as it requires the use of the included `dplug-build` tool.
Indeed, the generated `.dylib` binary needs an application bundle in order to work.

Open a terminal in the `tools/dplub-build` directory and type `dub` to build it with the default compiler.

To put it in your PATH:

```shell
sudo ln -s /my/path/to/dplug/tools/dplub-build/dplub-build /usr/local/bin/dplub-build
```

To build the distort example, navigate to the `examples/distort` directory.
Type `dplub-build --help` to print the details of available parameters.

`dplub-build` is also useful for:
  - building Universal Binaries
  - building a plug-in in all bitness
  - building a plug-in in different versions ("configurations" as defined by `dub.json`)
  - making AAX plug-ins

So it's also useful for builds under any supported OS.

### Linux
Building on Linux is similar to Windows.

To build the distort example, navigate to the `examples/distort` directory and open a new terminal.
Type `dub` into the terminal, and the example should build.

The result is a file called `libdistort.so`.