# Eorzean Bouncer
**Version 0.2.0 beta · Dalamud API 15**

Use `/bouncer` to manage a venue roster, warnings, watchlists, ejection requests and incident history inside an estate main hall.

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

## First use

This beta has passed offline checks. Loading, targeting and menu behavior still need verification in a live game client. Test with a consenting volunteer and cancel before registering a bar. FFXIV enforces Estate Holder Rights. **Bar from Property removes the player and bars entry for 10 days.** The plugin prepares a target for manual review. Staff record outcomes themselves.

Local mode needs no server. Optional live coordination requires a trusted, separately hosted HTTPS relay. Connecting shares character identity, presence and venue records with that server. Keep credentials private and protect any exported reports. No relay or credentials are bundled with this install.

Third-party tools carry account risk. This project is unaffiliated with Square Enix.

## Package verification

SHA-256 of `EorzeanBouncer-0.2.0.zip`

```text
53aee75c7c2ff6b3b8221b563231b9a2450f6524db4c5da32cb290af8945d592
```
