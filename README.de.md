# ParcelDeck

[English](README.md) · [Windows-Download](https://github.com/OnkelHomie/ParcelDeck/releases/latest)

Wähle oben in der Erweiterung **DE** oder **EN**. Die Tasten und Windows-Hinweise folgen der Sprache der Stream-Deck-App. Die Trackingdienste bleiben auf Deutschland ausgerichtet.

Amazon.de, DHL, GLS, Hermes, DPD und UPS direkt auf dem Elgato Stream Deck. Das Plugin zeigt Lieferstatus, Zeitfenster und verfügbare Reststopps an. Es läuft lokal auf Windows, ohne Home Assistant, Cloud-Konto bei ParcelDeck oder eigenen Server.

![Lieferstatus auf sechs Tasten](ParcelDeck-0.4.0.gif)

![Beispiel für Zustellstopps](preview.png)

## Installation · Version 1.2.0

Wähle unter [Downloads](https://github.com/OnkelHomie/ParcelDeck/releases/latest) die Datei **ParcelDeck-1.2.0.zip**. Die automatisch erzeugten GitHub-Quellarchive enthalten keinen Installer.

Windows 10 oder 11, Stream Deck ab 7.1 und ein Chromium-Browser ab 120. Für den Plugin-Modus wird Microsoft Edge oder Google Chrome benötigt.

1. Das Windows-Paket **ParcelDeck-1.2.0.zip** vollständig in einen festen Ordner entpacken. Die Datei mit der Endung **.streamDeckPlugin** doppelt anklicken und die Installation bestätigen.
2. In Stream Deck **Alle Sendungen** oder je eine Taste pro Paketdienst hinzufügen.
3. In Opera GX, Chrome, Edge oder Brave die Erweiterungsverwaltung öffnen. Den Entwicklermodus des Browsers einschalten und über **Entpackte Erweiterung laden** den Unterordner **extension** auswählen.
4. Eine ParcelDeck-Taste 1,5 Sekunden gedrückt halten, loslassen und die sechsstellige PIN in der Erweiterung eingeben. Die PIN gilt zwei Minuten. Bei **Stream Deck verbunden** entfällt dieser Schritt.
5. In Windows unter **Einstellungen → Apps → Autostart** prüfen, dass Stream Deck aktiviert ist. So kann das Plugin bei der nächsten Anmeldung seine gespeicherten Aufträge wieder aufnehmen.

## Stream-Deck-Plugin und Erweiterung aktualisieren

Für den Wechsel von einer älteren Version auf 1.2.0 installierst du beide Komponenten einmal von Hand. Lade das [Windows-Paket](https://github.com/OnkelHomie/ParcelDeck/releases/latest) herunter.

1. Sichere den bisherigen Erweiterungsordner. Entpacke die neue ZIP-Datei separat.
2. Doppelklicke auf die Datei mit der Endung **.streamDeckPlugin**. Bestätige das Update in Stream Deck und prüfe die Version unter **Einstellungen → Plugins → ParcelDeck**.
3. Ersetze den Inhalt des bisherigen Erweiterungsordners durch den Inhalt von **extension**, einschließlich **icons** und **_locales**. Behalte den Pfad und das Browserprofil bei. Entferne die Erweiterung nicht.
4. Klicke in der Erweiterungsverwaltung auf **Neu laden**. Prüfe im Popup die Version **v1.2.0**, die Meldung **Stream Deck verbunden** und deine Sendungen.

Die Kennung des Plugins und das Datenformat von 0.4.1 bleiben gleich. Eine neue PIN ist nur bei fehlender oder ungültiger Kopplung nötig. Bei einem Wechsel auf eine ältere Version können zusätzliche Pakete verloren gehen. Beim Umstieg von 0.1.0 bitte Sendungen erneut übernehmen.

## GitHub-Updates

Öffne **Einstellungen und Verwaltung → GitHub-Updates**. Prüfe die vorgeschlagene Projektadresse `OnkelHomie/ParcelDeck` und klicke auf **Aktivieren und prüfen**. Erlaube den Zugriff auf `api.github.com`. Bei einem anderen Veröffentlichungsort kannst du eine GitHub-Projektadresse oder `Besitzer/Projekt` eintragen. Verwende nur ein vertrauenswürdiges öffentliches Repository.

ParcelDeck prüft beim Aktivieren und danach alle zwölf Stunden im laufenden Browserprofil. Nach einer längeren Pause wird die Prüfung beim Start nachgeholt. **Jetzt prüfen** verwendet für 30 Sekunden das letzte Ergebnis. Ein Pfeil am Erweiterungssymbol und auf der Stream-Deck-Taste weist auf ein Update hin.

### Künftige Updates ab 1.2.0

Öffne den **Update-Manager**. Die beiden Zeilen zeigen die installierten Versionen und das jeweilige Update. Starte Stream Deck und prüfe die Kopplung, falls die Plugin-Version fehlt.

1. Wähle **Herunterladen und prüfen**. ParcelDeck vergleicht die SHA-256-Prüfsumme mit GitHub und der Prüfsummendatei und kontrolliert beide Paketversionen. Bei Abweichungen stoppt die Installation. Andere Projektadressen erlauben nur manuelle Downloads.
2. Wähle bei Bedarf **Erweiterung aktualisieren** und im Windows-Dialog die Datei **manifest.json** im bisher geladenen Erweiterungsordner. Die Sicherung liegt unter `%LOCALAPPDATA%\ParcelDeck\Updates` im Ordner **backup-…**. Öffne das Popup erneut und wähle **Erweiterung neu laden**. Alternativ nutze die Erweiterungsverwaltung.
3. Wähle **Plugin-Installation starten** und bestätige in Stream Deck. Prüfe danach beide Versionen. Bei einem Abbruch kannst du das Windows-Paket wie oben beschrieben manuell installieren.

Die Prüfung nutzt GitHubs öffentliches Release-API. GitHub erhält die Projektadresse und übliche Verbindungsdaten wie die IP-Adresse. ParcelDeck überträgt keine Sendungsdaten, PINs oder Anmeldedaten. Projektadresse, Prüfzeitpunkt und Ergebnis bleiben lokal gespeichert. **Update-Prüfung ausschalten** entfernt diese Daten, den Prüfauftrag und die optionale GitHub-Freigabe. Ein fehlendes öffentliches Release beeinträchtigt die Sendungsverfolgung nicht.

## Pakete und Namen

Vor dem Übernehmen oder der manuellen Eingabe optional einen Namen mit bis zu 40 Zeichen eintragen. Unter **Paket bearbeiten** lässt er sich nachträglich ändern oder durch Speichern eines leeren Felds entfernen. Lange Namen werden nur auf der Taste gekürzt. In der Erweiterung helfen die letzten vier Zeichen der Sendungsnummer beim Zuordnen. Das × entfernt nur die gewählte Sendung.

Die Tasten zeigen bei mehreren Paketen die Position, z. B. 1/3. Kurz drücken zum Blättern. Bei nur einer Sendung wechselt ein kurzer Druck zur Detailansicht. Die Taste **Alle Sendungen** blättert über die Dienste hinweg. Eine erneute Übernahme mit gleicher Trackingnummer aktualisiert das Paket und behält ohne neue Eingabe den bisherigen Namen.

## Amazon.de

**Automatische Erkennung** ist anfangs aus. Kopple das Stream Deck, melde dich im Browser bei Amazon.de an und aktiviere unter **Amazon · Erkennung und Login** den Schalter **Amazon-Sendungen automatisch erkennen**. Erlaube Amazon.de. Die erste Suche startet sofort. Mit laufendem Browserprofil prüft ParcelDeck ungefähr alle 30 Minuten die erste Seite der Bestellübersicht. **Jetzt suchen** startet einen zusätzlichen Durchlauf. Auch beim Öffnen einer einzelnen Trackingseite kann ParcelDeck das Paket erkennen.

Die Suche prüft pro Durchlauf bis zu acht noch unbekannte Tracking-Links im Wechsel. Sie übernimmt nur noch nicht zugestellte Sendungen mit erkennbarem Status und eindeutiger Trackingnummer. Bei dynamischen Seiten, fehlenden Links oder Anmeldeproblemen die einzelne Sendung öffnen und bei Bedarf manuell übernehmen. Automatisch erkannte Pakete starten im Browser-Modus. Abschalten beendet die Suche, vorhandene Sendungen bleiben erhalten. Einzeln entfernte Amazon-Pakete werden für die Erkennung lokal anhand ihrer Kennung ausgeblendet und lassen sich manuell erneut hinzufügen.

**Browser-Modus** – Melde dich auf Amazon.de an, öffne die einzelne Sendung und wähle **Sendung aus diesem Tab übernehmen**. Erlaube den Zugriff auf Amazon.de. Schließe danach den Tab. Die Erweiterung nutzt das angemeldete Profil und liest den HTML-Text im Hintergrund. Bei vollständig beendetem Browser pausiert dieser Modus. Die optionale Hintergrundfreigabe funktioniert je nach Browser und Einstellung. Opera GX kann als „Opera / GX“ erscheinen.

**Plugin-Modus** – Wenn auch der persönliche Browser beendet sein soll, nach der Übernahme **Amazon · Erkennung und Login** öffnen.

1. Mit **Amazon-Profil öffnen** ein separates Profil in Edge oder Chrome starten. Darin selbst bei Amazon.de anmelden. Eine dauerhafte Anmeldung nur auf dem eigenen Gerät verwenden.
2. Alle Fenster dieses separaten Profils schließen. Auf der passenden Sendungskarte **Paket bearbeiten → Zum Plugin-Modus wechseln** wählen. Das gilt für die aktuelle Sendung und benötigt eine sichtbare Trackingnummer.
3. Nach dem ersten Abruf die Anzeige prüfen. Bei **Login** direkt auf der Sendungskarte **Bei Amazon anmelden** wählen. Nach der Anmeldung das separate Fenster schließen (im Browser-Modus den neu geöffneten Tab). ParcelDeck prüft die Sendung automatisch erneut, auch wenn das Popup geschlossen ist. Eine abgebrochene Anmeldung führt wieder zu **Login**. Bei **Prüfen** die Sendung dort manuell kontrollieren. Für den Wechsel zurück die Sendung im persönlichen Browser erneut übernehmen.

Das Plugin startet für Abrufe einen Browser ohne sichtbares Fenster. Es übernimmt keine Cookies aus dem persönlichen Profil. Amazon kann eine neue Anmeldung verlangen. Manche Paketansichten sind nur im ursprünglichen Profil aufrufbar. Stimmen die Trackingnummern nicht überein, zeigt das Plugin keinen fremden Status an. Bei **Kein Status** den Browser-Modus verwenden. Sicherheitsabfragen werden nicht umgangen.

## Hermes, DPD und UPS

Für die drei neuen Dienste die Sendungsnummer in der Erweiterung eintragen oder eine unterstützte Trackingseite übernehmen. Die Erkennung wertet sichtbare Texte aus und kann je nach Region, Weiterleitung und Sicherheitsabfrage ausfallen. Für den Hintergrundabruf ist Edge oder Chrome erforderlich. Die neuen Dienste sind experimentell.

## Anzeige, Hinweise und Archiv

Bei mehreren Sendungen wechselt die Taste automatisch alle zehn Sekunden. Bei ein oder zwei erkannten Reststopps fährt ein Lieferwagen über die Taste. Beim nächsten Stopp pulsiert sie grün. Bei Zustellung erscheint ein animierter Haken. Die Vorschau zeigt Beispieldaten.

Unter **Einstellungen und Verwaltung** lassen sich der automatische Wechsel und die Windows-Hinweise abschalten. Beide sind anfangs aktiv. Der Hinweis kann den Paketnamen enthalten. Windows PowerShell, Windows Forms und die Windows-Benachrichtigungseinstellungen bestimmen, ob er angezeigt wird.

Der Verlauf enthält die letzten 150 Änderungen pro Sendung. 24 Stunden nach der ersten erkannten Zustellung verschiebt das Plugin die Sendung ins **Archiv** und entfernt ihre Abrufquelle. War Stream Deck aus, holt es dies beim Start nach. Die Erweiterung gleicht die gespeicherten Browseraufträge beim nächsten Verbinden ab. Die Historie bleibt bis zum Löschen lokal gespeichert.

## DHL und GLS

Einzelne Sendungsseite übernehmen oder Sendungsnummer bzw. Track-ID und optional die fünfstellige Empfänger-PLZ eintragen. Eine DHL-Postnummer genügt nicht. Das Plugin verwendet temporäre Edge- oder Chrome-Profile. Bei GLS ist die PLZ Teil der Anfrage-URL. Bei DHL wird sie in ein erkanntes PLZ-Feld eingetragen. Bei **PLZ fehlt** die Sendung mit PLZ erneut hinzufügen.

## Bedienung und Grenzen

- Mehrere Pakete je Dienst können gleichzeitig gespeichert sein. Langes Drücken erzeugt eine Kopplungs-PIN. Erst eine erfolgreiche neue Kopplung ersetzt die alte.
- Abfragen erfolgen je nach Status im Abstand von 1 bis 15 Minuten, bei Fehlern mit längeren Pausen. Nach der Zustellung stoppen sie. Bei ausgeschaltetem PC oder beendetem Stream Deck aktualisiert das Plugin keine Aufträge.
- Stopps und Zeitfenster sind nur verfügbar, wenn die jeweilige Seite sie erkennbar ausgibt. Es gibt keine Fahrerkarte. Änderungen an den Seiten, Anmeldungen oder Prüfungen können den Abruf unterbrechen.
- Bei **Nicht verbunden** zuerst Stream Deck starten. Eine bestehende Kopplung wird wiederverwendet. Eine neue PIN ist nur bei fehlender oder ungültiger Kopplung erforderlich.

## Lokale Daten

Die Erweiterung verwendet den aktiven Tab bei Übernahme, lokale Speicherung, Alarme und den lokalen Plugin-Dienst auf 127.0.0.1:39741. Amazon.de und die Browser-Hintergrundfreigabe sind optional. Die Anfragen gehen an die beteiligten Paketdienste. ParcelDeck betreibt keinen zentralen Trackingdienst.

Unter %LOCALAPPDATA%\\ParcelDeck liegen Kopplungsschlüssel (pairing) und Aufträge (tracking-v2.json) einschließlich Paketnamen, Kennungen, Status, Zeitpunkten und je nach Modus Sendungsnummer, PLZ oder Amazon-Link im Klartext. Im Browser-Modus liegen Amazon-Link und ggf. Trackingnummer im Erweiterungsspeicher. Im Plugin-Modus liegt im Ordner Amazon-Edge oder Amazon-Chrome zusätzlich ein vollständiges Browserprofil mit Anmeldesitzung. Dieses Profil ausschließlich für Amazon nutzen. Weder Profil noch lokale Daten, Links, PIN oder private Screenshots in Issues hochladen.

**Alle Sendungen inklusive Archiv entfernen** löscht die Aufträge und ausgeblendeten Kennungen, deaktiviert die automatische Suche und behält aber Kopplung und Browserprofile. Für einen vollständigen Reset zuerst die Sendungen entfernen, im separaten Profil abmelden, dessen Fenster schließen, Erweiterung entfernen, Stream Deck beenden und den lokalen ParcelDeck-Datenordner entfernen.

Unabhängiges Projekt ohne Verbindung zu den genannten Anbietern. Hinweise zu mitgelieferten Komponenten stehen im Installationspaket.
