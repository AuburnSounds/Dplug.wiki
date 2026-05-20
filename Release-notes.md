### Release notes

- Dplug v16.5 (20th May 2026) _Supported LDC >= 1.40 and <= 1.41 (**Recommended** = 1.41)_
  - **NEW** Introducing a fast non-uniform partitioned convolver in `dplug.fft.convolver.Convolver` ([source and benchmarks](https://github.com/AuburnSounds/Dplug/blob/master/fft/dplug/fft/convolver.d)).  
    This was co-authored by Auburn Sounds and Jules Torres, and for a 900000 samples IR supports up to:
      * 96x real-time stereo convolution in 32-bit floating point, 
      * 57x real-time stereo convolution in 64-bit floating point. 
    _(measurements: SnapDragon X Plus, arm64, 2026)_

- Dplug v16.4 (23th Feb 2026) _Supported LDC >= 1.40 and <= 1.41 (**Recommended** = 1.41)_
  - **NEW** [Ivantsov filter design](https://ivantsovy.com/) processor in `dplug.dsp.iir.IvantsovIIR`.   
    This allows to have an easy-to-use, **decramped**, and reasonably fast EQ that sounds as good as the pro equalizers  
    **without oversampling.** It can also be modulated arbitrarily fast without exploding.

- Dplug v16.3 (27th Jan 2026) _Supported LDC >= 1.40 and <= 1.41 (**Recommended** = 1.41)_
  - **NEW** Option `futureWidgetWheel` ([documentation](https://github.com/AuburnSounds/Dplug/wiki/Options)) is introduced.
    It makes knobs and sliders react to mouse wheel by default, provided you derive from `UIKnob`, `UISlider`, `UIFilmstripKnob` or `UIFilmstripSlider`.

- Dplug v16.0 (23th Oct 2025) _Supported LDC >= 1.40 and <= 1.41 (**Recommended** = 1.41)_
  - **NEW** A single LDC compiler can target macOS 10.15 to macOS 26 with a changed `-mtriple`. Recompile `dplug-build` to get that change.
     No need for several compilers anymore (see [Issue 923](https://github.com/AuburnSounds/Dplug/issues/923)). Only tested with LDC 1.41, which can do it all and is recommended.
  - Improved `redub` compatibility.
  - Dplug now depends on package `numem` from Inochi2D.
  - **BREAKING** You can only `mallocNew` and `destroyFree` objects that have `@nogc` ctor/dtor.
  - **BREAKING** For reducing the number of sub-packages:
    - `dplug:au`, 
    - `dplug:clap`, 
    - `dplug:lv2`,
    - `dplug:vst3`, 
    - `dplug:flp` got merged into a new sub-package: `dplug:formats`.  
    Update your `dub.json` to depend on `dplug:formats` if one of those formats is needed.
    DUB configurations don't change.
  - **BREAKING** Option `futurePBREmissive` is now default. Use `legacyPBREmissive` version identifier to revert to the old behaviour. **Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.**
  - **BREAKING** 
     - `sensivity` removed from FlatKnob and FlatSlider constructors.
     - Sensitivity is now a `@ScriptProperty`, correctly named `sensitivity`. It's a regular member variable, not setter/getter.
     - `defaultSensivity` is gone.

- Dplug v15.0 (12th Dec 2024) _Supported LDC >= 1.28 and <= 1.40_
  - **BREAKING** Can't do 32-bit x86 plugins with Dplug anymore.
  - **BREAKING** Option `futureMouseDrag` is now default. Use `legacyMouseDrag` version identifier to revert to the old behaviour. **Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.**
  - **BREAKING** Option `futureVST3MIDICC` is now default. Use `legacyVST3MIDICC` version identifier to revert to the old behaviour. **Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.**
  - **BREAKING** Option `futureBinState` is now default. Use `legacyBinState` version identifier to revert to the old behaviour. **Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.**  
    **tl;dr** `futureBinState` is safe and doesn't break user sessions, **except** `futureBinState` is incompatible with `legacyVST2Chunks`. If you were using VST2 with `legacyVST2Chunks`, keep using it and use `legacyBinState`, because that one breaks user sessions.

- Dplug v14.7 (15th Nov 2024) _Supported LDC >= 1.28 and <= 1.36_
    - Speed-up all image resize by 2.2x with `stb_image_resize2-d` package. No visual changes.
      Resizing a plug-in window is now visibly faster. See Issue 848 for details.
    - **NEW** `dplug-build` now features `--redub` and `--reggae` flags, to build with other build systems than `dub`. It can lead to faster iteration times.

- Dplug v14.6 (6th Nov 2024) _Supported LDC >= 1.28 and <= 1.36_
    - **NEW** CLAP support with `dplug:clap`.

- Dplug v14.5 (15th Oct 2024) _Supported LDC >= 1.28 and <= 1.36_
    - **NEW** Package `canvasity` provides a new canvas option in addition to `dplug:canvas`. See [Issue 860](https://github.com/AuburnSounds/Dplug/issues/860) for development details. 
      - `distort` example updated to show usage of either `dplug:canvas` or `canvasity`.
      - `turtle` has [an example](https://github.com/p0nce/turtle/tree/master/examples/14%20-%20canvas%20vs%20canvasity) comparing `dplug:canvas` and `canvasity` output.
      - Read this [Wiki page](https://github.com/AuburnSounds/Dplug/wiki/Using-dplug-canvas-or-canvasity) to see how to use either of the canvases.

- Dplug v14.4 (22th Jul 2024) _Supported LDC >= 1.28 and <= 1.36_
    - **NEW** Option `futureVST3FolderWindows` has been introduced. This follows the VST3 specification better. See [Options](https://github.com/AuburnSounds/Dplug/wiki/Options#pbremissive) for details.  

- Dplug v14.2 (5th Dec 2023) _Supported LDC >= 1.28 and <= 1.36_
    - **NEW** The [macOS Compatibility Advice](https://github.com/AuburnSounds/Dplug/wiki/macOS-Compatibility-Advice) page has been introduced. This is a summing up of the various constraints for optimal customer coverage.
    - **NEW** `dplug-build` can use a different compiler for x86_64 builds with the `--compiler-x86_64` flag.  
      That allows mixed compilers in Universal Builds.

- Dplug v14.1 (21th Nov 2023) _Supported LDC >= 1.28 and <= 1.34_
    - **NEW** Option `futurePBREmissive` has been introduced. This allows better graphics in PBR. See [Options](https://github.com/AuburnSounds/Dplug/wiki/Options#pbremissive) for details.
    - **NEW** Support for the FL Studio plug-in format (aka `FLP`).
      - Currently a x86_64-only, Windows-only format.  
      - NSIS installer can install and uninstall a plug-in inside FLStudio install directory.
      - See Distort and Clip It examples for how to use the `FLP` format.  
        In short:
        1. Add `"dplug:flp"` in your `"dependencies"` in `dub.json`
        2. Add a new configuration whose name begin with `"FLP"` with the version identifier `"FLP"`
        3. Update your dplug-build to the latest, use `dplug-build -c <confname>` to build a FLP bundle.
      - Some read: [FLP Implementation Notes](https://github.com/AuburnSounds/Dplug/wiki/FLP-Implementation-Notes).
   - **NEW** `canvas.fillRule(FillRule.evenOdd);` and `canvas.fillRule(FillRule.nonZero);` (default).
   - **NEW** `canvas.globalCompositeOperation = CompositeOperation.{sourceOver|add|subtract|lighter|lighten|darken};`.  
     Default blend mode is `sourceOver`, also the fastest and only option available before. Other blend modes won't skip holes in paths.

- Dplug v14.0 (1st Nov 2023) _Supported LDC >= 1.28 and <= 1.34_ **1.28 strongly recommended to avoid Issue #801**
    - **NEW** Updated notarization method to use `notarytool`.
    - **NEW** Option `futureVST3MIDICC` has been introduced. This allows proper support of MIDI CC, Channel Pressure and Pitch Bend messages in VST3. See [Options](https://github.com/AuburnSounds/Dplug/wiki/Options#vst3midicc) for details.
    - **NEW** Option `futureBinState` has been introduced. It allows saving arbitrary state in sessions, with a lot of caveats. See [Options](https://github.com/AuburnSounds/Dplug/wiki/Options#binstate) for details.
    - **NEW** Vec!T allocation scheme smarter, more like `std::vector`. New methods `.capacity` and `.shrinkToFit` for `Vec!T`.
    - **BREAKING** `dplug:host` API had to change to be `nothrow @nogc` like the rest of Dplug. See [this commit](https://github.com/AuburnSounds/Dplug/commit/b29b788f3084a1808545c1516f36e19591e596ce) for details.  
      Only `dplug:host` users are affected.
    - **BREAKING** Parsing or emitting bytes with `dplug.core.binrange` is now done with error codes rather than throwing exceptions. Dplug is now free of exceptions (except in `tools/`). Ancient signatures will fail to compile, but won't silently fail.
    - **BREAKING** All deprecated things removed, such as:
        - Rare `dplug.graphics.draw` functions have been removed.
        - `dplug.dsp.smooth` has been removed.
        - Runtime Sections has been removed, it never really worked anyway.
        - `dplug.core.stackallocator` has been removed, it wasn't used anywhere.

_Tools aside, the main Dplug libraries are now devoid of exceptions (no more `throw mallocNew!Exception`), and are now fully `nothrow @nogc`. In the light of portability, please try to not throw exceptions yourself._


***


- Dplug v13.8 (23th Oct 2023) _Supported LDC >= 1.28 and <= 1.34_ **1.28 strongly recommended to avoid Issue #801**
    - **NEW** `notarytool`-based notarization that replaces the legacy deprecated notarization with `altool`.
      The old notarization method is still available with a new `dplug-build --legacy-notarization` flag, but this method will be deprecated on 1st Nov 2023 by Apple.
      Please update your `dplug-build` to use the newer method.

- Dplug v13.7 (21th June 2023) _Supported LDC >= 1.28 and <= 1.34_
    - **NEW** `UIImageKnob` now supports another format for textured PBR knobs. The legacy format continues to exist for now, but the newer one
      should allow easier authoring and more efficient draw, for nicer knobs. See `imageknob.d` for details.

- Dplug v13.6 (26th May 2023) _Supported LDC >= 1.28 and <= 1.32_
    - **NEW** `dplug-build` now supports both `dub.json` and `dub.sdl` recipe files for your plug-in projects.

- Dplug v13.5 (30th Mar 2023) _Supported LDC >= 1.28 and <= 1.31_
    - **NEW** Support for programmatic .QB voxel export of the PBR buffers and final render. 
      This allows to get a 3D model of your PBR plug-in, out of the 2D G-buffers.
      See the `distort` example for usage example. Programmatic PNG screenshot also possible.

- Dplug v13.4 (6th Jan 2023) _Supported LDC >= 1.28 and <= 1.31_
    - **NEW** Support for LDC 1.31. With the new DUB it embeds, **you cannot build plugins DLL just with `dub` on Windows anymore**. For this use case, use a newer `dplug-build` which will set the right `DFLAGS`. You also need to remove `"$schema"` and `"comment"` from `dub.json`.
    - **NEW** Support for QOIX file format. 
      `dplug:graphics` is now relying on `gamut` [package](https://dplug.org/tutorials/Dplug%20Tutorials%209%20-%20Introducing%20the%20Gamut%20image%20library.pdf). Only used for file loading, for now.
    - **NEW** Ability for widgets to signal they should not be drawn in parallel with other widgets.
      Allows them to invoke the graphics threadpool in `onDrawRaw`/`onDrawPBR`, see [commit](https://github.com/AuburnSounds/Dplug/commit/a3453dbc2364aafc60cebbf505b63b122fffb1eb) for details. For example, the PBR backgrounds are now resized in parallel.
    - The graphics threadpool now has 3 threads maximum, instead of 2 maximum. This improves visual latency at the cost of total CPU usage.
    - **NEW** `dplug-build` can build and package plugins from any directory now with the new `--root` flag.  
      You don't need to be in the same directory anymore!

      **Example:** 
      `$ dplug-build --root /my/path/to/product` builds the plug-in in `/my/path/to/product`.

      > _However, **you will need to update your paths** passed to the linker in `dub.json` as you'll see:_  
      > _`ld: can't open -exported_symbols_list file: source/module-vst2.lst`_  
      > _In that case, replace that path by: `"$PACKAGE_DIR/source/module-vst2.lst"` in your `dub.json`._  
      > _Those pathes exist for symbol stripping (important for binary size). See examples in doubt._

- Dplug v13.3 (14th Dec 2022)
    - **NEW** Fixed Z Order API:
      The `setZOrder()` call is being replaced by the equivalent `.zOrder` property.
      ```d
      myUIElement.zOrder = 9; // Equivalent to myUIElement.setZOrder(9); both syntax available for now
      ```      
      - `.zOrder` is now available from Wren.
      - `setDirtyWhole` is called, if the Z order of a widget changes.

      > _**Reminder**: Z order defines priority for being drawn on top, receiving mouse clicks, etc. . The higher, the higher the priority._  
      > (Warning: This priority is only parent-local for mouse. Also Raw widget are always on top of PBR widgets regardless of Z.)  
      > _All `UIElement` start their life with a zOrder of value 0._  
      > When Z order is left unspecified, widgets are drawn in `addChild` order.      

- Dplug v13.2 (12th Dec 2022)
    - **NEW** Dplug now support infinite plugin tail sizes, and `float.infinity` is the new default return value for `tailSizeInSeconds()`.  
      It is the only correct value for synths, and effects that can generate sound. The previous default of 2 seconds was a trap.  
      As said in the [Plug-in Launch Checklist](Plug-in-launch-checklist), it is highly advised to choose a deliberate value for your `tailSizeInSecond()` override.

- Dplug v13.1 (6th Dec 2022)
    - **NEW** Dplug can now profile its UI performance and output a JSON in [Trace Event Format](https://docs.google.com/document/d/1CvAClvFfyA5R-PhYUmn5OOQtYMH4h6I0nSsKchNAySU/preview). The implementation uses thread-locals for less synchronization.
      Follow [this tutorial](https://github.com/AuburnSounds/Dplug/wiki/More-Options) to know how to use `Dplug_ProfileUI`.

- Dplug v13.0 (24th Oct 2022)  _Supported LDC >= 1.28 and <= 1.30, recommended to go v13.0.4+ directly_
    - **NEW** macOS Ventura support. Plug-ins made with Dplug v12 will, for the time being, work on Ventura, 
      but this received one additional "future-proof" fix with AU validation.
    - **NEW** AAX Universal Binary 2 support. You can now produce AAX UB2 with a x86_64 `dplug-build` and EDEN SDK 5.6+.
      * **BREAKING** It is unclear if this M1-compatible EDEN works in earlier Protools or Rosetta Protools.
      * If Protools has scanning problems, remove the AAX from `/Library/Application\ Support/Avid/Audio/Plug-Ins` and reinstall it.
    - **BREAKING** `UIElement.onMouseClick` returns a `Click` enum instead of a `bool`.
      ```d
      /// Result of `onMouseClick`, was the mouse click handled?
      enum Click
      {
          handled,   /// click handled, no drag.
          startDrag, /// click handled AND it start new drag. (previously: true)
          unhandled  /// click not handeld, pass it around.   (previously: false)
      }
      ```
      To keep the exact same behaviour:
       * replace `return true;` by `return Click.startDrag;` in your own widgets `onMouseOver` callback.
       * replace `return false;` by `return Click.unhandled;` in your own widgets `onMouseOver` callback.
       * **Do not use `Click.handled` when just porting to v13**, this may break existing widget logic since `onStartDrag`/`onStopDrag` won't be called.    
         Prefer safe mechanical translation with `Click.startDrag` and `Click.unhandled` only, for now.

    - **NEW and BREAKING** `IParameterListener` has changed to be able to display parameter hints without clicking.
      ```d
      override void onBeginParameterHover(Parameter sender){}   // This parameter is newly hovered by mouse (mouseOver).
      override void onEndParameterHover(Parameter sender){}     // This parameter stopped being hovered by mouse (mouseOver).
      ```
      This breaks ALL widgets implementing `IParameterListener` directly.
      
      Additionally, widgets that want to tell a parameter can be modified MAY implement this with balanced calls to:
      ```d
      Parameter.beginParamHover()
      Parameter.endParamHover()
      ```
      This is similar to `beginParamEdit`/`endParamEdit` but for parameter hovering.  
      Typically the best place for this is `onMouseEnter`/`onMouseExit`, such as:
      ```d
      override void onMouseEnter()
      {
          _param.beginParamHover();
      }
      override void onMouseExit()
      {
          _param.endParamHover();
      }
      ```
      **But you can do it later, depending on your hover display needs.**
      _(Using the `futureMouseDrag` option is recommended in this case, to avoid the "mouseover" element changing while dragging.)_
      > However if you do not plan to ever use `onBeginParameterHover`/`onEndParameterHover` for displaying parameters values 
      > in your plug-in, this stuff is not useful.

    - **BREAKING** Option `futureVST2Chunks` is now default. Use `legacyVST2Chunks` version identifier to revert to the old behaviour.
        Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details. **This breaks user sessions, BE CAREFUL.**

    - **BREAKING** Option `futureZOrder` is now default. Use `legacyZOrder` version identifier to revert to the old behaviour.
        Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.
    - **BREAKING** No more need to build a FFT if your plugin doesn't use one. Everything related to FFT is now in `dplug:fft`.
       * `dplug:dsp` doesn't depend upon `dplug:fft` anymore, **but** `dplug:fft` now depends upon `dplug:dsp`.
       * `minimumPhaseImpulse` and `tempBufferSizeForMinPhase` moved to `dplug:fft`, since it uses a FFT to do so.
       * `fft.d` moved to `dplug:fft`
       * `FIR!T.makeMinimumPhase()` has been removed
    - **BREAKING** Option `legacyMouseOver` removed. Read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.
    - **BREAKING** Option `legacyBlinnPhong` removed. Read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.
    - Name `BuiltinComplex!T` is deprecated, import `std.complex` and use name `Complex!T`, which is the same.
    - Parameter dragging is likely to be smoother thanks to the [#718](https://github.com/AuburnSounds/Dplug/issues/718) fix.
    - A bit sharper and faster image resizing, with "Magic Kernel Sharp 2013 86%" kernel instead of Lanczos3. This improves
        the quality of resized things, especially PBR and at 0.5x size.

***

- Dplug v12.8 (4th Oct 2022) 
    - **NEW** Support for codesigning "in the cloud" on Windows, including choosing the timestamp server URL.
      New `plugin.json` keys:
      - `"developerIdentity-windows"` selects a certificate from its name, overrides `"keyFile-windows"`. _(only when cloud signing)_
      - `"certThumbprint-windows"` selects certificate from its footprint, overrides `"keyFile-windows"`. _(only for AAX when cloud signing)_
      - `"timestampServerURL-windows"` uses a given RFC3161 timestamp server URL. _(recommended)_
    - Better behaviour of `onMouseWheel` on macOS: only ever send -1 or 1 as wheel offset, which fares better in an app.

- Dplug v12.7 (27th May 2022) 
    - **NEW** Read support for the [QOI image format](https://qoiformat.org/). This can be helpful when large transparent PNG are too expensive.

- Dplug v12.5 (14th Apr 2022) 
    - **NEW** Fixed visibility API, replacing the now-deprecated `setVisible` call:
    ```d
    myUIElement.visibility = true; // Make UI sub-tree visible, including dirty rects
    myUIElement.visibility = false; // Make UI sub-tree hidden, including dirty rects
    ```
    Now the element is properly redrawn, making it the preferred way to have multiples pages in a plug-in UI.  
    All `UIElement` start their life with a visibility flag set to true.  
    Visibility is inherited from parent widget: if a parent is hidden, then the whole UI sub-tree is hidden.  
    An invisible widget can't get clicked, hovered, or mouse-wheeled.  
      

- Dplug v12.4 (8th Feb 2022)
  * **NEW** MIDI output support (WIP, it works except Audio Unit).

- Dplug v12.3 (6th Jan 2022)
  * **NEW** Add a limited form of Wren scripting support.
    Read [Making a Scriptable UI](https://github.com/AuburnSounds/Dplug/wiki/Making-a-Scriptable-UI) for details.
    Use v12.8+ for Wren arm64 support.
  * **NEW** `wav-compare` can output a spectrogram of an audio difference.
  * `double` support for the FFT and `FFTAnalyzer`. 

- Dplug v12.0 (10th Jul 2021) _Supported LDC >= 1.24_  / _Recommended LDC = 1.28_
  * **BREAKING** if you are upgrading to a LDC >= 1.27, you need to change your `dub.json` plugin files (in order to keep a static D runtime for Windows builds).
    The line:

        "dflags-windows-ldc": ["-mscrtlib=libcmt"],

    needs to be become:

        "dflags-windows-ldc": ["-mscrtlib=libcmt","-fvisibility=hidden", "-link-defaultlib-shared=false"],

  * **BREAKING** Starting with DMDFE 2.097 builtin complex numbers are deprecated in D.  
    Dplug now uses `std.complex` instead. In practice this produces no change in performance nor precision.
    You must replace your usage of `cfloat` and `cdouble` by `Complex!float` and `Complex!double`.
  * The `dplug:fft` package is now replacing the `pfft` package.
  * **BREAKING** `dplug.graphics.font.fillText` is not a template anymore. Now only works with `ImageRef!RGBA` and a `const(char)[]`.
  * **BREAKING** Removal of `dplug.core.cpuid.d`. It wasn't used anywhere, normally you aren't affected. Use package `mir-cpuid` if you really need that.
  * Lower memory usage, faster PNG and JPEG loading. For a PBR plug-in, backgrounds are now decoded on the fly at each resize.
  * Ability to use a 10-bit PNG as depth in  `PBBackgroundGUI`.
  * Better-looking and faster [normals extraction from depth](https://github.com/AuburnSounds/Dplug/issues/580). 
  * Anti-aliased specular highlights in PBR.
  * **BREAKING** `pace.json` has disappeared in favor of `plugin.json`.  
    This avoid duplication of 3 codesigning keys in both `pace.json` and `plugin.json`, when building AAX.  
    As `plugin.json` is included in the plugin binary, it is of the utmost importance you use `"!PROMPT"` or an envvar for password fields.  
    See the [AAX Guide](Dplug-AAX-Guide) for more details.
  * Support for Windows LV2 (32-bit and 64-bit).
  * Lots of resizing fixes (eg: bad size in macOS, bad size in REAPER and Cubase, glitches).
  * **BREAKING** Option `legacyPBRNormals` has been removed. You can't have ugly normals anymore. Read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for details.

***

- Dplug v11.0 (12th Mar 2021) _Recommended Dplug == 11.0.18. Supported LDC >= 1.24 and <= 1.26_

  * **NEW** Support for plugin resizing.
    There is a full guide in the Wiki: [Making a Resizeable UI](https://github.com/AuburnSounds/Dplug/wiki/Making-a-Resizeable-UI).

  * **BREAKING** `gfm:math` has been moved to a new subpackage `dplug:math`. 
    The new package provides only vectors, matrices, and boxes (rectangles).
    This will help reduce build time and maintenance load, as `gfm:math` can be abandoned now.
    You should replace `import gfm.math.xxxx;` by `import dplug.math.xxxx;`.

  * **BREAKING** all "VST" names are now replaced by "VST2" names.
    This renaming concern everything related to VST 2.4 in Dplug: subpackage name, module identifiers, configurations...
    To upgrade your plugins:
    1. replace your dependencies upon `dplug:vst` into `dplug:vst2` in your `dub.json`.
    2. VST 2.4 configurations in your `dub.json` must now start with a `VST2` prefix instead of just a `VST` prefix.
    3. For convention, `module-vst.lst` was renamed to `module-vst2.lst`. Same for `module-vst.ver` renamed in `module-vst2.ver`. These file names must be renamed both in your project tree, and in `dub.json`.
    4. Update your `dub.json` according to the [Dplug VST2 guide](Dplug-VST2-Guide) for Dplug v11.
    5. Build a newer `dplug-build` based upon Dplug v11.

  * **BREAKING** The semantics of `UIElement.reflow()` method and  `UIElement.position` setter have changed.
     - changing the position with the `UIElement.position` setter now invalidates graphics buffers and call `reflow()` to compute children placement.
     - the new goal of the `reflow()` method is to only position children. It can use the `position` _getter_ for that.

     **Example:**
     ```d
      // What this line does:
      // 1. Update _widget._position field
      // 2. Call `_widget.setDirtyWhole()` on new and former _position
      // 3. Call `_widget.reflow()` to recompute `_widget`'s children position.
      _widget.position = rectangle(20, 20, 60, 60);
      ``` 
      Using the `position` setter is the preferred method of moving an object. Do not use `_position` directly.

  * `dplug:cocoa` and `dplug:carbon` merged into a new `dplug:macos` sub-package. Normally you don't have anything to do, as this is an internal Dplug dependency.

***

- Dplug v10.0 (27th Oct 2020) _Compilers below LDC 1.24 are now unsupported. Recommended Dplug >= 10.0.5._
  * **NEW** Now supporting macOS Big Sur, and Apple Silicon architecture (`arm64`).
    1. Use LDC 1.24 (See [LDC 1.24 release and installation instructions](https://github.com/ldc-developers/ldc/releases/tag/v1.24.0)).
    2. Rebuild the latest `dplug-build` using a regular `$ dub` command (`dplug-build` will stay an x86_64 executable).
    3. Use `dplug-build` with `-a all` on a macOS setup that can build for the arm64 architecture (Xcode 12).
    LV2 and AAX are not supported with the `arm64` target.
    `dplug-build` will produde Universal Binaries for VST2/VST3/AU, with both `arm64` and`amd64` binaries.

    _Note: Universal Binaries can be loaded by both arm64 and x86_64 hosts, so they are necessary for proper Apple Silicon support._

  * **BREAKING** macOS 10.11 is now unsupported. The minimum supported macOS version is now 10.12.

  * **BREAKING** Option `futureMouseCursor` is now default. Use `legacyMouseCursor` for previous behaviour. Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for upgrade instructions.

  * **BREAKING** Option `futureAUHighResolutionParameters` is now default. Use `legacyAUHighResolutionParameters` for previous behaviour. Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for upgrade instructions. **ATTENTION** unless you produce a new, incompatible version of your plug-in you MUST use `legacyAUHighResolutionParameters` to avoid breaking Logic user sessions.

  * **BREAKING** Option `futurePBRNormals` is now default. Use `legacyPBRNormals` for previous behaviour. Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for upgrade instructions.

  * **BREAKING** Option `futureBlinnPhong` is now default. Use `legacyBlinnPhong` for previous behaviour. Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for upgrade instructions.

***

- Dplug v9.3 (20th Sep 2020) _Compilers below LDC 1.17 are now unsupported._
  * **NEW** Now supporting Raspberry Pi as a target. 

    1. Checkout the Dplug repository on Raspberry Pi OS. _(>= v9.3.1)_
    2. Install `ldc` and `dub` with `sudo apt install ldc` and `sudo apt install dub`.
    3. Build `dplug-build` with `$ dub` and add it to your `PATH`.
    4. Checkout a plug-in and update its `dub.json` in the following way:
       ```json
       "dflags-linux-ldc": ["-link-defaultlib-shared=false", "-fvisibility=hidden"],
       ```
       becomes:
       ```json
       "dflags-linux-ldc": ["-link-defaultlib-shared=false"],
       "dflags-linux-x86_64-ldc": ["-fvisibility=hidden"],
       ```
    5. Build an ARM32 binary with `$ dplug-build -c LV2` or `$ dplug-build -c VST`

  * Note that `intel-intrinsics` semantics are emulated for ARM32 and ARM64, at a slight [performance cost](https://github.com/AuburnSounds/intel-intrinsics/issues/45). Until this issue is resolved, plug-ins operate on ARM at a performance penalty.

- Dplug v9.2 (28th Apr 2020) _Recommended version is >= v9.2.5 when using the Canvas_ 
  * **NEW** A wild sub-package appears! `dplug:canvas` provides easy software rendering with a HTML5 Canvas-like API.
    - Based on a modified [cg2d](https://github.com/cerjones/dg2d), a very fast software renderer. `dplug:canvas` draws 4 pixels at once.
    - See [ClipIt](https://github.com/AuburnSounds/Dplug/blob/master/examples/clipit/gui.d#L89) for usage example.
    - [See features of the renderer...](https://github.com/AuburnSounds/Dplug/blob/master/canvas/dplug/canvas/package.d)

    Modern audio plug-ins are feedback-heavy. Until now providing real-time graphs in the Raw layer was difficult and manual. 
    `dplug:canvas` makes it much easier and faster, in order to have more audio feedback built into the UI.

- Dplug v9.1 (1st Dec 2019) _Recommended version is >= v9.1.8_
  * **NEW** The default Compositor can now be replaced by a custom one, see [5 Tips for Customizing Your Dplug Plug-In UI Style](https://github.com/AuburnSounds/Dplug/wiki/5-Tips-for-Customizing-Your-Dplug-Plugin-UI-Style).
  * Faster PBRCompositor performance (-26% CPU usage and less thread launching), first UI opening is 10% quicker
  * Fixed Linux compatibility a version above or equal to v9.1.0 is recommended.


- Dplug v9.0 (25 Aug 2019): _Recommended compiler is LDC 1.17.0_
  * **NEW** Support for macOS 10.15 Catalina, and notarization. See the [Notarization Guide](https://github.com/AuburnSounds/Dplug/wiki/Notarization-Guide) for guidelines.
    * `dplug-build` now support the `--notarize` switch. You must use `--notarize --installer` to have macOS 10.15+ compatibility. Naked plug-in builds don't get notarized.

  * **BREAKING** Plug-ins for Linux are now linked with a static Phobos and DRuntime. **See the distort or clipit example and check your dub.json against theirs.** This should allow safer redistribution.

  * **BREAKING** Dplug doesn't support 32-bit builds and Universal Binaries on macOS anymore. _Because support is removed since Xcode 10 anyway._

    **=> Hint:** `module-au.lst` has changed, update it with the one in `examples/distort` or `examples/clipit`.

  * **BREAKING** LDC must be properly configured now on Windows, see [Getting Started](https://github.com/AuburnSounds/Dplug/wiki/Getting-Started#troubleshooting). _This allow to use the linker of your choosing with LDC._

    **=> We recommend setting a Windows envvar `LDC_VSDIR` to "non-existing-path".**


  * **BREAKING** Option `futureMouseOver` is now default. Use `legacyMouseOver` for previous behaviour. Please read [Options](https://github.com/AuburnSounds/Dplug/wiki/Options) for upgrade instructions.
  * Older names for getting parameter values like `readFloatParamValue()` were `deprecated` . Use `getParam!float` instead. Be careful because `readParam!EnumType()` must be given an `enum` and gives back that `enum` type, whereas `readEnumParamValue()` would return an integer. Same semantics otherwise.
  * **BREAKING** In your `dub.json`, replace
    ```json
        "lflags-windows-ldc": [
            "libcmt.lib",
            "/nodefaultlib:msvcrt.lib",
            "/nodefaultlib:vcruntime.lib"
        ],
    ```
    by 
    ```json
       "dflags-windows-ldc": ["-mscrtlib=libcmt"],
    ```
    It does the same thing and will let you use all linkers coming with LDC, instead of only Microsoft's `link.exe`.


***


- Dplug v8.4 (28th May 2019)
  * `dplug-build --installer` support for Windows. See [PR #361](https://github.com/AuburnSounds/Dplug/pull/361) for details on how to use it.

- Dplug v8.3 (12th Mar 2019)
  * LV2 plug-in format support. See any of the examples to see how to use it.
  * `dplug-build` now accepts configurations starting with `"LV2"`.
  * plug-in entry points can be simplified using `mixin(pluginEntryPoints!MyPluginClient);` instead of `version(VST)` blocks.

- Dplug v8.2 (16th Dec 2018)
  * VST3 plug-in format support. See the `distort` and `clipit` example for how to use it.
  * `dplug-build` now accepts configurations starting with `"VST3"`.

  Please note that you must sign a VST3 Agreement with Steinberg in order to redistribute VST3 plug-ins made with Dplug. Whether Dplug is GPLv3-compatible is unknown.


- Dplug v8.0 (7th Oct 2018)

  * Changes to `dplug-build`:
     - New flag `--final` as a shortcut to `--force --combined --build release-nobounds`
     - (macOS) intermediate builds are hidden in `builds/temp`
     - Any `--compiler` value accepted, like DUB does
     - **BREAKING** no more support for single lib LDC on Windows. Use the multi-lib LDC (both 32-bit and 64-bit in the same package).
     - **BREAKING** `licensePath` in `plugin.json` must now point to a Markdown `.md` file or a HTML `.html` file.
     - (macOS) **Ability to build a Mac installer** `.pkg`package with the new `--installer` flag:
       `dplug-build -c VST-FULL -c AU-FULL --installer --final` will build an optimized, signed installer for Mac. You need both an Apple Developer ID "Installer" certificate, and an Apple Developer ID "Application" certificate for this.
    - If no configuration is selected, the first one in `dub.json` is selected (previously: all).
    - Error when specifying a configuration that doesn't exist/with no match.

  * New [rendering architecture](https://github.com/AuburnSounds/Dplug/wiki/Understanding-Dirtiness-in-Dplug): **Raw** and **PBR** layers, the Raw layer is drawn on top of a cached PBR layer. Practically this change means about **2x less CPU usage from GUI, for everyone**.

    Conceptually the updates flow this way: 
    `UIElement.onDrawPBR => mipmapping => ICompositor => UIElement.onDrawRaw => channel swap`

  * **BREAKING** if you have custom widgets:
    - `UIElement.onDraw` is now replaced by `onDrawPBR` and `onDrawRaw` depending on which layer you want to draw. _Note: that if the PBR layer changes, both `onDrawPBR` and `onDrawRaw` will be called since the Raw layer is always on top of the PBR Layer._
    - `UIElement` now has [UIFlags](https://github.com/AuburnSounds/Dplug/blob/master/gui/dplug/gui/element.d#L54) in its constructor to say whether a widget can be animated and where it renders.

  * **BREAKING** if you previously used 0-physical AND pbr-widgets with manual caching:
    - `setDirty` now exists in two versions: `setDirty(UILayer.guessFromFlags)`(default) or `setDirty(UILayer.onlyRaw)`. The latter only exists for PBR widgets that render to both layers, and need a fast render path to the composited RGBA buffer. Most of the time you can still keep using `setDirty()` 
    - removal of the now-useless Physical channel. You can have fast behaviour using `setDirty(UILayer.onlyRaw)` or using widgets without `flagPBR`

  * **BREAKING** if you used color correction from `PBRCompositor`:
    - **Color correction** is now a regular `UIElement` operating on the Raw layer (see examples/distort to implement) _Any kind of post-processing effect can be implemented likewise, provided it works on RGBA8 pixels._ 

  * **BREAKING** if you used `UIBufferedElement`
    - `UIBufferedElement` has been split in `UIBufferedElementRaw` and `UIBufferedElementPBR` depending on which layer you want to bufferize. These widgets allows you to simplify redraw logic and avoid the `dirtyRects` rule.

  * Note that widgets in `dplug:flat-widgets` and `dplug:pbr-widgets` have been updated.
  * Less thread launching for graphics, no PBR or Mipmap thread is launched at all if there is nothing to do.
    Many other graphics optimizations: [#270](https://github.com/AuburnSounds/Dplug/issues/270)


***


- Dplug v7.0 (5th Jul 2018)
  * Starting with v7.1.y, the **D runtime can be enabled back** in so-called "runtime sections" (see `tests/using-runtime`, dangerous feature). Still [buggy](https://github.com/AuburnSounds/Dplug/issues/292) on Linux.
  * **BREAKING** Dropping compatibility of old compilers. New requirements: LDC >= 1.8 and DMD >= 2.078 
  * **BREAKING** VST2 plugin building now depends on the VST SDK being present on the system.
    Point a `VST2_SDK` environment variable to the corresponding `VST2_SDK` directory in the VST SDK.
    This requirement trickles down to building `dplug:host` and related tools.

    _Example:_ `export VST2_SDK=/Users/MyName/vstsdk3610_11_06_2018_build_37/VST_SDK/VST2_SDK`

   **In order to distribute VST2 plug-ins, you MUST sign an agreement with Steinberg.**

  * **BREAKING** Removed deprecated modules `dplug.core.alignedbuffer`, `dplug.pbrwidgets.panel`, `dplug.dsp.envelope` and all symbols marked `deprecated` in v6. This shouldn't break anything if your plug-in was building without warning in v6.

***

- Dplug v6.0 (5th Dec 2017)
  * AAX Native support for Windows and macOS, 32-bit and 64-bit.
  * `plugin.json` needs an additional `category` key. See the accepted values in `dplug.client.daw`.
     The key `CFBundleIdentifierPrefix` is now mandatory.
  * `plugin.json` now has a JSON Schema. Use eg. VSCode to have auto-completion on it.
  * Minimum required Mac OS X version is now 10.8 or later. 
  * Minimum required LDC version is now 1.2 or later.
  * The `release` tool has been renamed to `dplug-build`. For the architecture switch (`-a`), it now only accepts `-a x86` and `-a x86_64` to match what DUB does. `-a x32`, `-a x64` and `-a x86-64` are now disallowed options. 
  * Much improved Linux stability, with many fixes to `x11window.d`.
  * New: list of compatible hosts in the Wiki.

***

- Dplug v5.0 (22th Aug 2017)
  * Linux VST support (64-bit) with X11 windowing.
  * No more need for module.def (need LDC >= 1.1 on Windows).
  * `plugin.json` now optionally parsed at compile-time (recommended).
  * PBR widgets seggregated in the new `dplug:pbr-widgets` subpackage.

  _Known bugs: no MIDI input in Cubase and Bitwig, X11 window backend rarely works. Using v6 recommended._

***

- Dplug v4.0 (2nd Nov 2016)
  * macOS Sierra support fixed (also works in macOS High Sierra).
  * To allow that, the D runtime is now linked with but disabled. No GC, no TLS, no global ctor/dtor.

***

- Dplug v3.0 (9th May 2016):
  * Audio Unit compatibility added, with both Cocoa and Carbon UI. What is still missing from AU: Audio Component API, sandboxing, v3. In other words it's on parity with IPlug but not JUCE.
  * The `release` tool is now much more friendly to use.
  * Special keys in `dub.json` are now expected in a `plugin.json` file next to dub.json. In the future it will be the place of autority for information about a plugin, for now this has to be duplicated in `buildPluginInfo()` override. An empty `plugin.json` is OK, defaults are in place. This file is consumed by the `release` tool.
  * The Wiki became a place to visit.

***

- Dplug v2.0 (6th January 2016)
  * `release` tool now expects a VST or AU configuration, see the `distort` example for details
  * special `dub.json` key `CFBundleIdentifier` became `CFBundleIdentifierPrefix`, see how `distort` works to update your plugins dub.json
  * 10.6 compatibility dropped.

***

- Dplug v1.0 (26th May 2015)
  * initial release, VST support for 32-bit and 64-bit, Windows and Mac