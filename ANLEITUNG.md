# Spedition 2040 – Anleitung für den Mac

Das Planspiel läuft als kleine Webseite auf deinem MacBook. Alle anderen spielen im Browser mit (Laptop, iPad, Handy), ohne etwas zu installieren. Der Beamer zeigt das Dashboard mit Live-Karte.

## 1. Einmalig: Node.js installieren

1. Auf https://nodejs.org die **LTS-Version** für macOS herunterladen und installieren.
2. Test im Terminal (Programme → Dienstprogramme → Terminal): `node -v` muss eine Versionsnummer zeigen (ab v18).

## 2. Spiel starten

1. Ordner `spedition2040` entpacken, z. B. in „Downloads“.
2. Terminal öffnen und eingeben:
   ```
   cd ~/Downloads/spedition2040
   node server.js
   ```
   Alternativ: Rechtsklick auf `start.command` → „Öffnen“ (beim ersten Mal die Sicherheitsabfrage bestätigen).
3. Fragt macOS, ob „node“ eingehende Verbindungen annehmen darf: **Erlauben** klicken.
4. Im Terminal stehen jetzt zwei Adressen:
   - **Beamer / Spielleitung:** `http://localhost:3000/host?key=…` → im Browser auf dem Beamer öffnen. Den Schlüssel nicht herumzeigen, damit nur ihr die Runden steuert.
   - **Mitspieler:** `http://192.168.x.x:3000` → wird auf dem Beamer groß mit QR-Code angezeigt.

Das Terminal-Fenster während des Spiels offen lassen. Beenden mit `Ctrl + C`.

## 3. Ablauf in der Vorlesung

Online läuft das Spiel unter https://spedition2040.onrender.com (Beamer: `/host?key=<HOST_KEY>`). Die Anleitung unten gilt für den lokalen Start als Notfall-Plan.

| Schritt | Beamer-Button | Was passiert |
| --- | --- | --- |
| Beitreten | Warteraum | Alle scannen den QR-Code, geben ihren Namen ein und wählen ihre Spedition (Nord, Ost, West, Süd) |
| Runde 1 | ▶ Runde 1 (8 Min.) | Jedes Team verteilt nur seine 5 Aufträge auf eigene Lkw |
| Runde 2 | ▶ Runde 2 (13 Min.) | Offene Frachtbörse: alle 20 Aufträge sichtbar, jeder Lkw darf jede Palette laden. Grün markierte Aufträge passen auf einen Rückweg, auf dem der eigene Lkw sonst leer fährt |
| Runde 3 | ▶ Runde 3 · Verhandlung (7 Min.) | Die Teams verteilen die Ersparnis aus Runde 1 → 2 in der App: Vorschlag machen (Summe muss stimmen), anderen Vorschlägen zustimmen. Einigung, sobald alle vier demselben Vorschlag zustimmen. Der Beamer zeigt alle Vorschläge live, „Shapley-Vergleich zeigen“ blendet die faire Verteilung ein |
| Auswertung | 🏁 Auswertung | Runde 1 vs. 2 gesamt und je Spedition, Karten, Ergebnis der Verhandlung vs. Shapley-Wert; „Musterlösung zeigen“ blendet die Referenzwerte ein |

**Ereignisse in Runde 2 (optional, Buttons unter der Steuerleiste):**
- 🚧 **Vollsperrung A7:** Hamburg ↔ Frankfurt/Stuttgart/München je +150 km. Touren werden neu berechnet, manche sind dann zu lang.
- ⚡ **Eilaufträge:** zwei zusätzliche Aufträge (E1 Frankfurt → Berlin, E2 Stuttgart → Hamburg) erscheinen in der Börse.
- 🔧 **Lkw-Panne:** ein zufälliger Lkw im Einsatz fällt aus, seine Aufträge sind wieder frei.
- **Alle aufheben** nimmt die Ereignisse zurück. Tipp: ein Ereignis etwa zur Hälfte von Runde 2 auslösen.

**Beamer-Show:** „Sound einschalten“ einmal anklicken (Browser verlangen einen Klick), dann gibt es Signale zum Start, Ticken in den letzten 10 Sekunden, ein großes STOPP und Konfetti bei der Auswertung. Die Lkw fahren animiert über die Karte, der Live-Ticker zeigt Deals und Ereignisse.

- **Bedienung für Mitspieler:** Auftrag antippen, dann Lkw antippen. Die App berechnet automatisch die kürzeste Route (max. 4 Paletten gleichzeitig, max. 1.600 km, Rückkehr zum Depot).
- **Mehrere Geräte pro Team** sehen und bearbeiten denselben Plan live.
- **Runde 2:** Einen Auftrag, den gerade ein anderes Team fährt, kann man nicht wegnehmen. Das andere Team muss ihn erst freigeben. Das ist Absicht: So müssen die Teams verhandeln.
- **+1 Min.** verlängert den Timer, **Aktuelle Runde leeren** setzt nur die laufende Runde zurück, **Neues Spiel** löscht alles.
- Musterlösung: Runde 1 14.335 km (4.495 leer), Runde 2 8.245 km (0 leer) = −42 %. Shapley-Werte für 6.090 km: Nord 1.603, Ost 1.220, West 1.395, Süd 1.872.

## 4. Wenn sich die anderen nicht verbinden können

Im Hochschul-WLAN (eduroam) können sich Geräte oft **nicht gegenseitig erreichen**. Testet das vorher im Hörsaal mit einem zweiten Gerät. Wenn es nicht klappt, gibt es zwei Lösungen:

**A) Öffentlicher Link per Cloudflare-Tunnel (empfohlen, kostenlos, ohne Konto)**

1. Einmalig installieren: `brew install cloudflared` (Homebrew: https://brew.sh) oder die Mac-Datei von https://github.com/cloudflare/cloudflared/releases laden.
2. Während `node server.js` läuft, ein **zweites** Terminal-Fenster öffnen:
   ```
   cloudflared tunnel --url http://localhost:3000
   ```
3. Es erscheint eine Adresse wie `https://irgendwas.trycloudflare.com`. Diese auf der Beamer-Seite im Feld „Öffentliche Adresse“ eintragen und „Übernehmen“ klicken. Der QR-Code zeigt dann diese Adresse, und alle können über WLAN oder mobile Daten mitspielen.

**B) Handy-Hotspot**

MacBook und Mitspieler verbinden sich mit dem Hotspot eines Handys. Geht nur bei kleineren Gruppen, weil Hotspots meist nur ca. 10 Geräte erlauben.

## 5. Gut zu wissen

- Lokal gestartet läuft alles auf dem Laptop, es werden keine Daten im Internet gespeichert (außer beim Tunnel, der den Verkehr nur durchleitet).
- Der Spielstand wird alle paar Sekunden zwischengespeichert. Startet der Server neu (z. B. Render nach Inaktivität), sind Pläne und Runde nach dem Neustart wieder da (bis 12 Stunden alt), und die Mitspieler melden sich automatisch wieder an.
- **Render-Gratisversion schläft nach ca. 15 Min. ohne Besucher ein.** Die Beamer-Seite hält den Server wach, solange sie offen ist. Trotzdem: den Beamer-Link ca. 5 Minuten vor dem Workshop öffnen, der erste Start dauert bis zu einer Minute.
- **Notfall-Plan, falls Render nicht erreichbar ist:** Ordner von GitHub laden (Code → Download ZIP), dann `start.command` (Mac) bzw. `start.bat` (Windows) doppelklicken und wie in Abschnitt 4 per Tunnel oder Hotspot freigeben.
- Anderer Port: `PORT=8080 node server.js`. Fester Schlüssel: `HOST_KEY=team3 node server.js`.
- Getestet in Chrome (Laptop, iPad- und Handy-Größe). Safari sollte genauso laufen; probiert es vorher einmal auf einem iPhone oder iPad aus.

## Windows (z. B. HP EliteBook)

1. **Node.js installieren:** Auf https://nodejs.org die LTS-Version für Windows (.msi) installieren. Ohne Admin-Rechte: dort die „Windows Binary (.zip)“ laden, entpacken und `node.exe` in den Spiel-Ordner kopieren.
2. **Starten:** Ordner entpacken und **Doppelklick auf `start.bat`**. Alternativ: im Ordner in die Adresszeile des Explorers `powershell` tippen, Enter, dann `node server.js`.
3. **Firewall:** Bei der Windows-Abfrage „Node.js JavaScript Runtime“ für **private und öffentliche Netzwerke zulassen**. Sonst kommen die anderen Geräte nicht durch.
4. Das Fenster zeigt den Beamer-Link (`http://localhost:3000/host?key=…`) und die Adresse für Mitspieler. Fehlt die WLAN-Adresse: in PowerShell `ipconfig` eingeben und die „IPv4-Adresse“ des WLAN-Adapters nehmen, also `http://<IPv4-Adresse>:3000`.
5. **Tunnel unter Windows:** `winget install --id Cloudflare.cloudflared` (oder die .exe von https://github.com/cloudflare/cloudflared/releases), dann in einem zweiten Fenster `cloudflared tunnel --url http://localhost:3000`.

Auf einem Firmen- oder Hochschul-Laptop können Installationen oder die Firewall-Freigabe gesperrt sein. Dann den Tunnel nutzen (braucht keine eingehende Freigabe) oder das Spiel auf einem privaten Laptop starten.
