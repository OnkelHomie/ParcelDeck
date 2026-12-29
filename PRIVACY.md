# ParcelDeck privacy policy

[Deutsch](#datenschutz)

Last updated: 29 December 2026

ParcelDeck consists of a Stream Deck plugin for Windows and a browser extension. The developer runs no server for it and receives none of your data. There are no analytics, ads or crash reports.

## What is stored on your computer

- Tracking numbers, carrier, status, delivery window, remaining stops and a history of up to 150 changes per shipment
- Shipment names and recipient postcodes, if you enter them
- Amazon.de tracking links, if you use Amazon tracking
- The key that connects the extension with the plugin, and your settings
- A separate Edge or Chrome profile with your Amazon.de session, only if you sign in for plugin mode

The plugin keeps this data in `%LOCALAPPDATA%\ParcelDeck`. The extension uses the browser's local extension storage. The files are not encrypted, so anyone with access to your Windows account can read them.

## What is sent, and to whom

- **Carriers:** To check a shipment, ParcelDeck opens the tracking page of DHL, GLS, Hermes, DPD or UPS. The carrier receives the tracking number, the postcode if needed, and your IP address as with any visit to its website.
- **Amazon.de:** With your permission, the extension or plugin opens your tracking pages using your own session. If you enable automatic discovery, the extension also reads the first page of your orders about every 30 minutes and Amazon tracking pages you open, to find shipments.
- **GitHub (Windows package only, optional):** If you enable update checks, the extension asks `api.github.com` for the latest version every 12 hours. The plugin downloads an update from GitHub only when you start it. GitHub receives your IP address and the repository name, but no shipment data. Store versions do not contain this function.
- **Between extension and plugin:** Data is exchanged only on your computer through `127.0.0.1:39741`.

The websites of these companies are subject to their own privacy policies.

## Browser permissions

| Permission | Purpose |
| --- | --- |
| Active tab, scripting | Read the delivery status from the tracking page you import |
| Storage, alarms | Remember shipments and refresh them |
| `127.0.0.1:39741` | Talk to the Stream Deck plugin on your computer |
| `www.amazon.de` (optional) | Refresh Amazon shipments. You are asked first |
| `api.github.com` (optional, Windows package only) | Check for updates. You are asked first |
| Background (optional) | Keep the browser running for tracking. You are asked first |

## Delete your data

Use **Settings and management → Remove all shipments including archive** in the extension. For a complete reset, uninstall the plugin and the extension, then delete `%LOCALAPPDATA%\ParcelDeck`. The developer holds no copy, so there is nothing further to request.

## Contact

Benedict Schlegel · [Open an issue on GitHub](https://github.com/OnkelHomie/ParcelDeck/issues). Issues are public. Do not include tracking numbers, links or PINs.

---

# Datenschutz

Stand: 29. Dezember 2026

ParcelDeck besteht aus einem Stream-Deck-Plugin für Windows und einer Browser-Erweiterung. Der Entwickler betreibt dafür keinen Server und erhält keine deiner Daten. Es gibt keine Analyse, keine Werbung und keine Absturzberichte.

## Auf deinem Computer gespeichert

- Sendungsnummern, Paketdienst, Status, Zeitfenster, verbleibende Stopps und ein Verlauf mit bis zu 150 Änderungen pro Sendung
- Paketnamen und Empfänger-Postleitzahlen, sofern du sie eingibst
- Trackinglinks von Amazon.de, sofern du Amazon-Sendungen verfolgst
- Der Schlüssel zwischen Erweiterung und Plugin sowie deine Einstellungen
- Ein separates Edge- oder Chrome-Profil mit deiner Amazon.de-Sitzung, nur bei Anmeldung für den Plugin-Modus

Das Plugin speichert unter `%LOCALAPPDATA%\ParcelDeck`, die Erweiterung im lokalen Speicher des Browsers. Die Dateien sind nicht verschlüsselt. Wer Zugriff auf dein Windows-Konto hat, kann sie lesen.

## Übertragene Daten

- **Paketdienste:** Zum Abruf öffnet ParcelDeck die Trackingseite von DHL, GLS, Hermes, DPD oder UPS. Der Dienst erhält die Sendungsnummer, bei Bedarf die Postleitzahl und wie bei jedem Besuch deine IP-Adresse.
- **Amazon.de:** Mit deiner Freigabe öffnen Erweiterung oder Plugin deine Trackingseiten in deiner eigenen Sitzung. Bei aktivierter automatischer Erkennung liest die Erweiterung zusätzlich etwa alle 30 Minuten die erste Seite deiner Bestellungen sowie Amazon-Trackingseiten, die du öffnest.
- **GitHub (nur Windows-Paket, optional):** Bei aktivierter Update-Prüfung fragt die Erweiterung alle 12 Stunden bei `api.github.com` nach der neuesten Version. Das Plugin lädt ein Update nur herunter, wenn du es startest. GitHub erhält deine IP-Adresse und den Projektnamen, aber keine Sendungsdaten. Store-Versionen enthalten diese Funktion nicht.
- **Zwischen Erweiterung und Plugin:** Der Austausch läuft nur auf deinem Computer über `127.0.0.1:39741`.

Für die Websites dieser Unternehmen gelten deren Datenschutzerklärungen.

## Daten löschen

In der Erweiterung **Einstellungen und Verwaltung → Alle Sendungen inklusive Archiv entfernen** wählen. Für ein vollständiges Zurücksetzen Plugin und Erweiterung deinstallieren und danach `%LOCALAPPDATA%\ParcelDeck` löschen. Der Entwickler besitzt keine Kopie.

## Kontakt

Benedict Schlegel · [Issue auf GitHub öffnen](https://github.com/OnkelHomie/ParcelDeck/issues). Issues sind öffentlich. Bitte keine Sendungsnummern, Links oder PINs angeben.
