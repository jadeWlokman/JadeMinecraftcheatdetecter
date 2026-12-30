# Security Policy

## Supported versions

| Version | Supported |
| --- | --- |
| 2.4.x | Yes |
| < 2.4.0 | No |

## Reporting a vulnerability

Please **do not** open a public issue for security problems, bypasses, or cases where
the scanner reports a false negative on a known cheat artifact.

Use GitHub's private vulnerability reporting:

1. Open the repository's **Security** tab.
2. Click **Report a vulnerability**.
3. Include the affected version, Windows version, loader and Minecraft version, the
   steps to reproduce, and any relevant log or report excerpt.

You can also contact the maintainer through the repository's GitHub profile if private
reporting is unavailable.

## What to expect

- Initial acknowledgement within **72 hours**.
- A triage decision (accepted, needs more information, or out of scope) within
  **7 days**.
- Credit in the release notes for accepted reports, unless you prefer to remain
  anonymous.

## Scope

In scope:

- False negatives or bypasses in signature, hook, overlay or bytecode detection.
- Crashes or unsafe behavior in the launcher or scanner when processing crafted mod
  archives, manifests, or file names.
- Integrity issues in the verification code flow.

Out of scope:

- Issues that require an already-compromised machine or administrator-level malware.
- False positives without a reproducible sample and scan report.
- Support requests for third-party mods, launchers or servers.

## Good practice for reporters

Please remove personal information (usernames, hostnames, access codes, paths) from
reports and logs before attaching them. Never include verification codes or unrelated
personal files.
