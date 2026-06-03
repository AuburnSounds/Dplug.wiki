### Why?

- **Once ported to `numem`, code is compatible with virtually any D runtime, in a way that makes your code reusable whatever the destination.**
- Currently, a Dplug plug-in will link with the official D runtime (druntime + Phobos) but can only use a small part of it.
- The parts that works (`std.math`, `std.traits`, some of `core.xxx`)... are not all tested and work accidentally. Dplug is perhaps only D project that necessitates a D runtime, but disabled, to function. Making our situation uncomfortable and incompatible.
- `nurt` would yield smaller executables, at least 200kb less each.
- `nurt`/`nulib`/`numem` is created by people that truly care about D software **for consumers on consumer machines.** Mainline D mostly care about server software because of current revenue streams.
- `nurt`, hopefully, will avoid catastrophic bugs like the macOS 15.4 upgrade crash.
- `nurt` guarantees no accidental GC usage can happen, while this is a silent crash for Dplug v16.
- `nurt` still allow to use some safe parts of Druntime. 
- `numem` and `nulib` are better designed than adhoc `dplug:core`.
- Phobos is being remade (v3) and a GC incompatible with Dplug is being added (takeover of pthread_create). `nurt` is a hedge against future likely bugs.


### How do I throw/catch exceptions?

In general: **you don't** in Dplug audio plug-ins.

### How do I allocate and deallocate objects?
- With regular D: 
  ```d
  auto obj = new MyObject(); // not allowed in a Dplug plug-in
  destroy(obj);
  ```
- With `dplug:core`: 
  ```d
  auto obj = mallocNew!MyObject(); // Deprecated, but still work.
  destroyFree(obj);
  ```
  **Still the preferred method in audio plug-ins.**

- With `numem`: 
  ```d
  auto obj = nogc_new!MyObject(); // Future way Dplug >= v17 
  nogc_delete(obj);
  ```
  But because `nogc_new` and `nogc_delete` might throw, for DPlug plug-ins it is still recommended to keep using `mallocNew` and `destroyFree` unchanged. They just use `numem` under the hood.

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

### What does using `numem` implies?
- `numem` has no dependencies and seem to work with any D compiler. Same for `nulib`.
- Then, if `nurt` is optionally used, then a lot of Phobos is unavailable.


### Why do some `std.math` functions still work?

Because they don't generate code in the object file, so you don't have to link with it.

- **Known `std.math` working with `nurt`:** cos, sin, floor, ceil, round, sqrt
- **Known `std.math` NOT working with `nurt`:** tan, exp, pow, log, ldexp, exp2, log10
  In general for those you should use instead: `core.stdc.math` however be aware the results might be slightly different from Phobos, and this needs careful analysis.
