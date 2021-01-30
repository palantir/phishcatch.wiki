# Installing from the Chrome Web Store
PhishCatch is available as a published extension in the Chrome Web Store, and can be installed from there: https://chrome.google.com/webstore/detail/phishcatch/jgegnlkclgfifjphjmijnkmicfgckmah

All references in this wiki will use the Chrome Web Store extension ID `jgegnlkclgfifjphjmijnkmicfgckmah` in the relevant configuration locations.

## Force-installing the extension
Setting a force-install policy causes the extension to be installed silently, without user interaction, and prevents users from uninstalling or turning off the extension. This is the preferred installation option as it ensures the most coverage.

If the extension is installed from the Chrome Web Store, only the extension ID is required. If installing from a source other than the Chrome Web Store (i.e. you are packing and hosting the extension on your own internal network), the ID of the packed extension will need to be followed by a semicolon (;) and the URL of the Update Manifest XML. For details on self-hosting extensions, see the [Chrome extension developer resources](https://developer.chrome.com/extensions/hosting).

Note that force-installing an extension will disable Chrome's Developer Tools for this extension by default, in order to prevent users from altering the extension source code. This behavior can be modified with the DeveloperToolsDisabled policy.

**Reference**: https://cloud.google.com/docs/chrome-enterprise/policies/?policy=ExtensionInstallForcelist

### Windows (GPO)
```
SOFTWARE\Policies\Google\Chrome\ExtensionInstallForcelist\01 (REG_SZ) = jgegnlkclgfifjphjmijnkmicfgckmah
```

### macOS
```
<dict>
  <key>ExtensionInstallForcelist</key>
  <array>
    <string>jgegnlkclgfifjphjmijnkmicfgckmah</string>
  </array>
</dict>
```

## Re-enabling Developer Tools

By default, force-installing an extension will disable Chrome's Developer Tools for this extension, but will remain available in all other contexts. However, it may be useful to access Developer Tools for this extension for troubleshooting.

**Reference**: https://cloud.google.com/docs/chrome-enterprise/policies/?policy=DeveloperToolsAvailability

### Windows (GPO)
```
SOFTWARE\Policies\Google\Chrome\DeveloperToolsAvailability (REG_DWORD) = 0x1
```

### macOS
```
<dict>
  <key>DeveloperToolsAvailability</key>
	<integer>1</integer>
</dict>
```

## Allowing installation when extensions are blocked by default

If the ExtensionInstallBlocklist policy is set to `*`, the extension ID will need to be added to the allowlist in order to be installed normally. Extensions installed via ExtensionInstallForcelist are not subject to the blocklist, but it is prudent to explicitly add them to the allowlist regardless.

**Reference**: https://cloud.google.com/docs/chrome-enterprise/policies/?policy=ExtensionInstallAllowlist

### Windows (GPO)
```
SOFTWARE\Policies\Google\Chrome\ExtensionInstallAllowlist\01 (REG_DWORD) = jgegnlkclgfifjphjmijnkmicfgckmah
```

### macOS
```
<dict>
	<key>ExtensionInstallAllowlist</key>
	<array>
		<string>jgegnlkclgfifjphjmijnkmicfgckmah</string>
	</array>
</dict>
```

# Building and installing from source

If you would prefer to build your extension from source, you will need to fully pack the extension source code from this repo to generate a .crx file and a private key. While the source code for most extensions can be loaded "unpacked" into Chrome, this extension relies on the unique and static extension ID generated during packing to leverage the enterprise management configuration options.

To generate a packed extension:
1. Download the source code from this repo.
2. In Chrome, open [chrome://extensions/](chrome://extensions/) and enable the "Developer mode" toggle in the top right.
3. Click the "Pack extension" button and select the `extension` folder from your local copy of this repo as the "Extension root directory".
4. Click "Pack extension". This will produce a .crx file (the extension itself) and a .pem private key file.
5. The .crx file can be installed in Chrome locally, hosted on a network share, or whatever distribution method you will be using.
6. The .pem file will need to be stored in a secure location, as it is necessary for maintaining a consistent extension ID if the .crx file needs to be updated.
7. To update the .crx file, perform the same steps 1-3, but at step 4 include the .pem file created during the initial packing as the "Private key file (optional)". This will publish a new .crx with the same extension ID as before.

## Force-installing the extension when built from source
As with installing from the Chrome Web Store, setting a force-install policy causes the extension to be installed silently, without user interaction, and prevents users from uninstalling or turning off the extension. This is the preferred installation option as it ensures the most coverage.

The primary difference is that if you are packing and hosting the extension on your own internal network, the ID of the packed extension will need to be followed by a semicolon (;) and the URL of the Update Manifest XML. For details on self-hosting extensions, see the [Chrome extension developer resources](https://developer.chrome.com/extensions/hosting).


**Reference**: https://cloud.google.com/docs/chrome-enterprise/policies/?policy=ExtensionInstallForcelist

### Windows (GPO)
```
SOFTWARE\Policies\Google\Chrome\ExtensionInstallForcelist\01 (REG_SZ) = generatedextensionidgoeshere;https://PATH-TO-INTERNAL-RESOURCE/updates.xml
```

### macOS
```
<dict>
  <key>ExtensionInstallForcelist</key>
  <array>
    <string>generatedextensionidgoeshere;https://PATH-TO-INTERNAL-RESOURCE/updates.xml</string>
  </array>
</dict>
```

## Allowing installation when extensions are blocked by default

If the ExtensionInstallBlocklist policy is set to `*`, the extension ID will need to be added to the allowlist in order to be installed normally. Extensions installed via ExtensionInstallForcelist are not subject to the blocklist, but it is prudent to explicitly add them to the allowlist regardless.

**Reference**: https://cloud.google.com/docs/chrome-enterprise/policies/?policy=ExtensionInstallAllowlist

### Windows (GPO)
```
SOFTWARE\Policies\Google\Chrome\ExtensionInstallAllowlist\01 (REG_DWORD) = generatedextensionidgoeshere
```

### macOS
```
<dict>
	<key>ExtensionInstallAllowlist</key>
	<array>
		<string>generatedextensionidgoeshere</string>
	</array>
</dict>
```