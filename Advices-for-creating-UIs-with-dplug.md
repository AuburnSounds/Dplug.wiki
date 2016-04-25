`dplug` implements a relatively complex "PBR" rendering for its UI that takes some time to get used too. Filling 9 channels instead of 3 or 4 can seem overwhelming at first.


Here is how I think you can make the most of it without scratching your head too much.
Though rendering helps a lot, cheating the system is often necessary to get your point across.


## The 9 channels you'll have to fill

(An analogy for 3D developers: the three images you get are akin to a "G-buffer" in 3D rendering, except in software and you don't have drawing primitives that write to more than one map.)

In the diffuse map:
- R, G and B are the red, green and blue albedo aka "base color"
- A is not opacity but Emissive. When A != 0 this pixel emits light to neighbours coloured with its albedo

In the material map:
- R is Roughness (0 => rough / 255 => soft)
- G is Metalness (0 => dielectric / 255 => metal)
- B is Specular (0 => not shiny at all / 255 => shiny)
- A is Physical (0 => just put diffuse RGB as is / 255 => the rest of the material map is used)

In the depth map:
- the only channel is depth (0 => lowest / 65535 => highest)

You always get these three kind of maps at once, but not all widgets need to modify them all.
For example, a widget could be a slope that only affects depth. A text label will only write to the diffuse map, etc.

**Keep in mind this PBR system is completely bypassable by putting 0 in the Physical channel.**
In this case the diffuse map will give the final color (color correction will still be active though).
This is a principal ingredient to have fast rendering for meters and widgets updated at full speed.
You can also use the 9 existing channels in other ways by making a Compositor subclass, however builtin widgets were written with the default one in mind.


## Respecting `dirtyRects`

In the `onDraw()` override, `dirtyRects` is the list of disjointed boxes that should be drawn into. You are not supposed to draw anywhere else in `box2i(0, 0, position.width, position.height)` though that is possible. **However, you can get away with it if your widget is always at top-level (eg: parameters hints).** If widget A must be drawn on top of widget B, then widget B must respect `dirtyRects`.

Widgets are drawn from lower z-order to highest z-order. Its safe to use the current content of the buffers for eg. transparency provided the `dirtyRects` rule is respected by the stack of widgets on top of each-other.


## Keep UIElement positions minimal

It is best to keep the `_position` rectangle of widgets to a minimum. Else their `onDraw()` method might get called for nothing. It is especially expensive for top-level widgets that don't respect `dirtyRects`.
**Widgets with no overlap in _position get drawn in parallel.**


## About the parameters
- Diffuse RGB is where all the interesting stuff happens. **It is the most direct way to give a color to something**. It is very rare to need to use the darkest tones.
- Material map can be filled with much less thought. At first you can leave it entirely uniform _and it's OK_.
- Depth is very powerful, but depth maps resources are 8-bits while the runtime depth map is 16-bit. For precise slopes, you can use runtime functions to draw them. Currently depth-induced shadows are quite short so there is no big sense of actual depth though, so you might want to complete with manual shadows in the diffuse map.

## Steps for making a new UI

### Part 1
- Use a plain rectangle with default depth (~15000), neutral material ( for example `RGBA(128, 128, 128, 255)` ), default emissive (0), default physical (255) and a grey diffuse around white (but probably not full white). Put a default skymap.
- (recommended) Scale all lights by around 1.25f right there to avoid designing a relatively dark UI for the days to come. This will be solved in dplug soon but right now the scaling encourages darkness.
- Keep an emissive channel of 0 everywhere. **Don't be tempted into making everything emit light**, it is doable but creates problem with transparent widgets who have to overwrite the diffuse map.
- Put stock widgets a bit randomly. **You can move them around with right-click in debug mode and resize them with CTRL + right-click.** Have helper functions to shape all widgets at once.
- Put the background in image resources (PNG and non-progressive JPEG supported). Making them reloadable at runtime will save you hours down the road.
- **Keep all widgets, lighting and skybox relatively grey at this point.** The first goal will be to look good in grey.

### Part 2
- Segregate areas of the UI by using a diffuse background, depth background and (early) material background.
- Spend days putting a "paint" layer with text and stuff on the diffuse background. It is very advisable to keep a multi-layer save of the diffuse background which will be very complex at the end. Add colour in this step. Iterate a lot!
- (optional) Manual shadows for knobs look good and are quick to make. Add them in the diffuse.
- (optional) You probably have widgets that need real-time update. To avoid processing too much pixels and display much faster, use 0 in the physical channel and put rendered UI in the diffuse map to precalculate whole areas. This need to be builtin in dplug, but isn't currently. **When an area is precomputed, lighting conditions can't change!**, so learn to do this quickly.

### Part 3
- Tweak the skybox. This is the point where you might want to fine-tune roughness and metalness of your materials.
- Fine-tune lighting conditions. This is the point where you want to cover the full range from black to white, since in OSX 32-bit the curves don't work. You may feel the need to tweak the Specular channel.
- Correct colours with Lift-Gamma-Gain curves.

At this point it should look quite right. There might be better ways to do UIs, it's only what works for me!

