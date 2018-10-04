Here is a WIP document about how dirtiness and graphics work in Dplug as of v7.


# The Dirty List

In Dplug the UI is made of several `UIElement` organized in a tree.

Upon parameter changes and animation, some `UIElement` get invalidated (possibly partially) through `UIElement.setDirty` or `UIElement.setDirtyWhole`. This starts a chain reaction that ultimately lead to them being redrawn with `onDraw`. However the details are super tricky.

A rectangle based on the window origin is stored in a synchronized manner in the "Dirty List" which is global to the UI (and as such, held by `UIContext`).

```d
class UIContext
{
...
    // This is the global UI list of rectangles that need updating.
    // This used to be a list of rectangles per UIElement,
    // but this wasn't workable because of too many races and
    // inefficiencies.
    DirtyRectList dirtyList;
...
}
```

The Dirty List contains a list of **disjointed** rectangles whose areas have been updated in the diffuse, material or depth map. It signals that such areas should be `onDraw` and then recomputed by the PBR compositor and then updated on the screen.


# The `IWindow` interface

At the other end, the window actively (through a timer) pulls "dirtiness" information by calling those related callbacks in `GUIGraphics`.

```d
    void onDraw(WindowPixelFormat pf);
    void recomputeDirtyAreas();
    box2i getDirtyRectangle();
```

Almost all windowing backends approximately do this:

```
   on timer:
       call onAnimate on widgets
       GUIGraphics.recomputeDirtyAreas()
       rect R <- GUIGraphics.getDirtyRectangle()
       if R is not empty:
           tell the OS this window needs a graphical update in R

   on OS redraw(rect R): // Important: such as to decorrelate actual redraw from dirtiness, in case of CPU overload
       call GUIGraphics.onDraw() on the union of dirty rectangles from one recomputeDirtyAreas() call
       update region R of the screen
```
      



# The `GUIGraphics` object

`GUIGraphics` is an ugly god object which is at the uncomfortable trisection of:
- the `IWindow`, abstract window interface
- the UI tree (of which it's the root)
- and the generic plugin client

This unfortunate mission gave birth to the `IWindowListener`.

- `GUIGraphics.recomputeDirtyAreas()` is implemented like this:
   1. Pulls all rectangles from the Dirty List (synchronized) into `_areasToUpdateNonOverlapping`. This step make them disjointed again (there seem to be an inefficiency there).
   2. Create another list of the same rectangles `_areasToRender` but with a margin to account for PBR layer affecting the final layer

- `GUIGraphics.getDirtyRectangle()` is implemented like this:
   1. Return the union of every rectangles in `_areasToRender`

- `GUIGraphics.onDraw()` is implemented like this:
   1. calls `onDraw` on every (even partially) dirty `UIElement` and whatever is below or above it, in order.
      This is where widgets get rendered. Widgets are stable-sorted by z-order before so that the calls are in the right order. If the positions are disjointed, this step may happen in parallel. After this step, the PBR buffers are now updated.
   2. Mipmaps are updated in disjointed(`_areasToRender`)
   3. the PBR Compositor is called, which is potentially the most expensive part
   4. `_areasToUpdateNonOverlapping` is made empty


As complicated as it sounds, there is some essential complexity in this task that perhaps warrant all this. It can probably be simplified.


# Suggested proposal

The goal is to implement #127.

We would have a way for an UIElement to update only a top layer working on composited RGBA instead of PBR layers. 
That composited RGBA buffer would be held at the `GUIGraphics` level.
Essentially we would need open methods to implement this propertly (UIElement + one layer) but well.

**Change #1:**
- There are two "layers", PBR (material before compositing) and Raw (composited/rendered) layer.
- Two separate calls to signify a change: `setDirty(layerRaw)` and `setDirty(layerPBR)`
- Two separate methods to draw on them: `onDrawPBR` and `onDrawRaw`.
  `onDrawPBR` should be called on areas dirtied with `layerPBR`
  `onDrawRaw` should be called on areas dirtied with either, extended in the case of PBR


## Notes

**Is there a way for `GUIGraphics` not to know about PBR?** Doesn't look like so.
