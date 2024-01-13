There is one or two very polymorphic bug in Mac support.

## Summary
My newer gut feeling is that we have drawRect happening on a mouseMove event and it leads to a race condition with width/height of _wfb and NSDataProvider. CIImage would be "masking that", and now CoreGraphics does more extensive number of bytes validation probably because of a security update. Or it's a x86_64 Apple bug.

- seen in the wild with Panagement, Graillon, Inner Pitch, probably affects all plugins.
- pretty sure it was only ever seen with x86_64 arch (Intel Mac)
- Would explain the huge variability in OS, formats, DAW, and lack of repro at times.
  (Only repro is in #741 itself)
- bug seems to come in macOS update from Nov22, to be fixed approximately a year later.
- Related? https://github.com/juce-framework/JUCE/commit/b66f78bacff656fbb0dcf7f86d74567443de8081 Need to validate that workaround => yes, that works
- a problem is that Catalina 10.15 doesn't have the same number of CGRect when calling drawRect vs 10.14, so it may or not affect outcome.

### Issue #741 (Dec 7, 2022) => repro then no repro
  - Link: https://github.com/AuburnSounds/Dplug/issues/741
  - Confirmed: yes, repro on 10.14 but not 10.15.7
  - Behaviour: crash on resize or instantiation.
  - Explanation: Related to CGImageCreate within a mouse handler.
  - Seen on:
    - **macOS** == 10.14 and most likely < 11.0
    - **daw =** Live 10 or 11 I think
    - **plugin =** Graillon 2.6 but not 2.7 (no CGImageCreate in 2.6)
    Probably DAW and format independent, some formats masks the issue.
    Crash less likely to happen in VST2 than AU.


### Issue #761 (Mar 1, 2023) => no-repro
  - Link: https://github.com/AuburnSounds/Dplug/issues/761
  - Confirmed: not tested.
  - Behaviour: Crash on load, or later.
  - Seen on:
    - **macOS** == 10.14
    - **daw =** == Studio One 6.0.2.91029
    - **plugin =** Graillon 2.7 in VST3 or AU, but not in VST2

### Issue #769 (Apr 18, 2023)
  - Link: https://github.com/AuburnSounds/Dplug/issues/769
  - Confirmed: not tested.
  - Behaviour: crash on load, or later.
  - Seen on:
    - **macOS** == 13.3.1
    - **daw =** == Live 10.1.43
    - **plugin =** Graillon 2.7

### Issue #772 (Jun 14, 2023)
  - Link: https://github.com/AuburnSounds/Dplug/issues/772
  - Confirmed: not tested.
  - Behaviour: crash.
  - Seen on:
    - **macOS** == 12.6.6
    - **daw =** == Cubase 12 Pro
    - **plugin =** Graillon 2.7

### Issue #774 (Jun 19, 2023)
  - Link: https://github.com/AuburnSounds/Dplug/issues/774
  - Confirmed: not tested. Customer say downgrade did fail, probably because you can't downgrade a macOS bundle...
  - Behaviour: crash.
  - Seen on:
    - **macOS** == 10.15.7
    - **daw =** Logic 10.6
    - **plugin =** Graillon 2.7

### Issue #790 (Aug 28, 2023)
  - Link: https://github.com/AuburnSounds/Dplug/issues/790
  - Confirmed: no. And not reproduced, either on 10.14 or 13.6. So it's not really about macOS version.
  - Behaviour: crashes, probably.
  - Seen on: 
    - **macOS** == 10.15 and a v12?
    - **daw =** Live 10
    - **plugin =** probably Graillon 2.7

### Issue #806 (Oct 20, 2023)
  - Link: https://github.com/AuburnSounds/Dplug/issues/806
  - Confirmed: no.
  - Behaviour: crash on instance. 
    Crash with instantiating.
  - Seen on: 
    - **macOS** == 11.6 
    - **daw =** Live 10
    - **plugin =** Graillon 2.7
    Hypothesis is that it needs Intel macOS.
  - **Note:** a friend had crash on instancing but create by iZotope plugins (when viewed through Console), and wrongly attributed it to Lens.

### Issue #834.C (11 Oct 2023) 
   - Link: https://github.com/AuburnSounds/Dplug/issues/834
   - Confirmed: not tested
   - Behaviour: crash on resize.
   - Seen on: 
     - **macOS** == 10.13 (High Sierra) 
     - **daw =** Vienna Ensemble Pro Server (???)
     - **plugin =** Inner Pitch
     - **format =** ???

### Issue #834.B (21 Oct 2023) 
   - Link: https://github.com/AuburnSounds/Dplug/issues/834
   - Confirmed: not tested
   - Seen on: 
     - **macOS** == 12.7 (Monterey) 
     - **daw =** Live 11
     - **plugin =** Panagement (probably 2.5.1)
     - **format =** VST3 instantied on top of VST2

### Issue #834.A (15 dec 2023) 
   - Link: https://github.com/AuburnSounds/Dplug/issues/834
   - Confirmed: not tested
   - Seen on: 
     - **macOS** == 12.xxx (Monterey) 
     - **daw =** Live 11.3.10
     - **plugin =** Panagement (probably 2.5.1)
     - **format =** "I can use my VST3 plugin fine, but it keeps crashing with VST2 or AU."