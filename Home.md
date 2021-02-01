# What is PhishCatch?

PhishCatch is a Chrome extension and Dockerized back-end infrastructure that can both help detect when users enter their enterprise password on external websites, as well as prevent password leaks on impersonated auth pages. Once the extension is installed in a browser, it obeys deployed enterprise management configurations to determine its behavior.

The extension monitors browser activity for when a user enters their password. The behavior of the extension depends on the domain where the password is entered:

### If the site is listed in `enterprise_domains`
When an authentication is successful, the extension captures the password entry, hashes it, and stores the hash locally. It also saves the entered username associated with that domain, as well as a fuzzy dom hash - that is, a representative hash of the page's HTML that can be used to compare similarities to HTML on other sites.

For a visual reference, a green checkmark is shown on the PhishCatch extension icon when on an enterprise domain.

### If the site is not listed in `enterprise_domains`
The extension performs a few contextual actions:
- Shortly after the page is loaded, the extension will hash the dom and check it against saved fuzzy dom hashes. If the hashes match, the extension will trigger a warning alert that this site may be malicious, in order to prevent a password leak before it occurs.
- When text is entered into a password field, the extension hashes the field and compares it to the cached hashes. If there is a match, an alert is triggered.
- The entire password field is hashed with each keystroke, so that external passwords that contain the enterprise passwords will be detected, even if they are not fully identical.
  - For example, say the cached enterprise password is `Password1` and an external password is `Password123`. An alert will be not be triggered for entering `Pa`, `Pass`, or `Password`, but will be triggered as soon as `Password1` is entered.
- The extension also hashes the username and compares it to the cached hashes. This detects and prevents users from accidentally entering their password into username fields, which are generally not hashed or otherwise protected in event logs, making them a password leak that is nearly guaranteed to be in plaintext. The `username_regexes` config option can be used as an additional guard against passwords sneaking in.

### When alerts are triggered
Metadata about the reuse event is sent to the PhishCatch server as configured in by the `phishcatch_server` value. If `phishcatch_server` is not configured, the extension will not initiate any network connections.

Only metadata about the reuse event (username, external domain, referrer, timestamp, etc.) is sent to the server for logging and alerting. Hashes are **only** stored locally and are **never** sent to the PhishCatch server or any other external location.

If the PhishCatch server cannot be reached, the extension will cache the alert and attempt to retransmit them periodically. This is useful if the PhishCatch server can only be reached while on a corporate VPN, or if the route is temporarily down. 

# Configuration overview
The extension uses [Chrome management schema](https://developer.chrome.com/apps/manifest/storage) to obtain deployment configuration settings. These settings should be deploy using the appropriate enterprise management mechanism for the endpoint: Group Policy for domain-joined Windows systems, Jamf Pro configuration profile for managed macOS systems, or other configuration deployment system.

**Mandatory configurations:**
- **enterprise_domains**: The list of domains where entering a enterprise account password is expected and approved.

**Configurations required for remote alerts:**
- **phishcatch_server**: The URL of the PhishCatch server. If this is not supplied then the extension will only display local alerts.
- **psk**: The preshared key configured on the PhishCatch server.

**Optional configurations:**
- **username_selectors**: Allows enterprises to define selectors used to detect username fields on domains listed in `enterprise_domains`. This is currently highly recommended for enterprises not using Azure AD.
- **data_expiry**: The number of days that hashed passwords and usernames are cached locally. The default setting is `90`.
- **display_reuse_alerts**: Display pop-up alerts on the endpoint when reuse is detected. The default setting is `true`.
- **enable_debug_gui**: Allow debug GUI access. The debug GUI shows the current config, currently cached data (usernames, password hashes, etc.), and allows for manual config override. The default setting is `true`.
- **enable_manual_password_entry**: Allows the user to manually populate password hashes in the PhishCatch GUI, in addition to capturing them from enterprise domains. The default setting is `false`.
- **faq_link**: Enables a FAQ button in the PhishCatch GUI that links to an arbitrary URL. If not present, no button will be displayed.
- **ignored_domains**: Configure sites that should be ignored. Usernames and passwords entered into sites on this list will NOT be hashed, stored, compared, or generate alerts. If not present, no domains will be ignored.
- **pbkdf2_iterations**: The number of PBKDF2 iterations used when hashing passwords. The more iterations used, the more difficult the hash will be to reverse, but will also require additional processing resources on the endpoint. The default setting is `100000`.
- **repo_link**: Enables a "Source Code" button in the PhishCatch GUI that links to an arbitrary URL. If not present, no button will be displayed.
- **url_sanitization_level**: Determines the verbosity of the URLs sent in reuse alert webhooks. See [[url_sanitization_level configuration details|Configuring-the-extension#url_sanitization_level]] for options. The default setting is `host`.
- **username_regexes**: Define regexes that usernames must match in order to be stored.

Detailed examples for all configurations are found at [[Configuring the extension|Configuring-the-extension]]

Policy templates for both Windows and macOS are available at https://github.com/palantir/phishcatch/tree/main/policy-templates

## A note about testing
Misconfiguration can lead to both false positives and false negatives. It is recommended that the complete detection and alerting pipeline be tested before full deployment. Please read all of the instructions including blind spots and references before implementing.