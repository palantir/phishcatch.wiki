# PhishCatch 
PhishCatch is a Chrome extension and Dockerized back-end infrastructure that can help detect when users enter their enterprise password on external websites.

The extension monitors browser activity for when a user enters their password. The behavior of the extension depends on the domain where the password is entered:

- If the site is listed in the `domains` configuration, the extension captures the password entry for a successful auth, hashes it, and stores the hash locally.
- If the site is not listed in the `domains` configuration, the extension hashes the entry field and compares it to the cached hashes. If there is a match, an alert is triggered. For non-enterprise domains, the entire password field is hashed with each keystroke, so that external passwords that contain the enterprise passwords will be detected, even if they are not fully identical.
  - For example, say the cached enterprise password is `Password1` and an external password is `Password123`. An alert will be not be triggered for entering `Pa`, `Pass`, or `Password`, but will be triggered as soon as `Password1` is entered.
- Hashes are only stored locally and are never sent to the PhishCatch server. Only metadata about the reuse event (username, external domain, referrer) is sent to the server for logging and alerting.

Misconfiguration can lead to false positives and false negatives. It is recommended that the complete detection and alerting pipeline be tested before full deployment. Please read all of the instructions including blind spots and references before implementing.