# macOS Compatibility Advice

_This page gathers all you need to know to properly support the widest array of macOS customer setup._

## General
- DO Support both `x86_64` and `arm64` architecture. _You can use different --compiler for both._
- DO support the Audio Unit format and Logic.
- DO create a macOS `--installer` else you won't see macOS sales.
- DON'T target macOS with DMD.

## Aggregated Advice for maximum coverage
- **Currently recommended:** LDC 1.33 for `arm64` and LDC 1.28.0 or 1.29.1 for `x86_64`.
   * Using the `dplug-build --compiler-x86_64` flag to use two different compilers.
   * Build on Xcode 12.2 to Xcode 14.

- **macOS 14 Sonoma**
  * Can't be targeted before Xcode 12.2.
  * Can't be targeted before LDC 1.28
  * Software should be notarized to avoid a warning.

- **macOS 13 Ventura**
  * Can't be targeted before Xcode 12.2.
  * Can't be targeted before LDC 1.28
  * Software should be notarized to avoid a warning.

- **macOS 12 Monterey**
  * Can't be targeted before Xcode 12.2.
  * no particular constraint.
  * Software should be notarized to avoid a warning.

- **macOS 11 Big Sur**
  * Can't be targeted before Xcode 12.2.
  * Software should be notarized to avoid a warning.

- **macOS 10.15 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35 _(untested after)_
  * Software should be notarized to avoid a warning.

- **macOS 10.14 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35 _(untested after)_
  * Starting with Catalina, software should be codesigned to avoid a warning. 

- **macOS 10.13 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35 _(untested after)_

- **macOS 10.12 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35 _(untested after)_

- **macOS 10.11 Catalina**
  * Target `x86_64` arch with LDC 1.28 or LDC 1.29. 
  * Unknown status, some customer report it works, others don't.