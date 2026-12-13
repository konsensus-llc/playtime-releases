# Playtime privacy policy

Test builds · 13 December 2026

Playtime displays AI usage limits on your computer. It saves your display preferences locally. The Store edition for Mac can also cache the latest limits supplied by an optional client status line. It does not send your readings or account details to the developer, run advertising or analytics, or save a history of your usage.

## Mac App Store edition

The Mac App Store test build has no network access. It never signs in to your accounts or launches provider clients. External sources require your permission.

**Selected files and Codex sessions.** Playtime saves read-only bookmarks on your Mac for the quota files and the Codex sessions folder you choose. It checks them every second. If you connect a folder, the grant covers its contents. Playtime looks for Codex rollout logs in dated subfolders and can read the last 512 KiB of each of up to eight recently modified logs per check. It uses only quota events. These portions of logs can include chat text. Playtime does not copy logs or keep a history of chat messages. For individual files, it reads up to 512 KiB each. Prefer reports containing only usage data.

Expand **Sources** and click the minus button beside a source to remove its saved access. The original files stay in place.

**Optional status lines.** If you configure a Claude Code or Antigravity status line, that client starts Playtime’s command when it has an update. The input can contain session details, file paths and account information. Playtime saves only the client type, a hashed profile identifier, the latest percentages and check and reset times in its local app container. For Antigravity the hash can include the client-supplied email address. Playtime does not save the original address or the full input.

The app hides readings after three minutes or at reset. Cached values remain on disk until replaced or cleared. First remove the Playtime command from the client’s status line settings to stop updates. Then select **Clear readings** under **Sources**, or **Clear expired readings** on the empty dashboard. This clears all status line profiles.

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
