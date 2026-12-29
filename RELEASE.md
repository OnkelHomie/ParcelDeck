# ParcelDeck 1.2.2

## Deutsch

Der Update-Manager ist zurück. Er fehlte in 1.2.1.

- Prüfung auf neue Versionen, Download mit SHA-256-Kontrolle und Installation wie in 1.2.0.
- **Von 1.2.1:** Dieses Update einmal von Hand installieren und danach **Einstellungen und Verwaltung → GitHub-Updates** erneut aktivieren.
- **Von 1.2.0:** Das Update lässt sich über den Update-Manager installieren.

## English

The update manager is back. It was missing in 1.2.1.

- Update checks, downloads with SHA-256 verification and installation work as in 1.2.0.
- **From 1.2.1:** Install this update manually once, then enable **Settings and management → GitHub updates** again.
- **From 1.2.0:** You can install the update using the update manager.

# ParcelDeck 1.2.1

## Deutsch

- Update-Manager und GitHub-Abfrage entfernt. In 1.2.2 wieder enthalten.
- Kurzanleitung mit Link zur Erweiterung in den Tasteneinstellungen von Stream Deck.
- Warnsymbol auf der Taste, wenn der lokale Port belegt ist.
- Zugriff der Erweiterung auf den lokalen Port 39741 begrenzt.

## English

- Removed the update manager and GitHub checks. Restored in 1.2.2.
- Added quick setup steps and a link to the extension in the Stream Deck key settings.
- The key shows an alert when the local port is in use.
- Limited the extension's local access to port 39741.

# ParcelDeck 1.2.0

## Deutsch

Der Update-Manager zeigt die installierten Versionen des Stream-Deck-Plugins und der Browser-Erweiterung getrennt an. Die optionale GitHub-Prüfung läuft alle zwölf Stunden. Ein Pfeil weist auf Updates hin. Downloads und Installation startest du selbst.

**Umstieg auf 1.2.0** · Lade **ParcelDeck-1.2.0.zip** herunter und entpacke es separat. Öffne die **.streamDeckPlugin**-Datei und bestätige in Stream Deck. Sichere deinen bisherigen Erweiterungsordner und kopiere den gesamten Inhalt von **extension** dort hinein. Behalte Pfad und Browserprofil bei. Lade die Erweiterung neu und prüfe beide Versionen. Die nächsten Updates kannst du im Manager prüfen und installieren.

## English

The update manager displays separate versions for the Stream Deck plugin and browser extension. Optional GitHub checks run every 12 hours. An arrow indicates available updates. You control downloads and installation.

**Upgrading to 1.2.0** · Download **ParcelDeck-1.2.0.zip** and extract it separately. Open the **.streamDeckPlugin** file and confirm in Stream Deck. Back up your existing extension folder and copy the entire contents of **extension** into it. Keep the same path and browser profile. Reload the extension and check both versions. Use the manager to verify and install future updates.

# ParcelDeck 1.1.0

**English** · Select English or German in the browser extension. Stream Deck actions, key labels and Windows notifications follow the Stream Deck language. Existing shipment names and pairing stay in place. Tracking still focuses on Germany. Update both the plugin and the extension.

**Deutsch** · Wähle Deutsch oder Englisch in der Erweiterung. Stream-Deck-Aktionen, Tasten und Windows-Hinweise folgen der App-Sprache. Paketnamen und Kopplung bleiben erhalten. Die Sendungsverfolgung ist weiter auf Deutschland ausgerichtet. Aktualisiere Plugin und Erweiterung gemeinsam.

# ParcelDeck 1.0.2

- Optionale GitHub-Updateprüfung in der Browser-Erweiterung mit manuellem Abruf und automatischem 12-Stunden-Intervall.
- Hinweis im Popup und am Erweiterungssymbol für neuere stabile Releases. Die Installation bleibt manuell.
- Die Prüfung läuft unabhängig von der Stream-Deck-Kopplung. GitHub-Zugriff kann unter Einstellungen und Verwaltung deaktiviert werden.

# ParcelDeck 1.0.1

Das öffentliche Paket enthält das Stream-Deck-Plugin und die Browser-Erweiterung für die Sendungsverfolgung. Die Plugin-Kennung und das Datenformat bleiben gegenüber 1.0.0 unverändert.

- Plugin und Erweiterung gemeinsam aktualisieren. Die Schritte stehen in README.md.
- Beim Paketbau werden die Versionen und die Inhalte beider Komponenten geprüft.
- Hermes, DPD und UPS bleiben experimentell. Stopps und Zeitfenster hängen von den Angaben der Paketdienste ab.
