_This page gathers all you need to know to properly support the widest array of macOS customer setup._

## General Advice
- DO Support both `x86_64` and `arm64` architecture. _You can use different `--compiler` and `--compiler-x86_64` for both._
- DO support the Audio Unit format and Logic.
- DO create a macOS `--installer` else you won't see macOS sales.
- DON'T target macOS with DMD.

## Aggregated Advice for maximum coverage

- **Currently recommended:** _Last Update: 5th Dec 2023_ 
   * LDC 1.28 to 1.35 for `arm64`.
   * LDC 1.28/1.29 for `x86_64`.
   * Using the `dplug-build --compiler-x86_64` flag to use two different compilers and stitch them in an Universal Binary.
   * Build with Xcode 12.2 to Xcode 14.
   * Use Dplug v14.2 or later to have the `--compiler-x86_64` flag. Else, build all with LDC 1.28/1.29.
   * Use Catalina to Sonoma as build platform.

- **macOS 14 Sonoma**
  * Can't be targeted before Xcode 12.2.
  * Can't be targeted before LDC 1.28.
  * Software should be notarized to avoid a warning.

- **macOS 13 Ventura**
  * Can't be targeted before Xcode 12.2.
  * Can't be targeted before LDC 1.28.
  * Software should be notarized to avoid a warning.

- **macOS 12 Monterey**
  * Can't be targeted before Xcode 12.2.
  * Software should be notarized to avoid a warning.

- **macOS 11 Big Sur**
  * Can't be targeted before Xcode 12.2.
  * Software should be notarized to avoid a warning.

- **macOS 10.15 Catalina**  
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35.
  * Software should be notarized to avoid a warning.
  * **As a build platform:** Lowest macOS that can target `arm64` (can run XCode 12).

- **macOS 10.14 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35.
  * Starting with Catalina, software should be codesigned to avoid a warning. 

- **macOS 10.13 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35.

- **macOS 10.12 Catalina**
  * Target `x86_64` arch with LDC 1.28 to LDC 1.35.

- **macOS 10.11 Catalina**
  * Target `x86_64` arch with LDC 1.28 or LDC 1.29.
  * Unknown status, some customer report it works, others don't.