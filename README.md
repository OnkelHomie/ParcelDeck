# ParcelDeck

[Deutsch](README.de.md) · [Download for Windows](https://github.com/OnkelHomie/ParcelDeck/releases/latest) · [Release history](https://github.com/OnkelHomie/ParcelDeck/releases) · [Privacy](PRIVACY.md)

Track your deliveries on an Elgato Stream Deck. ParcelDeck shows the latest status, delivery window and remaining stops when the carrier provides them. It runs locally on Windows without Home Assistant or a ParcelDeck account.

![Delivery stages on Stream Deck](preview.en.png)

Choose **EN** or **DE** in the extension header. Stream Deck keys and Windows notifications follow the Stream Deck app language.

For installation, use **ParcelDeck-1.2.1.zip** under [Release assets](https://github.com/OnkelHomie/ParcelDeck/releases/latest). GitHub’s automatic source archives do not include the installer.

## Supported services

| Service | How to add a shipment | Notes |
| --- | --- | --- |
| Amazon.de | Import a tracking tab or enable automatic discovery | Requires an Amazon.de session |
| DHL | Import a tracking tab or enter the tracking number | Recipient postcode may be required |
| GLS | Import a tracking tab or enter the tracking ID | Recipient postcode may be required |
| Hermes, DPD and UPS | Import a supported tracking tab or enter the tracking number | Experimental |

ParcelDeck reads carrier tracking pages. The current integrations focus on Germany. Availability depends on the page layout, region, account and verification requirements. There is no driver map.

## Install on Windows

You need Windows 10 or 11, Stream Deck software 7.1 or later and a Chromium browser version 120 or later. Plugin-based background tracking also needs Edge or Chrome.

1. Download the Windows ZIP from [Releases](https://github.com/OnkelHomie/ParcelDeck/releases/latest) and extract it to a permanent folder. Open the **.streamDeckPlugin** file and confirm installation.
2. In Stream Deck, add the all-shipments action or one key per carrier.
3. In Opera GX, Chrome, Edge or Brave, open the extensions manager. Turn on browser developer mode, select **Load unpacked** and choose the **extension** folder.
4. Hold a ParcelDeck key for 1.5 seconds and release it. Enter the six-digit PIN in the extension within two minutes. Skip this step if the extension is already connected.
5. Enable Stream Deck under **Settings → Apps → Startup** in Windows to resume tracking after sign-in.

## Update

Install the new **.streamDeckPlugin** file and confirm in Stream Deck. For an unpacked extension, replace the contents of the existing **extension** folder, keep the same path and click **Reload** in the extensions manager. Your pairing and shipments stay in place. Uninstalling the extension can remove local settings.

Copies from an extension store or Elgato Marketplace are updated there. After switching from the unpacked extension to a store copy, pair once with a new PIN and import Amazon shipments tracked in browser mode again.

The update manager from 1.2.0 was removed in 1.2.1. ParcelDeck no longer contacts GitHub.

## Track a delivery

Open the individual tracking page and import it from the extension. You can close the tab afterwards. For a manual entry, select the carrier and enter a tracking number and optional five-digit recipient postcode. A DHL customer number cannot identify a shipment. GLS receives the postcode in the request URL. DHL receives it through the postcode field when detected.

Give a shipment a name of up to 40 characters. Open its history to rename it, or save an empty name to remove the label. Reimporting the same tracking number updates that shipment. The × button removes only the selected entry.

Tap a key to cycle through shipments or toggle details when there is just one. Keys rotate every ten seconds by default. A moving truck marks one or two stops remaining. Green pulses mean you are next. A check mark confirms delivery. Automatic rotation and Windows notifications can be disabled in settings. Notifications can show your shipment names.

## Amazon.de

**Browser mode** uses your signed-in browser profile. Grant access to Amazon.de and import a single tracking page. Tracking pauses when the browser fully exits.

**Automatic discovery** is optional. When enabled, the extension checks the first order-history page about every 30 minutes and when requested. It inspects up to eight unknown tracking links per pass. It imports active shipments with a clear status and tracking number. Removed shipments stay hidden from discovery until manually added again.

**Plugin mode** uses a separate Edge or Chrome profile. Open the Amazon profile from the extension, sign in and close its windows. Edit the shipment and switch to plugin mode. This requires a visible tracking number. If asked to sign in again, use the button on the shipment card and close the login window afterwards. Tracking resumes automatically. If that profile cannot access the shipment, import the tracking tab again in browser mode.

## Local data and troubleshooting

Tracking usually refreshes every 1–15 minutes, with longer delays after errors. Keep Stream Deck running. If disconnected, start Stream Deck before pairing again. A new PIN is needed only when pairing is missing or invalid.

The plugin keeps up to 150 changes per shipment. It stops polling on delivery and archives the shipment 24 hours after delivery was first detected. History remains available until deleted.

The extension communicates with the plugin at `127.0.0.1:39741`. Pairing data and tracking records are stored in plaintext under `%LOCALAPPDATA%\ParcelDeck`. Depending on the mode, records can include tracking numbers, names, postcodes and Amazon links. Browser mode also stores Amazon links locally in the extension. The separate browser profile contains an authenticated session. Keep these files, links, screenshots and PINs out of public issues.

Removing all shipments also clears the archive and discovery exclusions. It turns discovery off and preserves pairing and browser profiles. To reset completely, sign out of the separate profile, close it, remove the extension, quit Stream Deck and remove the local ParcelDeck data folder.

ParcelDeck is independent of the listed carriers and Elgato. The Windows ZIP includes third-party notices.
