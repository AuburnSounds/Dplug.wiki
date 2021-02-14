# Pre-launch list

There are many things to do before releasing a brand new plug-in. Here is an example list to help being organized.

## UX
- [ ] Is the UI finished?
- [ ] Have you made explanation material? (manual, tutorials, images)
- [ ] Has your plug-in useful presets? (See [Adding Presets](Adding-presets))
- [ ] (optional) Have you adjusted knob sensitivity with eg. `knob.sensivity = UIKnob.defaultSensivity * 0.95f`?

## Visuals
- [ ] is there still anything in the visuals that detract from the user experience?
- [ ] Have you adjusted colors with color correction and checked on various screens?

## QA
- [ ] Did you send the plug-in to QAs?
- [ ] Would the plug-in be useful to you? To the QAs?
- [ ] Do controls respond to a way to reset parameters? (often: ALT + click)
- [ ] Did you implement a `tailSizeInSeconds` override yet?
- [ ] Have you checked reported latency with the `latency-check` tool?
- [ ] Does your plug-in work in a sampling-rate as low as 11050 Hz? This is important for `auvaltool` validation.

## Performance
- [ ] Have you profiled and optimized your plug-in DSP? 
- [ ] Have you profiled and optimized your plug-in UI?
- [ ] Does your plug-in detect silence to speed up things in DSP? (Warning: this is usually very hard to implement correctly)
- [ ] Have you tuned `maxFramesInProcess()` return value? (512 is often a good start)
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
- [ ] Do you have a CommonMark licence file for inclusion as `"licensePath"`? 
    * Note that `dplug-build` allows the following macros in license files: `$VENDORNAME`, `$PLUGINNAME`, `$PUBLICVERSION`, `$CURRENTYEAR`.    



## Licenses to include by default

Everytime you release a plugin with Dplug, include the following licenses in the final artifact:

```
/*
* AVIR License Agreement
*
* The MIT License (MIT)
*
* Copyright (c) 2015-2020 Aleksey Vaneev
*
* Permission is hereby granted, free of charge, to any person obtaining a
* copy of this software and associated documentation files (the "Software"),
* to deal in the Software without restriction, including without limitation
* the rights to use, copy, modify, merge, publish, distribute, sublicense,
* and/or sell copies of the Software, and to permit persons to whom the
* Software is furnished to do so, subject to the following conditions:
*
* The above copyright notice and this permission notice shall be included in
* all copies or substantial portions of the Software.
*
* THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
* IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
* FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
* AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
* LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
* FROM, OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER
* DEALINGS IN THE SOFTWARE.
*/
```  