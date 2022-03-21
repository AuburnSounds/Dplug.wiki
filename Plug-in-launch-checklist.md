# Pre-launch list

There are many things to do before releasing a brand new plug-in. Here is an example list to help being organized.

## UX
- [ ] Is the UI finished?
- [ ] Have you made explanation material? (manual, tutorials, images...)
- [ ] Has your plug-in useful presets? (See [Adding Presets](Adding-presets))
- [ ] (optional) Have you adjusted knob sensitivity with eg. `knob.sensivity = UIKnob.defaultSensivity * 0.95f`?
- [ ] Do you agree with parameters range?

## Visuals
- [ ] is there still anything in the visuals that detract from the user experience?
- [ ] Have you adjusted colors with color correction and checked on various screens?

## QA
- [ ] Did you test your plug-in in a real song?
- [ ] Did you send the plug-in to QAs?
- [ ] Would the plug-in be useful to you? To the QAs?
- [ ] Did you implement a `tailSizeInSeconds` override yet? Don't leave the default one!
- [ ] Have you checked reported latency with the `latency-check` tool?
- [ ] Does your plug-in work in a sampling-rate as low as 11050 Hz? This is important for `auvaltool` validation.
- [ ] If you were using live-reload, have you disable Wren live-reload (with filesystem path) for release?

## Performance
- [ ] Have you profiled and optimized your plug-in DSP? 
- [ ] Have you profiled and optimized your plug-in UI?
- [ ] Does your plug-in detect silence to speed up things in DSP? (Warning: this is usually very hard to implement correctly)
- [ ] Have you tuned `maxFramesInProcess()` return value? (512 is often a good start)  
      _It changes CPU usage, and memory usage. You can use `process` or `bench` to find your favourite value. In VST3, allows to modulate parameters faster._
- [ ] Are you sure that no PBR widget is updated on its PBR layer at 60 FPS? 
     * you can use Raw widgets for fast animation instead (consider `dplug:canvas`)
     * or widgets that renders to both Raw and PBR layers, but only update the Raw layers with `setDirty(UILayer.rawOnly)`

## PR
- [ ] Have you written a KVR PR?
- [ ] Have you written a newsletter entry?
- [ ] Have you written a blog entry?
- [ ] Have you made a launch video?
- [ ] Have you made sound examples?

## Legal
- [ ] Have you reproduced copyright notices that must be redistributed in a binary redistribution? (those can go in the user manual or licence)
- [ ] (VST2) Do you have the Steinberg Agreement to release VST2?
- [ ] (VST3) Do you have the Steinberg Agreement to release VST3?
- [ ] (AAX) Do you have the Avid and PACE authorizaton to release AAX?
- [ ] Do you have a CommonMark licence file for inclusion as `"licensePath"`? 
    * Note that `dplug-build` allows the following macros in license files: `$VENDORNAME`, `$PLUGINNAME`, `$PUBLICVERSION`, `$CURRENTYEAR`.    


