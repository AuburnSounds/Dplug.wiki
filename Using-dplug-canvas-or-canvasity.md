# Using `dplug:canvas` or `canvasiry`


Here is a tutorial for using:
- Either the `dplug:canvas`package (Canvas object),
- Or the `canvasity` package (`Canvasity` object).

You will probably end-up using both, depending on the situation.



## 1. Adding as dependency

In your `dub.json`/`dub.sdl`, add either `dplug:canvas` or `canvasity` as dependency.


## 2. Importing

- For `canvasity`:
    ```d
    import gamut;
    import canvasity;
    ```
- For `dplug:canvas`:
    ```d
    import dplug.canvas;
    ```

## 3. Widget member

- For `canvasity`:
    ```d
    private:
        Canvasity canvas;
    ```
- For `dplug:canvas`:
    ```d
    private:
        Canvas canvas;
    ```

## 4. Drawing

- For `canvasity`:
    ```d
    override void onDrawRaw(ImageRef!RGBA rawMap, box2i[] dirtyRects)
    {
        foreach(dirtyRect; dirtyRects)
        {
            auto cRaw = rawMap.cropImageRef(dirtyRect);
            Image img;
            createViewFromImageRef(img, cRaw);
            canvas.initialize(img);
            canvas.translate(-dirtyRect.min.x, -dirtyRect.min.y);

            // ...Draw...
       }
   }
   ```
   Canvasity works on any `gamut` image, while `dplug:canvas` works on `ImageRef`.

- For `dplug:canvas`:
    ```d
    override void onDrawRaw(ImageRef!RGBA rawMap, box2i[] dirtyRects)
    {
        foreach(dirtyRect; dirtyRects)
        {
            auto cRaw = rawMap.cropImageRef(dirtyRect);
            canvas.initialize(cRaw);
            canvas.translate(-dirtyRect.min.x, -dirtyRect.min.y);

            // ...Draw...
       }
   }
   ```

## 5. Features
        

