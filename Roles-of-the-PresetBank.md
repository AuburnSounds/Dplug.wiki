`Preset` is an aggregate (preset name + N normalized parameters)

`PresetBank` is an aggregate (M presets + "current" index)

`PresetBank` and `Preset` fulfills many different roles that we need to analyze.


## What different modules need from Presets and the PresetBank:

`dplug.client.client.Client`
   - holds factory presets
   - gives access to the PresetBank as a part of itself
   - can create a default Preset

LV2 Client:
   - doesn't need the presetbank to save/restore, the host deals with that with parameters
   - ergo, upgrading chunks would not allow state without using the LV2 extension for this
   - generating the LV2 presets iterate the PresetBank and hence keep the normalization to make the .ttl

VST3 Client:
   - save/restore is with state chunks from the presetbank
   - can get preset names (but not set them)
   - expose a fake program change parameter, which is used by the host to change the preset (again: normalized)
   - setting this parametese calls `_presetBank.loadPresetFromHost`, which does the following:
      *


    loadPresetFromHost


`PresetBank`