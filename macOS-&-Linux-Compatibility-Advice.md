_This page gathers all you need to know to properly support the widest array of macOS customer setup._

## General Advice
- DO Support both `x86_64` and `arm64` architecture on Mac. _You can use different `--compiler` and `--compiler-x86_64` for both._
- DO support the Audio Unit v2 format (Logic is very popular).
- DO create a macOS [installer](https://github.com/AuburnSounds/Dplug/wiki/Dplug-Installer-Guide).
- DO use [notarization](https://github.com/AuburnSounds/Dplug/wiki/Notarization-Guide).
- DON'T target macOS with DMD. Use LDC!

## Aggregated Advice for maximum coverage

- **Currently recommended for Linux:** _Last Update: 4th Nov 2025_
   * LDC 1.41 for Linux `x86_64`, building on Ubuntu 22.04.
      * for very old Linux compat, LDC 1.28 may work but isn't supported anymore.
   * **DO NOT** in any circumstances use LDC >= 1.30 <= 1.39 as you will meet a [distro-dependent issue](https://github.com/ldc-developers/ldc/pull/4742) of not loading.

- **Currently recommended for Mac:** _Last Update: 5th Dec 2023_ 
   * LDC 1.28 to 1.40 for `arm64` for macOS 11.0+ support.
   * LDC 1.28/1.29 for `x86_64` for macOS 10.15 or earlier.
   * Using the `dplug-build --compiler-x86_64` flag to use two different compilers and stitch them in an Universal Binary.
   * Build with Xcode 13 to Xcode 16, Xcode 16 tested to target Catalina 10.15, unknown for lower.
   * Use Dplug **v14.3 or later** to have the `--compiler-x86_64` flag and various macOS fixes. Else, build all with LDC 1.28/1.29.
   * Use Monterey to Sequoia as build platform.
   * Do not enable AVX instructions or later instructions. Going above SSE3 is dangerous.


## Target requirements

_These are the individual constraints per macOS version. The intersection of which gives the above recommendations. This only lists the known constraints, and some of them were forgotten along the years._

- **macOS 15 Sequoia** _(released 16 September 2024)_
  * **As a target:** Xcode >= 13.
  * **As a target:** LDC >= 1.28.
  * **As a build platform:** WARNING Running a D compiler got harder. First try to run them, them unblock them from `System Settings > Privacy and Security` and click "run anyway".

- **macOS 14 Sonoma** _(released 26 September 2023)_
  * **As a target:** Xcode >= 13.
  * **As a target:** LDC >= 1.28.

- **macOS 13 Ventura** _(released October 24, 2022)_
  * **As a target:** Xcode >= 13.
  * **As a target:** LDC >= 1.28.

- **macOS 12 Monterey** _(released October 25, 2021)_
  * **As a target:** Xcode >= 13.
  * **As a target:** LDC >= 1.28.
  * **As a build platform:** First OS that can run Xcode >= 13.

- **macOS 11 Big Sur** _(released November 12, 2020)_
  * **As a target:** Xcode >= 13.
  * **As a target:** LDC >= 1.28.

- **macOS 10.15 Catalina** _(released October 7, 2019)_
  * **As a target:** Xcode >= 13, Xcode <= 16.
  * **As a target:** LDC >= 1.28, LDC <= 1.29.
  * **As a target:** Starting with Catalina, software should be notarized to avoid a warning. And since Nov 2023, **notarization with `notarytool` requires Xcode 13.0+ (Monterey).**
  * **As a build platform:** This is the lowest macOS that can target `arm64` (Catalina can run XCode 12), but cannot notarize anymore other than copying the `notarytool` executable.

- **macOS 10.14 Mojave** _(released September 24, 2018)_
  * **As a target:** LDC >= 1.28, LDC <= 1.29.
  * **As a target:** Xcode <= 14, possibly <= 16?
  * **As a target:** Starting with Mojave, software should be codesigned to avoid a warning. 
  * **As a build platform:** Don't use anything <= 10.14 to release macOS software, else you can't have `arm64` support.

- **macOS 10.13 High Sierra** _(released September 25, 2017)_
  * **As a target:** LDC >= 1.28, LDC <= 1.29.
  * **As a target:** Xcode <= 14, possibly <= 16?

- **macOS 10.12 Sierra** _(released September 20, 2016)_
  * **As a target:** LDC >= 1.28, LDC <= 1.29.
  * **As a target:** Xcode <= 14, possibly <= 16?

- **macOS 10.11 El Capitan** _(released September 30, 2015)_
  * **As a target:** LDC >= 1.28, LDC <= 1.29.
  * Unknown Xcode requirement.
  * Unknown status, some customer report it works, others don't.

- **macOS 10.10 Yosemite** _(released July 24, 2014)_
  * **As a target:** Unknown, this is forgotten knowledge.
  * Unknown status.


