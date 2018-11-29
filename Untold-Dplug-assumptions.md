Dplug currently make the following assumptions:

- No buses. Each plugin has one input bus and one output bus (at most). At most these buses have 8 channels (AAX client limitation).
- No aux input. External sidechain is not properly supported. It _may_ be supported for VST2 and AU client, but hasn't been tested.
- All plug-in parameters are considered automatable.
- Parameter-smoothing has to be built inside the plug-in. Hence, with VST3 we only take the latest parameter value into consideration for the buffer, since parameter value have to be smoothed anyway.
- Internal bypass parameters are not exported to the host.
- Hence, any attempt of the host to provide parameters at the sub-buffer level
- Latency is fully dependent on the sample-rate. No parameter change can trigger a latency-change for now.

Such assumptions will have to be relaxed long-term.