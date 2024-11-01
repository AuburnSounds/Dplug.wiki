_Was asked to do a report while implementing_

- appreciate all the help gotten on the Discord!

- exporting a global instead of a function is a bit odd and I fear for portability and linker issues, since this is new.

- the semantics of returning channel count for ports is not clear if you have ports that have variables number of channels, but the host doesn't implement port-config. In reality, it seems you need to declare the maximum possible number of channels.

- it's not clear if you have to (or even can) overwrite `audio_outputs` in process call. With a bit more time spent with the format, it is understood to be unlikely, but at first one really wonders where to get actual number of channel used for example.

- I feel like plugins should have to declare if they can take MIDI2, instead of having note event + MIDI + MIDI2 by default

- `aspect_ratio_width`/ `aspect_ratio_height` are only used if `preserve_aspect_ratio` is true, but this isn't written in the comments, making it ambiguous.

- In `clap_audio_port_info_t`, the purpose of `port_type` is obscure. No explanation is given to WHY it exists. What happens if that field contradicts `channel_count`?

- Parameter `min_value` and `max_value` cannot be infinities. 
  Parameters extremal values must be isFinite, but this isn't specified.

- Should mention that "floating" windows isn't really expected and the minority case.

- On event `try_push`, what I understand is that the event *event is copied, so our queue can be cleared.
  The lifetime of the sysex buffer is unspecified, who owns that? What happens on push. Who is responsible for making the sysex buffer live. Specify that custom events should be self-contained / copyable, and interior pointers are thus disallowed (NOT TRIVIAL).

- `clap-validator` handles neither `TODO: Handle 'clap_host_params::rescan()'` nor ` TODO: Handle 'clap_host_params::request_flush()'` making some tests a puzzle.

- in `clap_preset_discovery_provider_descriptor_t` it's not clear if the .id returned should be truly unique. Are those identifers namespaced by the plugin itself? My understanding is that yes they should be globally unique like plugin IDs.  Could it be the same as the CLAP plug-in ID? We do `com.company.Plugname.factory`

- for categories, I'd suggest to change "pitch correction" to "pitch", as the effects are often quite related

- honestly have no idea what exactly `CLAP_PROCESS_CONTINUE_IF_NOT_QUIET`, `CLAP_PROCESS_TAIL` and `CLAP_PROCESS_SLEEP` imply, they look extra dangerous to use and hosts will probably mess it up with so few documentation.

- Should I declare 1 location for N factory presets (inside plugin binary) or N location of each 1 preset? I assume, the former. Wasted a bit of time on that.

- no host seems to implement `CLAP_PRESET_DISCOVERY_LOCATION_PLUGIN` apart from clap-validator. For us that means getting more emails and selling less plug-ins.

- preset `location` if file should be an `/absolute-path` (clap-validator will error if not) but this isn't written in spec.

- `clap-validator` pass presets tests even if no filetype is declared.

- MultiTrackStudio comes back with a non-null location in `CLAP_PRESET_DISCOVERY_LOCATION_PLUGIN` mode.

- In `audio-ports-config` extension 
  >  // Once applied the host should scan again the audio ports.  

  I guess "with all flags CLAP_AUDIO_PORTS_RESCAN_xxx" is implied here.