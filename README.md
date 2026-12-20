# Eorzean Bouncer
**Version 0.3.2 beta · Dalamud API 15**

Use `/bouncer` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

## Request to Leave

Update **Eorzean Bouncer** in `/xlplugins` using the existing repository URL. Open `/bouncer`, choose **Patrons**, verify the guest’s name and home world, then click **Request to Leave**. One click submits this private tell immediately, even with **Preview only** enabled.

> Hi, this is venue staff. Please leave the venue now. Thank you.

The guest decides whether to leave and can return immediately. The button leaves warnings, watchlists and property access unchanged. It shares a five-second cooldown with warning tells. **Incidents** records the request separately. Check game chat for delivery errors.

**Local mode** only needs the plugin update. If you use **live staff sync**, the server operator must also [download relay 0.3.2](./EorzeanBouncer-Relay-0.3.2.zip) and follow the upgrade instructions in `RELAY.md` inside the ZIP. Older relays reject the request before the tell is sent.

## Tablet controls

![Eorzean Bouncer tablet overview with sample venue data](./EorzeanBouncer-Tablet-Preview.png)

*Offline preview with sample data. In-game fonts and spacing may vary.*

Drag the shield or app name to move the tablet. Resize it with the lower-right grip. When the menu collapses to icons, hover over an icon to see its label. Select a counter to open the corresponding page, or use the bottom bar to return to Overview.

Your venue profiles, staff permissions and moderation settings carry over from 0.3.1.

## Before your first shift

**Before testing a bar, enable Preview only in /bouncer → Settings.** With preview off, confirming in the plugin can complete the game’s registration without a second prompt. FFXIV ejects the patron and bars every character on their account for **10 days**. Only the main rightsholder can lift the bar early.

- **Send warning tell** submits the displayed warning immediately, even in preview mode. Check game chat for delivery errors. **Copy tell instead** keeps the manual option.
- **Bar from property** and **Review & bar** require staff confirmation. The plugin checks the patron, venue, role, protection and approval state before attempting the native menu. FFXIV enforces Estate Holder Rights.
- **Manual review** lets you handle registration in the game. If an option is unavailable, a prompt differs or the game requires another acknowledgment, automation stops. Check the barred list before retrying.

This beta passed 112 automated checks. Live game behavior remains unverified. With a consenting volunteer and preview enabled, use **Preview account bar** and select **No** if the game prompt opens. Preview can still approve an existing staff request.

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

| Download | SHA-256 |
| --- | --- |
| [Plugin 0.3.2](./EorzeanBouncer-0.3.2.zip) | `e61837901bcfe66acb71f0ea28a7571a59d790d1f1728a96aaf6d22a66420c9a` |
| [Optional relay 0.3.2](./EorzeanBouncer-Relay-0.3.2.zip) | `8902a2a4f910a0090b739956b9d9825f9f6aafa87933e4e8c58db967dfbba8f3` |

[Previous 0.3.1 plugin for manual rollback](./EorzeanBouncer-0.3.1.zip)
