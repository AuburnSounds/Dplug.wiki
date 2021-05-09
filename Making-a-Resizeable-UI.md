The `CliptIt` and `Distort` examples are the reference examples to copy in order to make your UI resizeable.  
**However, it is strongly recommended to read this guide though.**

Here is a step by step guide to make a new or existing UI resizeable.


***


## STEP 1. Create your UI with a `SizeConstraints`.

The constructor of `FlatBackgroundGUI` and `PBRBackgroundGUI`, instead of just a fixed pixel size, can now take a `SizeConstraints` that describes valid user size (and the initial size).


Several options exist to get one `SizeConstraints`.


- `makeSizeConstraintsDiscrete` _(recommended)_

  This allows several discrete size, preserving aspect-ratio. Width and height of the plugin are scaled by the proposed ratio.
  ```
  static immutable float[7] ratios = [0.5f, 0.75f, 1.0f, 1.25f, 1.5f, 1.75f, 2.0f];
  super( makeSizeConstraintsDiscrete(640, 480, ratios) );
  ```

- `makeSizeConstraintsFixed`

  This doesn't allow resizing. It is the default that happens when no `SizeConstraints` is provided.
  ```
  super( makeSizeConstraintsFixed(640, 480);
  ```


- `makeSizeConstraintsContinuous`

  This allows a continuous range of scale factors, preserving aspect-ratio. 

  ```
  super( makeSizeConstraintsContinuous(640, 480, 0.5f, 2.0f) );
  ```
  **This is currently discouraged, as it stresses memory and CPU more, ultimately being less responsive than `makeSizeConstraintsDiscrete`.**


- `makeSizeConstraintsBounds`

  This allows a range of possible width, and a range of possible height, **not** preserving aspect-ratio. 

  ```
  int defaultWidth  = 640;
  int minWidth      = defaultWidth / 2;
  int maxWidth      = defaultWidth * 2;
  int defaultHeight = 640;
  int minHeight     = defaultHeight / 2;
  int maxHeight     = defaultHeight * 2;
  super( makeSizeConstraintsBounds(minWidth, maxWidth, minHeight, maxHeight, defaultWidth, defaultHeight);
  ```

  This is a better fit for plugins that can adapt their content to different aspect ratios.


STEP 2 - add a reflow method

STEP 3 - add a resizer widget

STEP 4 - upscale or adapt existing graphics, using the largest size as reference

STEP 5 - (optional) delay resizing to first draw at that size

In general, `reflow()` should be relatively quick to execute.



