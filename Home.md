# What is PhishCatch?

PhishCatch is a Chrome extension and Dockerized back-end infrastructure that can help detect when users enter their enterprise password on external websites.

The extension monitors browser activity for when a user enters their password. The behavior of the extension depends on the domain where the password is entered:
- **If the site is listed in `enterprise_domains`**, the extension captures the password entry for a successful auth, hashes it, and stores the hash locally.
- **If the site is not listed in `enterprise_domains`**, the extension performs a few contextual actions:
  - When text is entered into a password field, the extension hashes the field and compares it to the cached hashes. If there is a match, an alert is triggered.
  - The entire password field is hashed with each keystroke, so that external passwords that contain the enterprise passwords will be detected, even if they are not fully identical.
    - For example, say the cached enterprise password is `Password1` and an external password is `Password123`. An alert will be not be triggered for entering `Pa`, `Pass`, or `Password`, but will be triggered as soon as `Password1` is entered.
  - When text is entered into a username field, the extension hashes the field and compares it to the cached hashes. If there is a match, an alert is triggered. This detects and prevents users from accidentally entering their password into username fields, which are generally not hashed or otherwise protected in event logs, making them a password leak that is nearly guaranteed to be in plaintext.
- **When alerts are triggered**, metadata about the reuse event is sent to the PhishCatch server as configured in by the `phishcatch_server` value.
  - Only metadata about the reuse event (username, external domain, referrer, timestamp, etc.) is sent to the server for logging and alerting. Hashes are **only** stored locally and are **never** sent to the PhishCatch server or any other external location.
  - If the PhishCatch server cannot be reached, the extension will cache the alert and attempt to retransmit them periodically. This is useful if the PhishCatch server can only be reached while on a corporate VPN, or if the route is temporarily down. 

Misconfiguration can lead to false positives and false negatives. It is recommended that the complete detection and alerting pipeline be tested before full deployment. Please read all of the instructions including blind spots and references before implementing.