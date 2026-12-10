# Security & Privacy Policy

## 100% Offline & Local-Only Architecture
**A-Level Labz** is engineered to run completely offline on your Windows PC:

- **Zero Telemetry & Zero Tracking:** No analytics, crash uploaders, advertising SDKs, or background network requests.
- **Zero AI APIs or Accounts:** All exam generation, symbolic math solving, grading, visualisations, and spaced-repetition scheduling run locally on your machine.
- **Strict Desktop Isolation:** The desktop application enforces Electron `contextIsolation`, `sandbox`, disabled `nodeIntegration`, strict `Content-Security-Policy`, blocked untrusted navigations/popups, and denied camera/microphone/location permissions.
- **Local Save Integrity:** Your study progress (`study-hub-data.json`) is stored locally in your Windows user profile (or your chosen local sync folder) using atomic writes, automatic `.bak` recovery, and HMAC-SHA256 integrity verification.

## Verifying Official Downloads
Always download **A-Level Labz** exclusively from the official GitHub Releases page and verify the installer's SHA-256 checksum before running:

```powershell
Get-FileHash .\A-Level-Labz-Setup-1.0.0.exe -Algorithm SHA256
```

## Reporting a Security Issue
If you discover a security vulnerability or integrity bypass in **A-Level Labz**, please **do not** disclose it publicly in an open issue. Instead:

1. Use GitHub's **Private Vulnerability Reporting** ("Report a vulnerability") under the **Security** tab of this repository, or
2. Open a minimal private contact request describing the affected version (`v1.0.0`) and reproduction steps.

We aim to acknowledge reports promptly and address verified issues in the next release build.
