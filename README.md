# JS Quest — Android App

<p align="center">
  <img src="assets/logo.png" alt="JS Quest logo" width="180">
</p>

<h3 align="center">JavaScript — Programming with Problem Solving</h3>
<p align="center">Designed by <strong>HaSaN</strong></p>

JS Quest is an offline-first JavaScript learning and problem-solving app. It helps learners understand JavaScript, develop logical thinking, and improve problem-solving skills.

## Download

<p align="center">
  <a href="https://github.com/ihasan2008/JS-Quest-App/releases/latest">
    <strong>Download the Latest Android APK</strong>
  </a>
</p>

1. Open the [latest release](https://github.com/ihasan2008/JS-Quest-App/releases/latest).
2. Download the `JS-Quest-*.apk` file.
3. Open the APK on your Android device.
4. If prompted, allow your browser or file manager to install unknown apps.
5. Continue the installation.

Only install APK files published through this repository's official Releases page.

## Features

- JavaScript learning and problem-solving
- English and Bangla content
- Local-first learning progress storage
- Offline-friendly learning experience
- Focused learning environment

## App Preview

<p align="center">
  <img src="assets/screenshots/Screenshot_20261201-041245_28045617.jpg" alt="JS Quest app preview" width="280">
</p>
<p align="center"><sub>JS Quest — Android app preview</sub></p>

## Release Information

| Item | Details |
|---|---|
| App name | JS Quest |
| Current release | [v2026.12.02](https://github.com/ihasan2008/JS-Quest-App/releases/tag/v2026.12.02) |
| Android application ID | `com.hasan.jsquest` |
| App title | JavaScript — Programming with Problem Solving |
| Creator | HaSaN |
| Package | Android APK |

## Verify the APK

Use the checksum file stored in this repository: [SHA256SUMS.txt](https://github.com/ihasan2008/JS-Quest-App/blob/main/Releases/JS-Quest-v2026.12.02/SHA256SUMS.txt). Keep the APK and this checksum file in the same folder.

**Windows PowerShell**

```powershell
Get-FileHash .\JS-Quest-v2026.12.02.apk -Algorithm SHA256
```

Compare the displayed SHA256 value with the value in `SHA256SUMS.txt`.

**Linux / Termux**

```bash
sha256sum -c SHA256SUMS.txt
```

The expected SHA-256 for v2026.12.02 is:

```text
1563c2f47175e18c75ff5712f9cacb0fb2271385ca0659bcd48a569fa9aa1e80
```

## Important Signing Notice

The currently published v2026.12.02 APK is signed with an **Android Debug certificate**. Treat it as a test build, not a production-signed stable release.

Before publishing a production APK:

1. Create a private Android release keystore.
2. Configure the Android project to sign release builds with it.
3. Keep the keystore and passwords in a secure backup.
4. Never commit the keystore, passwords, or signing secrets to GitHub.
5. Use the same signing key for every future update of this app.

## Web Version

- **GitHub Pages:** [Open JS Quest Web](https://ihasan2008.github.io/JS-Quest-Web/)
- **Vercel:** Not published yet.

## Repository Structure

```text
JS-Quest-App/
├── assets/
│   ├── icon.svg
│   ├── logo.png
│   └── screenshots/
│       └── Screenshot_20261201-041245_28045617.jpg
├── Releases/
│   └── JS-Quest-v2026.12.02/
│       ├── JS-Quest-v2026.12.02.apk
│       └── SHA256SUMS.txt
├── README.md
└── RELEASE_NOTES.md
```

This repository is for **Android APK distribution, release files, screenshots, and documentation only**. Android development source code and the web application's source code are maintained separately.

## Related Repository

- [JS-Quest-Web](https://github.com/ihasan2008/JS-Quest-Web) — Web application source and hosting.

---

<p align="center"><strong>JS Quest</strong><br>Learn JavaScript. Think logically. Solve problems.</p>
