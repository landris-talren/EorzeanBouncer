<img src="./images/icon.png" width="92" height="92" align="right" alt="Nightwatch crescent shield">

# Nightwatch
**Plugin 0.18.0 beta · Relay 0.15.0 · Dalamud API 15**

Use `/nightwatch` or `/nw` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

**Already using Eorzean Bouncer?** Update it in `/xlplugins` using the same feed. Nightwatch keeps your venue profiles and settings. The original `/bouncer` command still works for macros. All three commands toggle the tablet or restore it when minimized. If another plugin already owns a command, Nightwatch skips that command.

## Payroll

Connect to Shift Team and open **Payroll** on the tablet. The Venue Owner can select **Job rates**, pick a job or type a custom duty, enter **Gil per hour** and click **Save rate**. Use the same duty name on the Venue Calendar.

Owners and Upper Management can view each employee’s job, hourly rate, hours worked and daily total. Only the owner can change rates. Other staff see their own earnings on Overview.

**Clock in** uses the current scheduled job, or the next job starting within 15 minutes if there is no active shift. One rate applies for the whole shift. At 100,000 gil per hour, two hours earn 200,000 gil. **Clock out** calculates the amount from actual time worked, rounded to whole gil. Each shift counts on the local date it ends.

Check missing rates and unscheduled shifts manually. Closing the tablet does not clock you out. Pay records follow attendance retention. Nightwatch calculates the amount owed. Staff payments still happen manually in game.

### Mark an employee paid

After transferring gil in game, open **Payroll**, choose the date and find the employee by name and home world. Venue Owners and Upper Management can click **Mark paid** after clock-out. Review unrated shifts manually first. This records the payment in the log without transferring gil.

Management can see who marked the day paid and when. If the employee works again that day, **Still due** shows the extra work after clock-out. The previous shifts stay paid. Payment status follows the same retention rules as time records.

## Remove a strike

In **Patrons**, select the guest by name and home world, enter an optional note and click **Remove strike**. Each click immediately removes the most recent active strike for that guest at this venue. The button is disabled at zero. Security, Head of Security, Upper Management and Venue Owners can remove strikes from other people. Regular Staff can view the updated totals.

The original warning and watch status stay intact. No tell is sent. **Warning history** shows who removed the strike, when and any note. Update all staff tablets to 0.18.0 so everyone sees the corrected totals.

## Venue Calendar

Join each hosted team once in its main hall. After that, open **Venue Calendar** from anywhere on the same character. **All venues** combines your saved memberships on your tablet. Choose one venue to narrow the view. **My upcoming shifts** shows your next assignments with the venue name, job and local times. Viewing the calendar does not change your duty status. Self-hosted teams require a sign-in during the current game session.

Each venue sees only its own schedule. Everyone on the team can see the schedule in their local time. Select a date to see its shifts and events. Pink dots mark shifts and gold dates mark events. **My shifts** keeps your assignments and venue events visible.

Venue Owners and Upper Management can select **Add shift**, choose an employee and set start and end times in 24-hour format. Under **Shift duty**, pick a role or select **Custom** to type a job title of up to 40 characters. Duties apply to the schedule only and leave staff permissions unchanged. An earlier end time means the shift continues into the next day. The calendar prevents overlapping shifts for the same employee.

For a big event, choose **Add event** and enter its name, hours and optional staff notes. Everyone on the team can read those notes. **Add staff shift** copies the event hours into a new assignment. If the event moves or gets cancelled, update the staff shifts separately.

Shifts and events can be one-time or repeat weekly for 2 to 52 dates. Edit or cancel one occurrence or include later dates in the same series. Weekly times follow the scheduling manager’s local clock across daylight saving changes. The calendar holds up to 1,500 entries per venue and retains ended entries for 31 days.

## Private attendance

Only Venue Owners and Upper Management can open **Shift Chat → Attendance**. Search by employee name, view the last 24 hours or select **Show all retained dates**. The log follows the venue’s retention setting. Clock entries stay out of Recent Incidents, incident reports and team chat. Local profiles show only local entries.

## Tablet startup

Opening a closed tablet shows the Nightwatch shield for 1.35 seconds. Click the screen to skip straight to the dashboard. An active security call skips or interrupts startup. Restoring the mini tablet takes you directly to your previous page.

The shield also appears in the tablet header and on the idle mini tablet. The artwork is bundled for offline use.

[Watch the startup preview (MP4)](./Nightwatch-0.13.1-Startup.mp4)

## Hosted Shift Team

The hosted service is ready. Self-hosted teams should upgrade to [relay v0.15.0](./Nightwatch-Relay-0.15.0.zip) for daily payment tracking. The plugin connects to the Nightwatch relay when you create, join or reconnect to a team. Local mode remains the default.

## Shift Chat

Open **Shift Chat** on the tablet after connecting to Shift Team. All five roles, including Regular Staff and Venue Owners, can read and send messages in the same team. Type a message and select **Send** or press Enter. A red dot marks unread chat. Messages appear newest first, with the sender’s character, role and local time.

Everyone on the team, including newly joined members, can read the latest 50 messages from the past six hours. Keep confidential reviews and recovery keys out of chat. Messages are limited to 280 characters, with two seconds between posts. The relay prunes expired messages the next time the team is accessed. Messages stay separate from incident records and in-game chat.

## Respond to a security call

Security, Head of Security and Venue Owners can select **On my way** on an active call. Everyone on the team sees a Shift Chat message naming the responder and the caller.

> Door Guard is on the way to help Floor Staff.

Each responder gets one message per call, even if they click twice. The message omits coordinates, location labels and incident notes. The caller also gets a local notification with the tablet closed. The response list disappears when the call closes or expires. The message follows the usual Shift Chat retention period.

## Resolve a security call

After selecting **On my way**, choose **Resolved** on the call banner once you’ve handled the situation. If you dismissed the banner, open **Shift Chat** and find the original request. The button is available there while the call is active.

Only responders who joined that call can close it. The first person to select **Resolved** closes it for the whole team and posts one green **RESOLVED** notice in Shift Chat.

> Door Guard handled the situation for Floor Staff. The call is resolved.

The notice omits the location and incident notes. Calls expire 90 seconds after the original request. Expired or replaced calls close without a resolution notice.

## Delete an old venue profile

Open **Venue → Saved venue profiles** from anywhere. Find the estate by name and address. Choose **Delete venue profile** and confirm with **Delete permanently**. For a connected venue, go off duty or disconnect first.

This removes the offline records and saved sign-ins for all characters at that estate on this device. Back up any recovery keys you want to keep. The shared team, its records and team memberships stay intact. To end someone’s team access, the Venue Owner can use **Staff → Revoke**.

## Call security

**Venue Owners** can select **Regular Staff** when generating a join code or change an existing member’s role under **Staff → Staff role**.

**Regular Staff** can search active watches by name or home world and see strike counts. They can log their own shifts. They cannot change watches, read incident details, warn patrons, request removals or manage staff.

All five roles can press **Call Security** on Overview while on duty. The call pages connected responders and posts the caller’s name and current X, Y and Z coordinates in **Shift Chat**. You can add a landmark such as “Upstairs bar”. Everyone on the team can read this location in the latest 50 messages for up to six hours, even after resolution. Older clients keep their original location privacy when calling.

**Log as incident** starts unchecked. Security, Head of Security, Upper Management and Venue Owners can check it and enter an optional note. One click then creates an assistance record as well as sending the page. The note stays in incident history and never appears in Shift Chat. Offline entries stay local.

The request shares your current position with security once. If no responders are connected, contact security directly. The connection count includes recently active members and does not confirm anyone saw your call.

**Security, Head of Security and Venue Owners** connected to the same team get a ring, a Dalamud notification and a local chat message even with the tablet closed. The full tablet’s shield shakes briefly when a page arrives. The minimized tablet pulses red and shakes in short bursts while a call needs a response. Open the tablet for a flashing banner with directions and relative height. Directions update as you move toward the original spot. **Dismiss on this tablet** leaves other responders’ alerts intact. To mute the sound, uncheck **Settings → Ring when staff call security**.

Allow a few seconds for delivery. Each call expires after 90 seconds. Staff can replace their request after 30 seconds. The relay receives a single position per press and removes expired calls on the next team access. Position snapshots stay out of incident history. Local chat and notifications may remain visible.

## Create a team

1. Enter the venue’s main hall. Open `/nightwatch` and choose **Staff** or **Create or join a team**.
2. Enter a venue name if the estate has no local profile. Choose **Create Venue** once. You become Venue Owner of this team. Creating a separate team at the same house grants no access to other teams, their records or FFXIV estate rights.
3. Select **Invitation role** and click **Generate Join Code**. Use **Copy Join Code** to share the 16-character code privately with one person. Each code expires in 15 minutes or after one use. Repeat for each new staff member. Cancel outstanding codes if one leaks.
4. Check each new member’s character and home world before relying on the membership. Anyone with an unused invite and the correct estate information could claim it. Character identity and estate location are client-reported. Consider inviting as Regular Staff first and assigning higher roles after checking.

## Join or return

Enter the same hall, open **Staff**, paste the code and choose **Join with Code**. You can join without saving a local venue first. If the initial reply was interrupted, use **Check last connection** before requesting a replacement invite.

The plugin saves the membership using Windows account protection when available. If this fails it keeps access for the current session and displays a warning. Save your **private recovery key** in a password manager before changing computers or switching teams. Clear clipboard history after copying it. This key grants access as you. Only share the short join code. **Advanced options → Restore with copied recovery key** works for that same character and estate. There is no automatic owner recovery. Owners can revoke a lost staff membership and invite the character again.

## Start and end a shift

Entering the hall leaves you disconnected from the hosted team. If you’re visiting as a guest, you can leave the tablet closed.

1. **Connect when you’re ready.** Open `/nightwatch` and select **Staff → Reconnect**. Joining for the first time also connects you. Your teammates can now see you as on duty.
2. **Clock in.** Select **Overview → Clock in** and look for **Clocked in at**. Connecting to the team or having a scheduled shift does not clock you in.
3. **Clock out before leaving.** Select **Overview → Clock out** and wait for **Off duty**. This records the end time and disconnects you from the team. If you haven’t clocked in, **Go off duty** disconnects you. Presence may take about 18 seconds to clear.

Closing the tablet keeps the live session running. Leaving the hall ends the connection and can leave a shift log without an end time.

## Hosting and privacy

Creating or joining a hosted team shares character names, world IDs, the current estate, membership, presence, live rules, watchlist, schedules, event notes, attendance, job rates, pay records, payment status and live incident records with the Nightwatch relay. Service operators can access stored information. Inform your team, avoid sensitive notes, and protect invites and backups. The client checks for changes about every four seconds. Recent activity indicates presence for about 18 seconds. Membership credentials are stored as digests by the service. New hosted teams default to 30-day incident retention, applied on access. Open reviews and active watches can remain longer. The owner can adjust retention.

Local history and existing self-hosted teams remain separate. Connecting creates no automatic migration or replay. Existing private servers are supported under **Advanced options**. The [optional self-hosted relay](./Nightwatch-Relay-0.15.0.zip) includes its own setup guide.

## Choose the right screen

| Role | Main tasks |
| --- | --- |
| Regular Staff | View active watches and strike counts, call security and log your shift. |
| Security | Work from Patrons and Watchlist. Warn guests, check and remove strikes, ask a guest to leave or submit a removal request. |
| Head of Security | All Security tools plus team incident history, strike totals and an on-duty counter. |
| Upper Management | Manage shifts and events, view attendance, mark payroll paid and use all floor tools plus the Requests queue, approval, rejection, bar review and incident reports. |
| Venue Owner | All staff and management tools, including hourly rate settings, Call Security, strike totals, duty counts, role assignments, protected guests, templates and retention. |

The owner assigns live roles in **Staff → Staff role**. Existing assignments and invitations keep their permissions. Grant Upper Management explicitly to anyone who needs removal review. For offline use, select **Venue → Local workflow**. Offline role choices change the interface on that computer. The relay enforces live access.

## Warning strikes

A reminder or final warning submitted to FFXIV adds one strike. For copied tells, send the message yourself and click **Record warning sent** once. A draft, a request to leave and a removal request add zero. FFXIV can reject chat after submission. Check game chat for errors.

For a manual watch, select a guest in **Patrons** and click **Add to watchlist**. The reason is optional. A manual watch adds zero strikes. After a successful save, the button changes to **Clear watch**.

Each warning puts the guest on watch. Their count appears in **Patrons** and **Watchlist**. Open **Warning history** to see the message, staff member and time. Clearing a watch keeps the count. Select **Include warning history for cleared watches** to find them later. The next warning starts a new watch. Strikes never trigger a removal or a ban.

The plugin counts retained warnings with active strikes per venue, character name and home world, including older warnings. A later manual clear takes precedence. Expired warnings drop out of the count under the venue’s retention policy, except for a warning needed to preserve an active watch. Hosted venues start with 30 days of retention. Local profiles default to unlimited retention.

## Request removal or ask a guest to leave

For staff review, select a guest in **Patrons**, enter a reason in the **Note** field and click **Request removal**. If the reason is missing, the tablet focuses the input. Check beneath the buttons for confirmation or errors. During a background refresh the tablet waits, then checks the selected character again before sending. Live staff get a receipt when the relay accepts the request. Only Upper Management and the Venue Owner see the queue, decisions and outcomes. In local mode the request stays on this computer until you share a packet from **Settings**. Send packets only to trusted staff. Management packets can contain confidential reviews.

For a private message, in **Patrons**, select the guest by name and home world, then click **Request to Leave**. The plugin submits one private tell, including when Preview only is enabled.

> Hi, this is venue staff. Please leave the venue now. Thank you.

The guest decides whether to leave and can return immediately. The button leaves warnings, watches, ejection requests and property access unchanged. It shares the five-second cooldown with warning tells. Staff can check **Incidents** for a prepared or submitted request. Check chat for delivery errors.

## Tablet controls

![Shift overview with the new header, security controls, venue counts and staff roles](./EorzeanBouncer-0.12.0-Preview.webp)

The header shows your role and duty status. Choose a counter to open its page, or use the bottom bar to return to Overview. Shift Chat marks security calls in rose, responses in blue and resolutions in green. Each state also has a text label.

Drag the shield or app name to move the tablet. Resize it with the lower-right grip. When the menu collapses to icons, hover over an icon to see its label.

### Mini tablet

![Mini tablet showing an unread chat notification and an active security request](./EorzeanBouncer-Mini-Preview.png)

Select **−** next to the close button. Drag the mini tablet to move it, then click it or type `/nightwatch` to restore your previous page, size and position. Finish or cancel any active staff action before minimizing.

The mini tablet shows local time, venue, duty status and notifications. Security calls take priority. Chat text and incident details stay hidden. Minimizing keeps your shift active and leaves unread messages unread.

When you receive a security page, the mini tablet pulses red and shakes in short bursts. The sound plays once per call. When a responder selects **On my way**, the animation stops at the next team update and **Security on the way** appears in green. If another call still needs a response, the alert continues. Each call expires after 90 seconds. **Dismiss on this tablet** silences only your own alert.

[Watch the mini tablet alert and response (7-second MP4)](./EorzeanBouncer-0.12.1-Alert.mp4)

*The previews are simulated with sample data. Available controls depend on your role.*

## Before your first shift

**Before testing a bar, enable Preview only in /nightwatch → Settings.** With preview off, confirming in the plugin can complete the game’s registration without a second prompt. FFXIV ejects the patron and bars every character on their account for **10 days**. Only the main rightsholder can lift the bar early.

- **Send warning tell** submits the displayed warning immediately, even in preview mode. Check game chat for delivery errors. **Copy tell instead** keeps the manual option.
- **Bar from property** and **Review & bar** require staff confirmation. The plugin checks the patron, venue, role, protection and approval state before attempting the native menu. Verify that your character is a main or secondary rightsholder under **Social → Housing → Estate Settings → Estate Holder Rights**. A tablet role alone grants no in-game permissions. The complete automated bar remains unverified in FFXIV.
- **Manual review** lets you handle registration in the game. If an option is unavailable, a prompt differs or the game requires another acknowledgment, automation stops. Check the barred list before retrying.

Two test teams in the same hall had separate records and security calls. The hosted service blocked watchlist edits by Regular Staff. The in-game ring still needs verification. The hosted service rejected expired or reused codes in automated tests and denied access after revocation. Live FFXIV behavior and Windows sign-in storage remain unverified. With a consenting volunteer and preview enabled, use **Preview account bar** and select **No** if the game prompt opens. Preview can still approve an existing staff request.

## Install in Dalamud

1. If you previously installed a development DLL, back up your configuration, disable that copy and remove its development path first.
2. Open `/xlsettings` → **Experimental** → **Custom Plugin Repositories**.
3. Paste the URL below, click **+**, enable the entry and save.

```text
https://raw.githubusercontent.com/landris-talren/EorzeanBouncer/main/repo.json
```

4. Open `/xlplugins`, search for **Nightwatch** and select **Install**.
5. Enter the main hall and run `/nightwatch`. Choose **Staff** for a hosted team or **Venue** for a local profile.

Keep the repository enabled for updates. A custom repository distributes executable code. Only install feeds you trust.

Third-party tools carry account risk. This project is unaffiliated with Square Enix.

## Package verification

| Download | SHA-256 |
| --- | --- |
| [Plugin 0.18.0](./Nightwatch-0.18.0.zip) | `7cb259d353f3cb2600b9465404c74b9b67ca09c625d4fca56201ec06cdb1ef29` |
| [Optional self-hosted relay 0.15.0](./Nightwatch-Relay-0.15.0.zip) | `1e09b55bf8d62c26e6459ce8d2ba64780d9966e789c0d4e78fa58cc10c9015d2` |

[Previous 0.17.0 plugin](./Nightwatch-0.17.0.zip). Back up your configuration and recovery key before rolling back.
