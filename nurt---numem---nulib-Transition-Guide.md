### How do I throw/catch exceptions?

In general: **you don't** in Dplug audio plug-ins.

### How do I allocate and deallocate objects?
- With regular D: 
  ```d
  auto obj = new MyObject(); 
  destroy(obj);
  ```
- With `dplug:core`: 
  ```d
  auto obj = mallocNew!MyObject(); 
  destroyFree(obj);
  ```
- With `numem`: 
  ```d
  auto obj = nogc_new!MyObject(); 
  nogc_delete(obj);
  ```

### How do I allocate, reallocate, and free slices?

- With regular D:
  ```d
  int[] slice = new int[8];
  slice.length = 12;
  ```
- With `dplug:core`:
  ```d
  int[] slice; 
  slice.reallocBuffer(8); 
  slice.reallocBuffer(12);
  slice.reallocBuffer(0);
  // or else
  int[] slice = mallocSlice!int(8);
  freeSlice(slice);
  ```

- With `numem`:
  ```d
  int[] slice = nu_malloca!int(8); 
  slice = slice.nu_resize(12);
  nu_freea(slice); // or nu_resize(0);
  ```
