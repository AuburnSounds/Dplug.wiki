# Dplug Installer Guide

Making a Mac installer is supported by calling `dplug-build` with the `--installer` flag in a single command-line call (macOS only).

## Functionality

- on MacOS when `dplug-build` receive the new `--installer` switch, it gathers all things built (except intermediate artifacts that are built into `builds/temp`) **from the same command-line invocation** into a merged package. This package is named `build/<pluginname>-<configuration-suffix>-<version>.pkg`.
- this configuration suffix is taken from the configuration name. If the configuration is named `VST-SILVER-EDITION` then the configuration-suffix is `SILVER-EDITION`. Such a suffix need not exist.
- `dplug-build` will also create a `.pkg` for each non-temp build, those could eventually be distributed but will lack a licence and a background file.
- no change for Windows, `--installer` not yet supported
- 32-bit/64-bit/UniversalBinary should be suported, though I haven't tried since I can't build 32-bit anymore


## Requirements
- the Mac installer need an optional PNG background, `dplug-build` will help with the new `plugin.json` key:
``` json
--- plugin.json ---
"installerPNGPath": "../installer-background.png",
```
- You'll need to convert `license.txt` into a `license.md`, dplug-build will warn about that
- **You'll need to be a registered Apple developer in the Apple developer program, and install 2 Apple certificate** (one for "3rd party Developer Installer" and the other for "3rd party Developper application"). `dplug-build` will help filling the new `plugin.json` entry:
```json
--- plugin.json ---
 "developerIdentity-osx": "XXXXXXXXXX",
```

## Example
A dplug-build invocation for a final installer could simply be:
`dplug-build -c SILVER --final --installer`
^builds optimized 64-bit for all the configurations containing the word "SILVER".