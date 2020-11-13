**Step 1**

Install Xcode 10 or superior.
Update your Dplug and use a `dplug-build` built from Dplug v9.0.2 or superior. 

**Step 2** (for AAX support)

Install the PACE Eden Tool v5 or superior. It is yet unknown if Eden v4 can pass notarization.
See the [Dplug AAX Guide](Dplug-AAX-Guide) for AAX building.

**Step 3**

Use signing with Apple-issued certificates. 
See the [Dplug Installer Guide](Dplug-Installer-Guide) for how to codesign plug-ins.


**Step 4**

Create app-specific passwords for `altool` and `stapler`. Add these passwords to your keychain. 

Follow this tutorial below:
- [SD notary: Notarizing Made easy](https://latenightsw.com/sd-notary-notarizing-made-easy/) (see section "App-specific password")


**Step 4**

Add 3 keys to your `plugin.json`.

  - `vendorAppleID` is your Apple ID identifier, used for notarization services:
  - `appSpecificPassword-altool` is the App Specific Password created with the method in Step 3, for `altool`.
  - `appSpecificPassword-stapler` is the App Specific Password created with the method in Step 3, for `stapler`. The two passwords can eventually be the same if configured that way.

  **Example:**
  ```json
      "vendorAppleID": "my-contact@wittyaudio.com",
      "appSpecificPassword-altool": "zegz-tyui-azpr-soln",
      "appSpecificPassword-stapler": "zegz-tyui-azpr-soln",
  ```

**Step 5**

Build your Mac plug-ins normally with `dplug-build`, using both the  `--installer` and `--notarize` switches.



**References:**
- [Notarizing Your App Before Distribution](https://developer.apple.com/documentation/security/notarizing_your_app_before_distribution)
- [Dplug Installer Guide](./Dplug-Installer-Guide)