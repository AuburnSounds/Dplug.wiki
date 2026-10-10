_This is a tutorial to explain how to notarize your macOS installer._  
**_Important: In order to notarize your software for macOS distribution, you need to [have an installer](Dplug-Installer-Guide) in the first place._**

**Step 1**

You can only notarize plug-ins that have been codesigned with an Apple certificate.  

See the [Dplug Installer Guide](Dplug-Installer-Guide) for how to codesign plug-ins and get these certificates.


**Step 2**

Create app-specific passwords for `altool`. Add these passwords to your keychain. 

  1. Connect to https://appleid.apple.com/
  2. Once log on, click on `Sign-In and Security` > `App-Specific Passwords` > `Generate an app-specific password`
  3. Fill the pop-up with "ALTOOL"
  4. The system will generate a password : xxxx-xxxx-xxxx-xxxx
  5. Copy it into a text editor and don't loose it !
  6. Open a terminal and edit your ".bash_profile" file
  7. Add the following line : export ALTOOL_SPECIFIC_PASSWORD="xxxx-xxxx-xxxx-xxxx"
  8. Replace the xxxx-xxxx-xxxx-xxxx by the password generated in step 4.
  9. Save your file and reload the terminal to force the system to load the changes.
  10. That's it, you should be able to notarize your plugin. A world of opportunity awaits.

Alternatively, follow this tutorial below:
- [SD notary: Notarizing Made easy](https://latenightsw.com/sd-notary-notarizing-made-easy/) **(see section "App-specific password")**


**Step 3**

Add 3 keys to your `plugin.json`.

  - `vendorAppleID` is your Apple ID identifier, used for notarization services:
  - `appSpecificPassword-altool` is the App Specific Password created with the method in Step 3, for `altool`.
  - _(deprecated)_ `appSpecificPassword-stapler` is the App Specific Password created with the method in Step 3, for `stapler`. The two passwords can eventually be the same if configured that way.

  **Example:**
  ```json
      "vendorAppleID": "my-contact@wittyaudio.com",
      "appSpecificPassword-altool": "zegz-tyui-azpr-soln"
  ```

> **Alternatively,** you can use a single `"keychainProfile-osx"` key in you `plugin.json` that replaces the above 3 keys. This will use the `--keychain-profile` flag.


**Step 4**

Build your Mac plug-ins normally with `dplug-build`, using both the  `--installer` and `--notarize` switches.



**REQUIREMENTS**

Notarization requires at a minimum:
- Xcode 10 or superior,
- Dplug v9.0.2 or superior,
- PACE Eden Tool v5 or superior (if you want AAX support).


**References:**
- [Notarizing Your App Before Distribution](https://developer.apple.com/documentation/security/notarizing_your_app_before_distribution)
- [Dplug Installer Guide](./Dplug-Installer-Guide)