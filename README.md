<p align="center"><a href="https://o0ro.github.io/nyxshark/"><img src="img/banner.webp" alt="NyxShark" width="100%"></a></p>

# NyxShark

**Der Hai, der in der Nacht jagt.** NyxShark zeigt dir, was in deinem Netz los ist: wer da ist, was über die Leitung geht, wo es hakt und warum. Netzwerk-Werkzeuge für Android, ohne Root, ohne Werbung, ohne Konto.

Ab Android 13. Alle Screenshots zeigen erfundene Daten.

[Zur Seite mit allen Bildern](https://o0ro.github.io/nyxshark/) · [Installieren](#installieren) · [Monitor](#monitor) · [Pakete](#pakete) · [Werkzeuge](#werkzeuge) · [Funk](#funk)

> **English:** Network tools for Android, no root needed: bandwidth monitor, packet capture, network and port scan, DNS, TLS and HTTP checks, Wi-Fi map and more. The app speaks English and German. Add the repository below to F-Droid to install it.

## Installieren

Auf dem Handy mit [F-Droid](https://f-droid.org/) [die Seite](https://o0ro.github.io/nyxshark/) öffnen und auf „In F-Droid hinzufügen“ tippen. Oder diese Adresse in F-Droid unter Einstellungen → Paketquellen eintragen:

    https://o0ro.github.io/nyxshark/repo?fingerprint=ED0B16DA272F921FDFA7CDE15FA0DA5AB52B9AA7886F794B0E7E133E3FD49D2F

## Monitor

Die Startseite: auf einen Blick sehen, ob alles läuft.

<p><img src="img/monitor.webp" width="200" alt="Startseite mit Bandbreite und Verbindungsqualität" title="Startseite mit Bandbreite und Verbindungsqualität"></p>

- **Status**: Internet erreichbar oder nicht, VPN, privates DNS und Datenvolumen, dazu WLAN-Details und der Verlauf der Verbindungswechsel.
- **Bandbreite**: Download und Upload live als Kurve. Auf Wunsch stehen sie als Symbol in der Statusleiste, in jeder App sichtbar.
- **Verbindungsqualität**: Antwortzeit und Verlust zum Router und zum DNS-Server, mit einem Urteil in Klartext.
- **Speedtest**: Download, Upload und Latenz gegen Cloudflare oder einen LibreSpeed-Server. Misst auch die Latenz unter Last (Bufferbloat) und benotet sie von A+ bis F. Die letzten 200 Ergebnisse bleiben auf dem Handy, mit Vergleich nach Netz und Tageszeit.

## Pakete

Mitlesen, was dein Handy sendet und empfängt. Der Verkehr läuft dafür über ein VPN, das nur auf dem Handy selbst existiert.

<p><img src="img/packets.webp" width="200" alt="Mitschnitt mit App, Protokoll und Warnung bei unverschlüsselten Daten" title="Mitschnitt mit App, Protokoll und Warnung bei unverschlüsselten Daten"> <img src="img/packets_apps.webp" width="200" alt="Welche App mit welchen Servern spricht" title="Welche App mit welchen Servern spricht"> <img src="img/packets_statistics.webp" width="200" alt="Statistik mit Problemen in Klartext" title="Statistik mit Problemen in Klartext"> <img src="img/conversation.webp" width="200" alt="Eine ganze Verbindung als Text" title="Eine ganze Verbindung als Text"></p>

- **Mitschnitt**: Alle Pakete mit App-Namen, Filter und Details bis aufs Byte. Pakete lassen sich markieren und mit Notizen versehen.
- **Verbindungen und Apps**: Ganze Verbindungen als Text oder Hex lesen und sehen, welche App mit wem spricht.
- **Statistik**: Protokolle, Verkehr über die Zeit und größte Gesprächspartner. Probleme stehen in Klartext da, etwa unbeantwortete Verbindungen oder langsame Server, mit Sprung zu den Paketen.
- **Eingrenzen**: Nur bestimmte Apps oder Server aufzeichnen.
- **PCAP**: Als pcap für Wireshark speichern, fremde Mitschnitte (pcap und pcapng) öffnen und auswerten.

## Werkzeuge

Für alles, was du gezielt wissen willst. Viele Ergebnisse lassen sich als Markdown, HTML oder JSON speichern und teilen.

### Mein Netz

<p><img src="img/diagnose.webp" width="200" alt="Was ist kaputt? nennt den Schuldigen" title="Was ist kaputt? nennt den Schuldigen"> <img src="img/devices.webp" width="200" alt="Geräte im Netz mit Name, Modell und Diensten" title="Geräte im Netz mit Name, Modell und Diensten"> <img src="img/fritz.webp" width="200" alt="FRITZ!Box: Auffälliges zuerst" title="FRITZ!Box: Auffälliges zuerst"> <img src="img/line.webp" width="200" alt="Internetanschluss: NAT, CGNAT und Erreichbarkeit" title="Internetanschluss: NAT, CGNAT und Erreichbarkeit"></p>

- **Was ist kaputt?**: Ein Tipp prüft WLAN, Router, DNS, Internet, Anmeldeseite, IPv6, Verlust und MTU, nennt den wahrscheinlichen Schuldigen und was du versuchen kannst.
- **Geräte im Netz**: Findet Geräte per Ping, TCP, mDNS und UPnP, mit Name, Modell, Hersteller und Diensten. Zeigt, was seit dem letzten Scan neu ist oder fehlt.
- **Netzaufbau**: Router, Access Point und Switches (MikroTik, Ubiquiti, Netgear, SNMP) und welches Gerät an welchem Port hängt.
- **Internetanschluss**: Öffentliche Adresse, NAT, CGNAT, DS-Lite und ob du von außen erreichbar wärst. Ab Version 0.32 erkennt es auch einen zweiten Router, sagt, was bei „unbekannt“ hilft, und verdeckt Adressen für Screenshots.
- **FRITZ!Box** (ab 0.32): Liest über TR-064 Internetzustand, DSL-Werte, Auslastung, Portfreigaben, WLAN und Ereignisse und nennt, was auffällt. Ändert nichts an der Box.
- **Roaming-Test**: Pingt beim Gehen zehnmal pro Sekunde und zeigt jeden Wechsel des Access Points: Signal davor und danach, verlorene Pings und ob man es im Gespräch merkt.
- **iperf**: Misst das Tempo zwischen zwei Geräten, als Client oder Server, für iperf2 und iperf3, mit TCP und UDP.
- **Wake-on-LAN**: Weckt Rechner im lokalen Netz und sagt, wann sie wach sind.

### Ziel prüfen

<p><img src="img/ports.webp" width="200" alt="Port-Scan mit Programm und Version" title="Port-Scan mit Programm und Version"> <img src="img/trace_live.webp" width="200" alt="Traceroute, die weitermisst" title="Traceroute, die weitermisst"> <img src="img/ping.webp" width="200" alt="Dauerping mit Verlust und Jitter" title="Dauerping mit Verlust und Jitter"> <img src="img/mtu.webp" width="200" alt="MTU-Test mit Einstellung für WireGuard" title="MTU-Test mit Einstellung für WireGuard"></p>

- **Port-Scan**: Offene TCP- und UDP-Ports und was dahinter läuft, mit Programm, Version und System. Auf Wunsch mit Hinweisen auf bekannte Schwachstellen aus der NVD.
- **Ping**: Läuft, bis du ihn stoppst, mit Verlust, Jitter und Verlauf, für IPv4 und IPv6.
- **Traceroute**: Die Router auf dem Weg zum Ziel, auf Wunsch dauerhaft wie mtr. Sagt dazu, wenn Verlust in der Mitte harmlos ist, und schlägt auf Tipp die Betreiber nach.
- **MTU-Test**: Das größte Paket, das ungeteilt durchkommt, mit Einordnung und passender Einstellung für WireGuard.
- **Scan-Profile**: Mehrere Prüfungen mit einem Tipp, für Webseite, Domain oder Gerät.

### Web und DNS

<p><img src="img/flow.webp" width="200" alt="Verbindung erklärt, Schritt für Schritt" title="Verbindung erklärt, Schritt für Schritt"> <img src="img/flow_compare.webp" width="200" alt="HTTP/1.1 und HTTP/2 im Vergleich" title="HTTP/1.1 und HTTP/2 im Vergleich"> <img src="img/http_grade.webp" width="200" alt="HTTP-Prüfer mit Sicherheitsnote" title="HTTP-Prüfer mit Sicherheitsnote"> <img src="img/tls.webp" width="200" alt="TLS-Prüfer" title="TLS-Prüfer"></p>

- **Verbindung erklärt**: Ein Aufruf als Ablauf: wer wann wen fragt, was über die Leitung geht und ab wann verschlüsselt ist, mit erklärten Fachbegriffen. HTTP/1.1, HTTP/2 und HTTP/3 lassen sich nebeneinander vergleichen.
- **DNS-Analyse**: Einträge, Zonentransfer, Subdomains und Hinweise zu SPF, DMARC, CAA und DNSSEC. Auf Wunsch Domain-Info und Subdomains aus Zertifikaten.
- **DNS-Vergleich**: Dieselbe Frage an dein Netz, Cloudflare, Google, Quad9 und AdGuard, unverschlüsselt, über TLS und über HTTPS, mit Zeiten und Abweichungen.
- **TLS-Prüfer**: Zertifikat, Ablauf, TLS-Versionen und die Kette Schritt für Schritt erklärt. Listet auf Knopfdruck die Verschlüsselungsverfahren auf und prüft auch Mailserver.
- **HTTP-Prüfer**: Weiterleitungen, Header, Antwortzeiten, Sicherheitsnote und erkannte Technik.
- **Anfragen**: Eigene HTTP-Anfragen senden, speichern und vergleichen, mit Variablen und curl zum Einfügen und Kopieren.
- **MQTT-Client**: Themen abonnieren, Nachrichten als Text, JSON oder Hex lesen und senden, mit und ohne TLS.

### Helfer

<p><img src="img/decoder_qr.webp" width="200" alt="Decoder mit QR-Code fürs WLAN" title="Decoder mit QR-Code fürs WLAN"> <img src="img/subnet.webp" width="200" alt="Subnetz-Rechner" title="Subnetz-Rechner"> <img src="img/backup.webp" width="200" alt="Sicherung in eine Datei" title="Sicherung in eine Datei"></p>

- **Decoder**: Base64, URL, Hex, JWT, Hashes, Zeitstempel, Zertifikate und QR-Codes. Alles offline.
- **Subnetz-Rechner**: Netz, Maske, Hostbereich und Aufteilung, für IPv4 und IPv6.
- **Sicherung**: Einstellungen, Anfragen, Scan-Verlauf, Speedtests und Karten in einer Datei sichern und wieder einspielen. Zugangsdaten sind nie dabei.

## Funk

WLAN, Mobilfunk und Bluetooth in deiner Umgebung.

<p><img src="img/map.webp" width="200" alt="Karte der WLAN-Abdeckung auf dem Grundriss" title="Karte der WLAN-Abdeckung auf dem Grundriss"> <img src="img/map_ap.webp" width="200" alt="Welcher Access Point wo der stärkste ist" title="Welcher Access Point wo der stärkste ist"> <img src="img/wifi.webp" width="200" alt="WLAN-Scan" title="WLAN-Scan"> <img src="img/channels.webp" width="200" alt="Kanäle mit Empfehlung" title="Kanäle mit Empfehlung"></p>

- **WLAN**: Alle Netze in Reichweite mit Signal, Kanal, Sicherheit, Standard und geschätzter Entfernung.
- **Kanäle**: Wer auf welchem Kanal funkt und welcher für dich der beste ist.
- **Karte**: Signal, Access Points, Datenrate und Störabstand auf deinem Grundriss. Beim Rundgang entstehen die Messpunkte von selbst; Wände und Access Points machen die Karte genauer.
- **Mobilfunk**: Genutzte Zellen mit Band, Signal und Zellen-ID, für 4G und 5G.
- **Bluetooth**: Hört eine Minute lang auf Geräte in der Nähe, mit Name, Hersteller, Signal und Beacons. Verbindet sich nie und speichert nichts.

## Datenschutz und Berechtigungen

- **Zugangsdaten bleiben flüchtig**: Kennwörter für FRITZ!Box, Switches und MQTT stehen nur im Speicher und sind weg, sobald die App beendet ist.
- **Nachschlagen nur auf Tipp**: Verzeichnisse wie crt.sh, die NVD oder Team Cymru fragt die App erst, wenn du es auslöst.
- **Nur eigene Netze prüfen**: Scanne nur Geräte und Server, die dir gehören oder für die du eine Erlaubnis hast.

Die App fragt nach Berechtigungen erst, wenn du sie brauchst:

- **Lokales Netz**: ohne sie sperrt Android ab Version 17 den Zugriff auf Geräte im Heimnetz
- **Standort**: verlangt Android für WLAN-Scan und Mobilfunkzellen
- **Geräte in der Nähe**: nur für die Bluetooth-Ansicht
- **Benachrichtigungen**: für die Bandbreite in der Statusleiste
- **VPN**: nur für den Mitschnitt, und nur auf dem Handy selbst
