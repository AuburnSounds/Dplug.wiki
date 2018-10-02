Here is a WIP document about how dirtness works in Dplug as of v7.


# The Dirty List

In Dplug the UI is made of several `UIElement` organized in a tree.

Upon parameter changes and animation, some `UIElement` get invalidated (possibly partially) through `UIElement.setDirty` or `UIElement.setDirtyWhole`. This starts a chain reaction that ultimately lead to them being redrawn with `onDraw`. However the details are super tricky.

A rectangle based on the window origin is stored in a synchronized manner in a "Dirty List" which is global for the UI (and as such, held by `UIContext`).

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

The Dirty List contains a list of **disjointed** rectangles whose areas have been updated in the diffuse, material or depth map. It signals that such areas should be recompute by the PBR compositor and updated on the screen.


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
       rect <- GUIGraphics.getDirtyRectangle()
       if rect is not empty:
           tell the OS this window needs redrawing

   on OS redraw: // Important: such as to decorrelate actual redraw from dirtiness, in case of CPU overload
       call GUIGraphics.onDraw() on the union of dirty rectangles from one recomputeDirtyAreas() call
```
      



# The `GUIGraphics` object

`GUIGraphics` is an ugly god object which is at the uncomfortable trisection of:
- the `IWindow`, abstract window interface
- the UI tree (of which it's the root)
- and the generic plugin client

As such it coordinates dirtiness.