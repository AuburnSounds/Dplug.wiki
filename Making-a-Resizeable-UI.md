The `CliptIt` and `Distort` examples are the reference examples to copy in order to make your UI resizeable.  
**However, it is strongly recommended to read this guide though.**

Here is a step by step guide to make a new or existing UI resizeable.


***


## STEP 1. Create your UI with a `SizeConstraints`.

The constructor of `FlatBackgroundGUI` and `PBRBackgroundGUI`, instead of just a fixed pixel size, can now take a `SizeConstraints` that describes valid user size (and the initial size).


Several options exist to get one `SizeConstraints`.


- `makeSizeConstraintsDiscrete` _(recommended)_

  This allows several discrete size, preserving aspect-ratio. Width and height of the plugin are scaled by the proposed ratio.
  ```d
  static immutable float[7] ratios = [0.5f, 0.75f, 1.0f, 1.25f, 1.5f, 1.75f, 2.0f];
  super( makeSizeConstraintsDiscrete(640, 480, ratios) );
  ```

- `makeSizeConstraintsFixed`

  This doesn't allow resizing. It is the default that happens when no `SizeConstraints` is provided.
  ```d
  super( makeSizeConstraintsFixed(640, 480);
  ```


- `makeSizeConstraintsContinuous`

  This allows a continuous range of scale factors, preserving aspect-ratio. 

  ```d
  super( makeSizeConstraintsContinuous(640, 480, 0.5f, 2.0f) );
  ```
  **This is currently discouraged, as it stresses memory and CPU more, ultimately being less responsive than `makeSizeConstraintsDiscrete`.**


- `makeSizeConstraintsBounds`

  This allows a range of possible width, and a range of possible height, **not** preserving aspect-ratio. 

  ```d
  int defaultWidth  = 640;
  int minWidth      = defaultWidth / 2;
  int maxWidth      = defaultWidth * 2;
  int defaultHeight = 640;
  int minHeight     = defaultHeight / 2;
  int maxHeight     = defaultHeight * 2;
  super( makeSizeConstraintsBounds(minWidth, maxWidth, minHeight, maxHeight, defaultWidth, defaultHeight);
  ```

  This is a better fit for plugins that can adapt their content to different aspect ratios.

***

## STEP 2 - Use the `reflow()` method

### What is `reflow()`?

The `UIElement.reflow()` method is the perfect place to set the `.position` of children widgets (which will in turn call their `reflow()` method).
`UIElement.reflow()` is guaranteed to be called before drawing. **`reflow()` should be relatively quick to avoid visual artifacts.**

_Inside `reflow()` or `onDrawRaw`/`onDrawPBR`, you can access the widget rectangle with the `position` getter._


### Example

This is an example of a `reflow()` method at top-level:
```d
override void reflow()
{
    // necessary only for PBRBackgroundGUI and FlatBackgroundGUI
    super.reflow(); 
    
    // Get a scale factor for how the UI is resized. Note that this example is for fixed aspect-ratio.
    float S = W / cast(float)(context.getDefaultUIWidth());             

    // handy method to know to scale a rectangle
    _myWidget.position = rectangle(517, 176, 46, 46).scaleByFactor(S); 

    // whenever there is a property expressed in pixels, it has to be set in `reflow()`
    _myWidget.fontSizeInPixels = 16 * S;

    // save S factor for line width in onDrawRaw
    _S = S; 
}    
```

***

## STEP 3 - Add a resizer corner widget

In your UI member declaration:
```d
private:
    UIWindowResizer _resizerCorner;
```

In your UI constructor:
```d
addChild(_resizerCorner= mallocNew!UIWindowResizer(context()));
```

In your UI `reflow()`:
```d
int W = position.width;
int H = position.height;
_resizerCorner.position = rectangle(W-30, H-30, 30, 30);
```

***

## STEP 4 - Upscale legacy graphics, resize at runtime (IMPORTANT TO READ)

### Manual work

Obviously, as `FlatBackgroundGUI` and `PBRBackgroundGUI` now scales images to the selected user size, you will have some work to do to upscale existing the graphics to a larger size, in order to avoid blurriness.


### At runtime

At runtime, these larger images are usually downscaled.

**This can be done in two different ways:**

  - **If the image is small** (like a logo), you can use the global resizer in `reflow()`.

  ```d
  override void reflow()
  {
      _imageResized.size(position.width, position.height);
      ImageResizer* resizer = context.globalImageResizer;    // only use this in reflow()
      resizer.resizeImageGeneric(_imageVanilla.toRef(), _imageResized.toRef());
  }
  ```

  - **If the image is large**, then it's not recommended to resize it in `reflow()`.  
    You can use a temporary `ImageResizer` in `onDrawXXX` (see `FlatBackgroundGUI`) or eventually resize only the parts necessary (see `UIFilmstripKnob`).

    **You cannot use the global UI resizer for this, as `onDrawXXX` methods are called concurrently when possible.**

    In those cases, it's better to delay the resize to first-draw because `reflow()` should be a relatively quick method to execute.


