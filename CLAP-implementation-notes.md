_Was asked to do a report while implementing_

- appreciate all the help gotten on the Discord!

- exporting a global instead of a function is a bit odd and I fear for portability and linker issues, since this is new.

- the semantics of returning channel count for ports is not clear if you have ports that have variables number of channels, but the host doesn't implement port-config. In reality, it seems you need to declare the maximum possible number of channels.

- it's not clear if you have (or can) overwrite `audio_outputs` in process call

- it's not clear what to return for `channel_count` in an `clap_audio_port_info_t`. Is this the default port preset to pick when created an untyped track?

- I feel like plugins should have to declare if they can take MIDI2, instead of having note event + MIDI + MIDI2 by default

- it's too late but the use of unsigned int everywhere is a mistake. It's all `int` in JUCE https://docs.juce.com/master/classAudioProcessor_1_1Bus.html for good reason.

- `aspect_ratio_width`/ `aspect_ratio_height` are only used if `preserve_aspect_ratio` is true, but this isn't written in the comments, making it ambiguous.