# Playtime

See how much AI usage you have left, right in the Mac menu bar or Windows system tray. Hover for a battery preview. Click to compare plans, reveal an account or pick which percentage stays visible.

## Download the beta

**0.6.0 beta 1** · Early test builds. The Mac app is signed ad hoc and has not been notarized. The Windows executables are unsigned. Your system may block launch. If it does, please wait for a signed release.

| Computer | Download |
| --- | --- |
| Mac with Apple silicon or Intel · macOS 13 or later | [Universal disk image](https://github.com/konsensus-llc/playtime-releases/releases/download/v0.6.0-beta.1/Playtime-0.6.0-macOS-universal.dmg) |
| Windows PC with Intel or AMD · x64 | [Portable Windows app](https://github.com/konsensus-llc/playtime-releases/releases/download/v0.6.0-beta.1/Playtime-0.6.0-Windows-x64.exe) |
| Windows PC with Arm · ARM64 | [Portable Windows app for Arm](https://github.com/konsensus-llc/playtime-releases/releases/download/v0.6.0-beta.1/Playtime-0.6.0-Windows-arm64.exe) |

Windows builds target Windows 10 build 19041 or newer, including Windows 11. The .NET runtime is included. [Release notes](https://github.com/konsensus-llc/playtime-releases/releases/tag/v0.6.0-beta.1) · [SHA-256 checksums](https://github.com/konsensus-llc/playtime-releases/releases/download/v0.6.0-beta.1/SHA256SUMS.txt)

## First launch

1. Install and sign in to a supported client on this computer. Playtime uses existing client sessions. Signing in to a chat website alone may leave a plan unavailable.
2. On Mac, open the disk image and drag Playtime into Applications. On Windows, save the matching executable in a folder you want to keep. Launch the app once. It starts minimized. Check the hidden icons in the Windows tray if needed.
3. Click the pulse icon. Select the small circle beside a plan to keep that reading visible. Open a row to pick a specific limit. Inactive accounts stay in a section at the bottom.

<img src="windows-dashboard.png" width="426" alt="Playtime on Windows showing five active plans, one battery for each, and a collapsed inactive account section">

*Windows dashboard with synthetic readings.*

## What it measures

| Local client | Available readings |
| --- | --- |
| Codex | ChatGPT Work & Codex limits. Chat-only allowances can differ. |
| Claude Code | Five-hour, weekly and model-specific limits such as Fable when reported. Use **Add Claude account** for additional eligible profiles. |
| Antigravity CLI 1.5.28 or later | Antigravity usage pools for Gemini and Claude & GPT. |
| Grok Build CLI 2.x from 2.0.21 | Build usage, including the shared Grok Bot pool for eligible plans. |

Batteries show **remaining** usage. The time beside a battery is its quota reset. Playtime does not report billing renewals. It checks expiration every second. Client checks normally run every 60–90 seconds and can slow down after errors. A dash means no reliable current percentage is available. The app does not send prompts to estimate usage.

[Privacy](PRIVACY.md) · [Report a problem](https://github.com/konsensus-llc/playtime-releases/issues)

Issues are public. Include the app version, operating system and symptoms. Keep personal details, usage logs and credentials out of reports.
