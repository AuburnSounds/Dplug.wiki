# Pre-launch list

There are many things to do before releasing a brand new plug-in. Here is a list to help being organized.

## UX
- [ ] Is the UI fun?
- [ ] Have you made a manual?
- [ ] Have you made a cheatsheet image?
- [ ] Is the UI mostly obvious?
- [ ] Has your plug-in useful presets?

## QA
- [ ] Would the plug-in be useful to you?
- [ ] Do control respond to a way to reset parameters? (often: ALT + click)
- [ ] Is the plug-in impossible to crash?
- [ ] Have you considered the top most items that are deemed important to QAs?
- [ ] Have you made sound examples?

## Performance

- [ ] Have you profiled and optimized your plug-in DSP? 
- [ ] Is your plug-in DSP at least 20x real-time on a low-spec machine?
- [ ] Have you profiled and optimized the UI of your plug-in? 
- [ ] Is your UI taking less than 10% CPU when open?
- [ ] Does your plug-in detect silence to speed up things in DSP?
- [ ] Have you tuned `maxFramesInProcess()` return value? (512 is often a good start)


## PR

- [ ] Have you written a KVR PR?
- [ ] Have you written a newsletter entry?
- [ ] Have you made a launch video?
