How would you avoid using DPlug default UI system? 
You can bypass or customize it in several ways.

* If you commit to use `dplug:gui`, then you also get `UIElement` and its restrictions.

  * **Option 1: (easy)** Bypass the compositor with `dplug:flat-widgets`. You may have any RGBA resource and blit it. This is the easiest solution and the one people start with.

  * **Option 2: (intermediate)** You can use PBR with `dplug:pbr-widgets`.
    Be sure to customize lighting in your `PBRCompositor`, or curves to get a distinctive look. However you will be limited by the `PBRCompositor` implementation.

  * **Option 3: (hard)** Make your own `PBRCompositor`. You will get a specific look with your own lighting methods. But you will be stuck with the 9 channels and current mip-mapping. You'll be able to choose a meaning for every channel, or implement more advanced rendering methods.

* **Option 4: (insane)** The most radical solution is not to use `dplug:gui` at all. If you implement `IGraphics`, you can do anything you want with eg: other window libraries, OpenGL, etc... No one has done it yet but it should be possible.