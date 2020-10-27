_Options_ are Dplug's way to:

1. Introduce optional breaking behaviour outside of a major tag. **Such an option is a "future option" and will start with `futureXXXX` as a prefix.**

2. Maintain older behaviour after a breaking change, to ease transitions. **Such an option is a "legacy option" and will start with `legacyXXXX` as a prefix.**

The vehicle for this is **D version identifiers**, that can be provided to DUB using `"versions"`.

**Example:** 

Put this line in your `dub.json` top-level:

```json

"versions": ["futureMouseOver"],

```
to get the new behaviour for mouse-over.

Configuration options are created as a last resort strategy. **Every configuration option is breaking**, they exist to let you upgrade behaviour at your own pace, or to avoid breaking plug-in user sessions. This page is the reference to know what they are and if you need to take action.



# Pending Dplug's Options

These options will be the default in the future. You can define the futureXXX version identifier to get the future behaviour in advance.


There are no pending options right now.




# Accepted Dplug's Options

_These options are now the default. But you can define the `legacyXXX` version identifier to get the previous behaviour._


## `MouseCursor`

**Name:** `futureMouseCursor` or `legacyMouseCursor`

**Goal:** With the new mouse cursors, windowing will poll the mouse cursor required by graphics and will change it using OS calls. Previously, there were no mouse cursor change which is worse for the UX.

**Introduced in:** Dplug v9

**Made default in:** Dplug v10

**What is breaking?**: 
   * Mouse cursor is now changing, and this needs to be checked on existing products. In doubt, use `legacyMouseCursor`.
   * Widgets need to use the `UIElement.setCursorWhenDragged(MouseCursor cursor)` and `UIElement.setCursorWhenMouseOver(MouseCursor cursor)` to have the proper cursor set in operation. Check the implementation of `dplug.gui.context.UIContext.getCurrentMouseCursor()` to see the selection algorithm.


## `AUHighResolutionParameters`

**Name:** `futureAUHighResolutionParameters` or `legacyAUHighResolutionParameters`

**Goal:** `AUHighResolutionParameters` enables `kAudioUnitParameterFlag_IsHighResolution` flag on AU plugins, which makes AU use higher resolution for parameters.

**Introduced in:** Dplug v9

**Made default in:** Dplug v10

**What is breaking?**: AU wont check if `kAudioUnitParameterFlag_IsHighResolution` flag changed, so **all existing automation will break**. Use `legacyAUHighResolutionParameters` if you have existing products and don't want an incompatible version right now.


## `PBRNormals`

**Name:** `futurePBRNormals` or `legacyPBRNormals`

**Goal:** `PBRNormals` enables a more accurate normal algorithm for PBR plug-ins, that use a modified RANSAC algorithm. This algorithm test 24 possible planes and weigth them depending on the number of neighbours they contain. To get the same performance, it's highly advised to have flat areas: there is an early exit if all neighbours of a pixel fall under the same plane.

**Introduced in:** Dplug v9

**Made default in:** Dplug v10

**What is breaking?**: Small visual change in PBR plug-ins. Things will look a bit more schematic and detailed. Enable the use of rotating depth textures in PBR. This is also much slower if you have large PBR layer updates and the underlying surface isn't flat.


## `BlinnPhong`

**Name:** `futureBlinnPhong` or `legacyBlinnPhong`

**Goal:** `PassSpecularLight` was using the Phong algorithm for specular highlight, but the Bliin-Phong algorithm is more commonly used, as it avoids a class of artifacts. The actual difference in graphics quality is very limited.

**Introduced in:** Dplug v9

**Made default in:** Dplug v10

**What is breaking?**: Very small visual change in PBR plug-ins, on specular highlights. Small change in luminosity of the specular pass too.


## `MouseOver`

**Name:** `futureMouseOver` or `legacyMouseOver`

**Goal:** `MouseOver` fixes occurence of several `isMouseOver` at once, which is confusing for users. The old behaviour is buggy (several widgets are seen as selectable at once), but fixing this can introduce priority bugs in the UI (ie. zOrder was secretly wrong) and it is really recommended to check UIs carefully.

**Introduced in:** Dplug v8

**Made default in:** Dplug v9

**What is breaking?**: The fix force to be more correct with partially overlapping widgets, that do not disambiguate yet with `contains` and/or zOrder. If you don't, widget that were expecting to get `isMouseOver` might not get it because some incorrect, possibly invisible widget is overlapping them. The fix is usually to override `contains` for the invisible widget that takes `isMouseOver` for itself wrongly. 

**Take-away**: **Check your UIs** when upgrading to Dplug v9, or use `legacyMouseOver`.