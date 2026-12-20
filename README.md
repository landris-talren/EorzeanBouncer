# Eorzean Bouncer
**Version 0.3.1 beta · Dalamud API 15**

Use `/bouncer` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

## Update to the tablet interface

Open `/xlplugins` and update **Eorzean Bouncer**. Keep the existing repository URL.

![Eorzean Bouncer tablet overview with sample venue data](./EorzeanBouncer-Tablet-Preview.png)

*Offline preview with sample data. In-game fonts and spacing may vary.*

Drag the shield or app name to move the tablet. Resize it with the lower-right grip. When the menu collapses to icons, hover over an icon to see its label. Select a counter to open the corresponding page, or use the bottom bar to return to Overview.

Your venue profiles, staff permissions and moderation settings carry over from 0.3.0.

## Before your first shift

**Before testing a bar, enable Preview only in /bouncer → Settings.** With preview off, confirming in the plugin can complete the game’s registration without a second prompt. FFXIV ejects the patron and bars every character on their account for **10 days**. Only the main rightsholder can lift the bar early.

- **Send warning tell** submits the displayed warning immediately, even in preview mode. Check game chat for delivery errors. **Copy tell instead** keeps the manual option.
- **Bar from property** and **Review & bar** require staff confirmation. The plugin checks the patron, venue, role, protection and approval state before attempting the native menu. FFXIV enforces Estate Holder Rights.
- **Manual review** lets you handle registration in the game. If an option is unavailable, a prompt differs or the game requires another acknowledgment, automation stops. Check the barred list before retrying.

This beta passed 97 automated checks. Live game behavior remains unverified. With a consenting volunteer and preview enabled, use **Preview account bar** and select **No** if the game prompt opens. Preview can still approve an existing staff request.

## Install in Dalamud

1. If you previously installed a development DLL, back up your configuration, disable that copy and remove its development path first.
2. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
3. Paste the URL below, click **+**, enable the entry and save.

```text
https://raw.githubusercontent.com/landris-talren/EorzeanBouncer/main/repo.json
```

4. Open `/xlplugins`, search for **Eorzean Bouncer** and select **Install**.
5. Enter the main hall and run `/bouncer`. Check the world, ward and plot in **Venue Configuration** before saving.

Keep the repository enabled for updates. A custom repository distributes executable code. Only install feeds you trust.

Local mode needs no server. Optional live coordination requires a trusted, separately hosted HTTPS relay. Connecting shares character identity, presence and venue records with that server. Keep credentials private and protect any exported reports. No relay or credentials are bundled with this install.

Third-party tools carry account risk. This project is unaffiliated with Square Enix.

## Package verification

SHA-256 of `EorzeanBouncer-0.3.1.zip`

```text
9dbbc809cabb06df2a765869f9f104a5e18ed964bb399ca1eb6bfb9041faca77
```

[Previous 0.3.0 package for manual rollback](./EorzeanBouncer-0.3.0.zip)
