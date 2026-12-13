# Playtime privacy policy

Test builds · 13 December 2026

Playtime displays AI usage limits on your computer. It keeps current readings in memory and saves your display preferences locally. It does not send your readings or account details to the developer, run advertising or analytics, or save a history of your usage.

## Mac App Store edition

This edition reads only the usage files you choose. It checks them for changes every second. It has no network access and does not run provider clients or sign in to your accounts.

Playtime reads up to 512 KiB from each file to find quota records. If you select a session log, that portion may also contain messages or other private text. The app extracts usage information for display and does not save a copy of the log. Choose a file containing only quota data when possible.

The app saves a read-only permission for each file in macOS preferences so it can reopen the file after a restart. To stop watching, expand **Usage files** and click the minus button beside the file. This removes the saved permission and leaves the original file unchanged.

## Direct Mac download and Windows editions

While running, including when minimized, Playtime asks installed command-line clients for account status and usage. Supported clients include Claude Code, Codex, Grok Build and Antigravity. Their responses can include an email address, organization ID, plan, model, remaining allowance, spending limits and reset times. Playtime uses these details to match readings to accounts and show the right limits.

These clients handle sign-in and may contact their providers or keep their own local records. Playtime does not ask for your password or send a model prompt to check usage. It watches for changes to Codex session files to trigger refreshes without opening those files. If you configure a Claude status line file on the direct Mac edition, the app remembers the file path and a hashed account identifier and reads recent quota records from that file.

**Add Claude account** creates a separate local profile for Claude Code. The Mac app saves the profile ID, email and organization ID. Windows saves a hashed account identifier for the profile. Claude Code manages its own login data, which may remain after you uninstall Playtime.

## Clearing local data

Turn off **Open at login** if enabled, then quit Playtime to stop checks. Your selected meter, window preferences and profile information persist across launches. Sign out of separate client profiles before removing their folders if you no longer need them.

- **Mac** — The app uses macOS preferences. The direct download uses the preferences domain `com.cfllc.creditlive`. Its separate Claude and Grok profile folders are `claude-profiles` and `GrokCLI` under `~/Library/Application Support/CreditLive/`. Remove only the profiles you intend to discard. In the Store edition, remove watched files in the app before uninstalling.
- **Windows** — For a packaged installation, use Windows Settings to reset or uninstall the app. For the portable download, remove `%LOCALAPPDATA%\Playtime\preferences.json` to clear settings. Separate Claude profiles are under `%LOCALAPPDATA%\Playtime\ClaudeProfiles`.

Removing Playtime does not delete your provider accounts or original usage files. Provider clients, operating system backups and any file sync services you use manage their own copies.

## Public support requests

Anyone can read public support issues. Keep account names, email addresses, login details, usage files and screenshots with personal details out of public reports.
