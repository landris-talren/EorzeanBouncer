# Eorzean Bouncer
**Version 0.6.0 beta · Dalamud API 15**

Use `/bouncer` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

## Hosted Shift Team

Update **Eorzean Bouncer** through `/xlplugins` using your existing feed. Update everyone to **v0.6.0** before assigning Regular Staff or using security calls. Older clients cannot ring for these calls. The plugin connects to the [hosted service](https://eorzean-bouncer-shift.kindheartedsong5.chatgpt.site) when you create, join or reconnect to a team. Local mode remains the default.

## Call security

**Venue Owners** can select **Regular Staff** when generating a join code or change an existing member’s role under **Staff → Staff role**.

**Regular Staff** can search active watches by name or home world and see strike counts. They can log their own shifts. They cannot change watches, read incident details, warn patrons, request removals or manage staff.

To get help, open **Overview**, optionally enter a landmark such as “Upstairs bar” and press **Call Security**. The request shares your name and position at that moment. If no responders are connected, contact security directly. The connection count includes recently active members and does not confirm anyone saw your call.

**Bouncers, Head Bouncers and Venue Owners** connected to the same team get a ring, a Dalamud notification and a local chat message even with the tablet closed. Open the tablet for a flashing banner with directions and relative height. Directions update as you move toward the original spot. **Dismiss on this tablet** leaves other responders’ alerts intact. To mute the sound, uncheck **Settings → Ring when staff call security**.

Allow a few seconds for delivery. Each call expires after 90 seconds. Staff can replace their request after 30 seconds. The relay receives a single position per press and removes expired calls on the next team access. Calls stay out of incident history. Local chat and notifications may remain visible.

## Create a team

1. Enter the venue’s main hall. Open `/bouncer` and choose **Staff** or **Create or join a team**.
2. Enter a venue name if the estate has no local profile. Choose **Create Venue** once. You become Venue Owner of this team. Creating a separate team at the same house grants no access to other teams, their records or FFXIV estate rights.
3. Select **Invitation role** and click **Generate Join Code**. Use **Copy Join Code** to share the 16-character code privately with one person. Each code expires in 15 minutes or after one use. Repeat for each new staff member. Cancel outstanding codes if one leaks.
4. Check each new member’s character and home world before relying on the membership. Anyone with an unused invite and the correct estate information could claim it. Character identity and estate location are client-reported. Consider inviting as Regular Staff first and assigning higher roles after checking.

## Join or return

Enter the same hall, open **Staff**, paste the code and choose **Join with Code**. You can join without saving a local venue first. If the initial reply was interrupted, use **Check last connection** before requesting a replacement invite.

The plugin saves the membership using Windows account protection when available. If this fails it keeps access for the current session and displays a warning. Save your **private recovery key** in a password manager before changing computers or switching teams. Clear clipboard history after copying it. This key grants access as you. Only share the short join code. **Advanced options → Restore with copied recovery key** works for that same character and estate. There is no automatic owner recovery. Owners can revoke a lost staff membership and invite the character again.

## Start and end a shift

Entering the hall leaves you disconnected from the hosted team. If you’re visiting as a guest, you can leave the tablet closed.

1. **Connect when you’re ready.** Open `/bouncer` and select **Staff → Reconnect**. Joining for the first time also connects you. Your teammates can now see you as on duty.
2. **Start your log.** Select **Overview → Start shift log** to record your start time. The **On duty** badge alone doesn’t mean a shift log has started. Look for **Shift started at** to confirm.
3. **Finish before leaving.** Select **Overview → Go off duty** and wait for the tablet to show **Off duty**. This records an end time if you started a log and disconnects you from the team. Your presence can take about 18 seconds to clear on other tablets.

Closing the tablet keeps the live session running. Leaving the hall ends the connection and can leave a shift log without an end time.

## Hosting and privacy

Hosted mode uses the Eorzean Bouncer service on ChatGPT Sites. Joining or creating shares character names, world IDs, the current estate, membership, presence, live rules, watchlist and live incident records with the service. Service operators can access stored information. Inform your team, avoid sensitive notes, and protect invites and backups. The client checks for changes about every four seconds. Recent activity indicates presence for about 18 seconds. Membership credentials are stored as digests by the service. New hosted teams default to 30-day incident retention, applied on access. Open reviews and active watches can remain longer. The owner can adjust retention.

Local history and existing self-hosted teams remain separate. Connecting creates no automatic migration or replay. Existing private servers are supported under **Advanced options**. The [optional self-hosted relay](./EorzeanBouncer-Relay-0.6.0.zip) includes its own setup guide.

## Choose the right screen

| Role | Main tasks |
| --- | --- |
| Regular Staff | View active watches and strike counts, call security and log your shift. |
| Bouncer | Work from Patrons and Watchlist. Warn guests, check strikes, ask a guest to leave or submit a removal request. |
| Head Bouncer | All bouncer tools plus team incident history, strike totals and an on-duty counter. |
| Upper Management | All floor tools plus the Requests queue, approval, rejection, bar review and incident reports. |
| Venue Owner | All management tools plus live role assignments, staff access, protected guests, templates and retention. |

The owner assigns live roles in **Staff → Staff role**. Existing Head Security staff become Head Bouncers. Grant Upper Management explicitly to anyone who needs removal review. For offline use, select **Venue → Local workflow**. Offline role choices change the interface on that computer. The relay enforces live access.

## Warning strikes

A reminder or final warning submitted to FFXIV adds one strike. For copied tells, send the message yourself and click **Record warning sent** once. A draft, a request to leave and a removal request add zero. FFXIV can reject chat after submission. Check game chat for errors.

Each warning puts the guest on watch. Their count appears in **Patrons** and **Watchlist**. Open **Warning history** to see the message, staff member and time. Clearing a watch keeps the count. Select **Include patrons with strikes whose watch was cleared** to find them later. The next warning starts a new watch. Strikes never trigger a removal or a ban.

The plugin counts retained warning records per venue, character name and home world, including older warnings. A later manual clear takes precedence. Expired warnings drop out of the count under the venue’s retention policy, except for a warning needed to preserve an active watch. Hosted venues start with 30 days of retention. Local profiles default to unlimited retention.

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

Two test teams in the same hall had separate records and security calls. The hosted service blocked watchlist edits by Regular Staff. The in-game ring still needs verification. The hosted service rejected expired or reused codes in automated tests and denied access after revocation. Live FFXIV behavior and Windows sign-in storage remain unverified. With a consenting volunteer and preview enabled, use **Preview account bar** and select **No** if the game prompt opens. Preview can still approve an existing staff request.

## Install in Dalamud

1. If you previously installed a development DLL, back up your configuration, disable that copy and remove its development path first.
2. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
3. Paste the URL below, click **+**, enable the entry and save.

```text
https://raw.githubusercontent.com/landris-talren/EorzeanBouncer/main/repo.json
```

4. Open `/xlplugins`, search for **Eorzean Bouncer** and select **Install**.
5. Enter the main hall and run `/bouncer`. Choose **Staff** for a hosted team or **Venue** for a local profile.

Keep the repository enabled for updates. A custom repository distributes executable code. Only install feeds you trust.

Third-party tools carry account risk. This project is unaffiliated with Square Enix.

## Package verification

| Download | SHA-256 |
| --- | --- |
| [Plugin 0.6.0](./EorzeanBouncer-0.6.0.zip) | `d115a4ecaf8fc6f8f086ec34fc68139a7b9dc0c739133e52e830159cefcbcf07` |
| [Optional self-hosted relay 0.6.0](./EorzeanBouncer-Relay-0.6.0.zip) | `8321f71da6e8a7d3fe4b69b227e75fa904aa5ce86b7771fcb830b1f87916ddcf` |

[Previous 0.5.0 plugin](./EorzeanBouncer-0.5.0.zip) lacks Regular Staff and security calls. Back up your configuration and recovery key before rolling back.
