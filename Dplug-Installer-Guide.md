Making a Mac installer is supported by calling `dplug-build` with the `--installer` flag in a single command-line call (macOS only).

You'll need a `dplug-build` built from Dplug v8.1.0 or later.

## Functionality

- on MacOS when `dplug-build` receive the new `--installer` switch, it gathers all things built (except intermediate artifacts that are built into `builds/temp`) **from the same command-line invocation** into a merged package. This package is named `build/<pluginname>-<configuration-suffix>-<version>.pkg`.
- this configuration suffix is taken from the configuration name. If the configuration is named `VST-SILVER-EDITION` then the configuration-suffix is `SILVER-EDITION`. Such a suffix need not exist.
- `dplug-build` will create an intermediate `.pkg` for each non-temp build, those cannot be distributed: they lack a licence and a background file.
- 32-bit/64-bit/UniversalBinary should be suported, though it hasn't been tested extensively for 32-bit and Universal Binaries.
- bundle, intermediate `.pkg` and final `.pkg` all get codesigned with `codesign`, `pkbbuild` and `productbuild` respectively.


## Requirements
- the Mac installer may have an optional PNG background, `dplug-build` will help with the new `plugin.json` key:
``` json
--- plugin.json ---
"installerPNGPath": "../installer-background.png",
```
- You'll need to convert `license.txt` into a `license.md` (or `license.html`), dplug-build will warn about that too:

```json
--- plugin.json ---
"licensePath": "../license.md",
```

- **You'll need to be a registered Apple developer in the Apple developer program, and install 2 Apple certificate** (one for "3rd party Developer Installer" and the other for "3rd party Developper application"). `dplug-build` will help filling the new `plugin.json` entry:
```json
--- plugin.json ---
"developerIdentity-osx": "XXXXXXXXXX",
```
- **Do not sign with code-signing certificates not coming from Apple Developer Program.** https://developer.apple.com/programs/ **It seems you can't reuse your Windows AAX code-signing certificate for this. Or more exactly, it is unknown.**

## Example
A dplug-build invocation for a final installer could simply be:

```
$ dplug-build -c AU-FULL -c VST-FULL -c VST3-FULL --final --installer
```

This command-line will build an optimized 64-bit distributable plug-in for all the configurations in that same command-line.

The recommended way to distribute this `.pkg` file is either direct download or bundling them in a ZIP file, which doesn't have to be signed itself. GateKeeper may still warn about the developer being unregistered for the first downloads: the exact mechanics is opaque.