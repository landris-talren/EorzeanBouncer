# Eorzean Bouncer
**Version 0.4.0 beta · Dalamud API 15**

Use `/bouncer` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

## Update to 0.4.0

Open `/xlplugins` and update **Eorzean Bouncer**. The repository URL stays the same. Local users only need the plugin.

**Live venues must update the relay and all staff clients to 0.4.0.** Back up the venue store and configuration, then follow `RELAY.md` in the [relay download](./EorzeanBouncer-Relay-0.4.0.zip). Older relays still give Head Security access to removal reviews.

## Choose the right screen

| Role | Main tasks |
| --- | --- |
| Bouncer | Work from Patrons and Watchlist. Warn guests, check strikes, ask a guest to leave or submit a removal request. |
| Head Bouncer | All bouncer tools plus team incident history, strike totals and an on-duty counter. |
| Upper Management | All floor tools plus the Requests queue, approval, rejection, bar review and incident reports. |
| Venue Owner | All management tools plus live role assignments, staff access, protected guests, templates and retention. |

The owner assigns live roles in **Staff → Staff role**. Existing Head Security staff become Head Bouncers. Grant Upper Management explicitly to anyone who needs removal review. For offline use, select **Venue → Local workflow**. Offline role choices change the interface on that computer. The relay enforces live access.

## Warning strikes

A reminder or final warning submitted to FFXIV adds one strike. For copied tells, send the message yourself and click **Record warning sent** once. A draft, a request to leave and a removal request add zero. FFXIV can reject chat after submission. Check game chat for errors.

Each warning puts the guest on watch. Their count appears in **Patrons** and **Watchlist**. Open **Warning history** to see the message, staff member and time. Clearing a watch keeps the count. Select **Include patrons with strikes whose watch was cleared** to find them later. The next warning starts a new watch. Strikes never trigger a removal or a ban.

The plugin counts retained warning records per venue, character name and home world, including older warnings. A later manual clear takes precedence. Expired warnings drop out of the count under the venue’s retention policy, except for a warning needed to preserve an active watch. Retention is unlimited by default.

## Request removal or ask a guest to leave

For staff review, select a guest in **Patrons**, enter an **Incident reason** and click **Request removal**. Live staff get a receipt when the relay accepts it. Only Upper Management and the Venue Owner see the queue, decisions and outcomes. In local mode the request stays on this computer until you share a packet from **Settings**. Send packets only to trusted staff. Management packets can contain confidential reviews.

For a private message, in **Patrons**, select the guest by name and home world, then click **Request to Leave**. The plugin submits one private tell, including when Preview only is enabled.

> Hi, this is venue staff. Please leave the venue now. Thank you.

The guest decides whether to leave and can return immediately. The button leaves warnings, watches, ejection requests and property access unchanged. It shares the five-second cooldown with warning tells. Staff can check **Incidents** for a prepared or submitted request. Check chat for delivery errors.

## Tablet controls

![Eorzean Bouncer tablet overview with sample venue data](./EorzeanBouncer-Tablet-Preview.png)

*Earlier tablet preview with sample data. The current menu and counters depend on your role.*

Drag the shield or app name to move the tablet. Resize it with the lower-right grip. When the menu collapses to icons, hover over an icon to see its label. Select a counter to open the corresponding page, or use the bottom bar to return to Overview.

## Before your first shift

**Before testing a bar, enable Preview only in /bouncer → Settings.** With preview off, confirming in the plugin can complete the game’s registration without a second prompt. FFXIV ejects the patron and bars every character on their account for **10 days**. Only the main rightsholder can lift the bar early.

- **Send warning tell** submits the displayed warning immediately, even in preview mode. Check game chat for delivery errors. **Copy tell instead** keeps the manual option.
- **Bar from property** and **Review & bar** require staff confirmation. The plugin checks the patron, venue, role, protection and approval state before attempting the native menu. FFXIV enforces Estate Holder Rights.
- **Manual review** lets you handle registration in the game. If an option is unavailable, a prompt differs or the game requires another acknowledgment, automation stops. Check the barred list before retrying.

This beta passed 145 automated checks. Live game behavior remains unverified. With a consenting volunteer and preview enabled, use **Preview account bar** and select **No** if the game prompt opens. Preview can still approve an existing staff request.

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
| [Plugin 0.4.0](./EorzeanBouncer-0.4.0.zip) | `aee8b0860756e943ebe0cb1385659eb95f216e7873f8771b5f35b827e6d64b7e` |
| [Optional relay 0.4.0](./EorzeanBouncer-Relay-0.4.0.zip) | `fbfaba547c85378969cb42d8f27af925cafb74263f767f5c67909db215269568` |

[Previous 0.3.2 plugin](./EorzeanBouncer-0.3.2.zip) · [Previous 0.3.2 relay](./EorzeanBouncer-Relay-0.3.2.zip)

If you roll back, restore the matching pre-upgrade backup. The previous version uses different role permissions.
