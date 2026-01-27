This is the current state of Dplug's priorities as seen by Dplug contributors.
**If you want to influence the content of the roadmap please think of a way to contribute.**

Note that product roadmap sometimes takes priority for Dplug contributors. There is no firm guarantee every listed item will get worked on. It is open source, you can work on it too.

# 2025

- [x] Need to adopt `nurt`. libc and druntime size are constantly growing and this is a problem for CO2 and server costs. We need to cut the disease at the root. It will insulate from the following things in D that will certainly increase uncertainty: PhobosV3 and Symmetry's GC.
- [x] Fix the mouse cursors mess => not done, instead disabled in the examples.
- [x] Dplug v16 => https://github.com/AuburnSounds/Dplug/issues/916

# 2024

_Basically our weakness is lack of extensive support for higher channel count and buses and sidechain. But also that it's not really easy to make complicated UI with the existing layout system, which is not compositional. Website was redone, and very nice features added in 2024._

## Finishing features (Medium priority)
- [x] Resize was finally fixed for many hosts!
- [x] ~~MIDI output for AUv2 (if/when SMAOLAB decides to do a drum machine)~~ not done

## Maintenance
- [x] Adressing this year compat complains => no know bugs anymore at 31 Jan 2025
- [x] Remaining macOS crashes. I think this needs to be "Dplug-winter"-breaking since this can be heavily disrupting to the bottom-line.

## Future features
- [x] ability to use redub in dplug-build
- [x] Easier Faust integration. dplug-build support .dsp, parameter updates, perhaps UI
- [x] Port of canvas_ity, for another canvas API that can do more but more slowly
- [x] CLAP format, since it will be in JUCE and FLStudio it changes everything => ok, done
- ~~[ ] Need to improve compat: AUv3 and/or Windows arm64~~ => well, arm64 doesn't seem ready at all for anyone, POSTPONED
- ~~[ ] Buses, channel layouts and sidechain. Can we have a transition path for a better dplug:client?~~ POSTPONED
- ~~[ ] I'd like to adopt the layout model of Flutter. `reflow` semantics would be a bit different. This needs not to break anything.~~ POSTPONED

# 2023

_It's time to pay our debt? I think that beyond those items, the general focus should be on fixing the architecture: audio buffers, audio processors, state variables saved into chunks (possible this year), buses (hard, could be progressive transition though). Memory safety was always just nice to have but it's entirely possible to design to have more of it, `@safe` and `@trusted` are not that hard._


_Retrospective: We didn't finish all items. Good Architecture takes a whole lot of time and doesn't really benefit Dplug users in short time frames, so it needs to be very long term instead of costing this much. Buses needs to be possible. Managed to put FL plugin format in, a new format takes about 3 weeks._

## Finishing features (Medium priority)
- [x] ~~MIDI output for AUv2~~ => post-poned in case it's useful
- [x] ~~Live + resize + macOS crash (#754)~~ => done early January
- [x] ~~DPI support in Windows NSIS installer~~

## Critical features
- [x] ~~VST3 MIDI CC~~ v14.0.3
- [x] ~~Finish futureBinState ("State Stage 1") in LV2 (and for VSTHost/Orion in VST2)~~ v14.0.2
- [x] ~~Issue #687, rsrc => was fixed on Apple side~~

## Future features (Low priority, but important)
- [x] ~~FL Studio format support~~ v14.1.1
- [x] DPI support macOS => wasn't done, and not sure why no one asked for that for Auburn
- [x] ~~work towards `IOStream` (needed for AudioBuffer)~~ => no time for this
- [x] ~~putting whatever you want in a chunk~~ => https://github.com/AuburnSounds/Dplug/issues/352
- [x] ~~QOIX support~~
- [x] ~~Enhanced PBR rotating knobs (UIImageKnob)~~


# 2022

_Retrospective: We didn't finish all items at all, but the early year had very significant changes like Wren coming in, more people using Dplug than ever, and many small stuff. Platform support increased thanks to AAX UB, Rosetta-less installers, DLL signing, cloud signing. Resize is still not finished (Live + macOS resize crash), this is super hard. We also got better graphics, like the resize quality. Created an image codec for future PBR knobs and improve load speed, but JPEG still king for most details. The Windows installer not having DPI support is annoying, and a bit ugly. Also, Dplug now has its own Discord server to separate from the busy D server, the Wasteland was created (governance + code sharing), the Tutorial series now has 13 entries. End of year is on quality target with open issues being 1/10 of closed issues._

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



**Long-term strategy**
Dplug would need:
- a WebASM compatible runtime
- ~~a good color abstraction~~ => `colors`
- a good font abstraction
- a good audio buffers abstraction 
- a good abstraction for VFS
- a good abstraction for I/O
- ~~a fixed Vec (memory usage)~~
- a good abstraction for an audio processor

