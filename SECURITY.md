# Security Policy

## Supported Versions

Only the latest release / `main` branch currently receives security updates.

| Version | Supported          |
| ------- | ------------------ |
| Latest (`main`) | :white_check_mark: |
| Older commits   | :x:                |

## Reporting a Vulnerability

Please **do not** report security vulnerabilities, exposed credentials, or sensitive issues through public GitHub Issues or Pull Requests.

Instead, please report them privately using one of the following methods:
1. **GitHub Private Vulnerability Reporting** (if enabled): Go to the **Security** tab → **Advisories** → **Report a vulnerability**.
2. **Direct Email:** Send a message to `[owner-email@example.com]` with the subject line `[SECURITY] Vulnerability Report`.

### What to Expect
* **Acknowledgment:** You will generally receive an acknowledgment within **48 hours**.
* **Updates:** We will keep you updated as we investigate and work on a fix.
* **Resolution:** If a secret or credential is confirmed exposed, we will revoke/rotate it immediately and update our configuration to use environment variables.

## Credential Hygiene
Please never commit `.env` files, API keys, passwords, or App Passwords to this repository. Use environment variables locally and in your deployment settings.
