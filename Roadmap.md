This is the current state of Dplug's priorities as seen by Dplug contributors.
**If you want to influence the content of the roadmap please think of a way to contribute.**

Note that product roadmap sometimes takes priority for Dplug contributors. There is no firm guarantee every listed item will get worked on. It is open source, you can work on it too.


# 2023

## Finishing features (Medium priority)
- [ ] finish MIDI output 
    => OK, is missing AUv2

## Critical features
- [ ] VST3 MIDI CC

## Future features (Low priority, but important)
- [ ] DPI support macOS
- [ ] work towards `AudioProcessor` (it will become `dplug:host` main abstraction too)
  * that needs working `AudioBuffer`
- [ ] is it possible to create a preset browser inside a plugin? yes, but not easy
- [ ] putting whatever you want in a chunk (key/value state?)
- [ ] chunk upgrade?



## Future features (Low priority, but important)
- [ ] DPI support macOS
- [ ] work towards `AudioProcessor` (it will become `dplug:host` main abstraction too)
  * that needs working `AudioBuffer`
- [ ] separate image library from Dplug => `gamut`
- [ ] is it possible to create a preset browser inside a plugin? yes, but not easy
- [ ] putting whatever you want in a chunk (key/value state?)
- [ ] chunk upgrade?
- [x] ~~QOIX support~~


# 2022

## Platform support (Top priority!)
- [x] ~~macOS Ventura => waiting for Ventura to be released~~ => OK
- [x] ~~sign Windows DLL (antivirus annoys users of D software)~~
- [x] ~~macOS installer shoulnd't need Rosetta installed~~
- [x] ~~support AAX arm64 => waiting for pro tools M1 to exist in the first place => now they do => #704~~
- [x] ~~understand why LDC 1.30 regress in speed~~ => #703
- [x] ~~Support cloud signing on Windows~~ => #712
- [x] ~~Dplug v13~~ => #681
- [x] ~~Fix REAPER resize on macOS~~ => #708

## Finishing features (Medium priority)
- [x] ~~finish fixing Wren + arm64~~ => #711, #669

## Future features (Low priority, but important)
- [x] ~~separate image library from Dplug => `gamut`~~

