# Spurpfad für Android

[**Spurpfad 0.7.0 direkt herunterladen (.apk)**](https://raw.githubusercontent.com/IGemiXI/Spurpfad/main/Spurpfad-0.7.0.apk)

Spurpfad ist eine Android-Testversion zum Planen, Aufzeichnen und Vergleichen von Touren zu Fuß und auf dem Rad.

## Installieren und aktualisieren

Die APK auf dem Android-Gerät öffnen und die Installation bestätigen. Wer bereits 0.1 oder 0.2 verwendet, kann 0.7.0 darüber installieren. Vor dem Update kann unter „Mehr“ eine Sicherung exportiert werden.

Ab 0.3.0 unter **Mehr → App-Update → Auf Updates prüfen** nach einer neuen Version suchen. Android verlangt eine Bestätigung der Installation. Die App prüft Dateigröße, SHA-256, Paketname, Versionsnummer und Signatur.

- Paketname `de.spurpfad.outdoor`
- Version 0.7.0 · Build 7
- SHA-256 der APK `230d9b6924980d257b4c2c012bdf9396cb59b0ff553b8f5449f0b012dde19c29`

## Neu in Version 0.7.0

**Start → Runden entdecken** sucht automatisch geschlossene Rundstrecken. Die App entfernt Abstecher an wiederholt besuchten Kreuzungen. Sie verwirft Varianten mit erkannten Kehrtwenden oder längeren doppelt gelaufenen Abschnitten. Sie verbindet dabei keine Wegenden per Luftlinie. Die Prüfung gilt für lokale und online berechnete Vorschläge.

- **Max. Abstand zum Einstieg** begrenzt die Luftlinie vom gewählten Start zur Runde auf 25, 100 oder 300 m. Voreingestellt sind 100 m. Die angezeigte Rundenlänge und Navigation beginnen am Einstieg. Den Weg dorthin bitte separat prüfen.
- Unter **Karte & Route** einen Start setzen und **Rundstrecke ab hier** wählen. Mit zwei Punkten sucht **Rundstrecke über B** einen Rundweg, der bis auf 50 m an B vorbeiführt. Liegt B am Ende einer Sackgasse, hilft oft eine nahe Wegkreuzung.
- Die tatsächliche Länge kann um bis zu 28 % vom Wunsch abweichen. Fehlt eine passende Runde, bleiben die Filter aktiv. Bei einer erneuten Suche sind die bisherigen Ergebnisse weiter verfügbar.
- Entfernungen und Abbiegehinweise werden auf die verbleibende Runde angepasst, bei lokaler Planung auch Höhenprofil und Weganteile. Manuelle Routen, GPX und gespeicherte Touren bleiben unverändert.

Die Erkennung hängt von den Kartendaten ab. Kurze Überschneidungen können unentdeckt bleiben, eng parallele Wege können aussortiert werden.

## Lokale Planung mit heruntergeladenem Wegenetz

**Start → Runden entdecken → Startpunkt wählen → Wegenetz laden**. Den einmaligen Download am besten im WLAN ausführen und die App geöffnet lassen. Die Größe hängt von der Region ab und kann mehrere hundert MB betragen. Unter „Mehr“ lassen sich die Dateien aktualisieren und löschen. Für weitere Regionen dort auf der Karte einen Startpunkt wählen. An der Grenze zwischen zwei Regionen können beide Dateien nötig sein.

- **Planung auf dem Handy** ist nach dem Download für die Region aktiv. Die Wege werden mit der integrierten BRouter-Engine berechnet. Es ist keine weitere App erforderlich. „Online nutzen“ wechselt zur bisherigen Suche.
- **Wald & Pfade**, **Ruhige Wege** und **Wenig Steigung** beeinflussen die Routenwahl. Diese Wünsche lassen sich je nach Wegenetz unterschiedlich gut erfüllen.
- Die lokale Suche schließt als Autobahn oder Schnellstraße erkannte Straßenabschnitte aus. Optional werden auch Treppen und Hauptstraßen (primary) ausgeschlossen. Kreuzungen, benachbarte Wege und fehlende oder falsche Karteneinträge bleiben möglich.
- Spurpfad prüft lokal bis zu zehn Varianten und zeigt bis zu drei Runden mit Höhenprofil, Anstieg und einer Schätzung des Untergrunds. Die Entfernung zum Einstieg wird für jede Runde angezeigt. Die App navigiert ab dem Einstieg.

Das regionale Wegenetz dient der Berechnung. Für den Kartenhintergrund wird weiterhin eine Onlinekarte oder eine separat geladene lokale Rasterkarte benötigt. Die App kennt keine aktuellen Sperrungen und prüft keine Eignung für Hunde. Bei Abweichung gibt sie eine Warnung. Eine automatische Neuberechnung während der Tour ist noch nicht enthalten.

## Online-Planung und Karten

- **Outdoor** hebt Wege, Grünflächen und Gewässer hervor. Der Stil kann in „Runden entdecken“, „Karte & Route“ und „Mehr“ gewählt werden.
- **Straßen meiden** ist optional und gilt für neu berechnete Runden und manuelle Fuß- und Radrouten. „Schnellstraßen“ prüft auf Autobahnen und Schnellstraßen, „+ Hauptstraßen“ zusätzlich auf Hauptstraßen. Für gespeicherte Routen, GPX und direkte Linien erfolgt keine nachträgliche Prüfung.
- **Andere Runden suchen** probiert weitere Richtungen aus und behält bisherige Vorschläge, wenn keine neue Runde passt. „Runden wechseln“ schaltet zwischen zwei erfolgreichen Suchen um. Eine einzelne nicht berechenbare Variante beendet die Suche nicht mehr.

Der Straßenfilter prüft einen Abstand von etwa 25 m zu Linien mit den Kartenmerkmalen motorway, trunk oder expressway, optional auch primary. Die Klassifizierung in den Kartendaten kann unvollständig sein. Auch Parallelwege, Kreuzungen und Brücken können herausfallen. Bei fehlenden Straßendaten wird keine ungeprüfte Route als gefilterter Treffer angeboten. Bei einer manuellen Planung mit Konflikt bitte die Wegpunkte anpassen.

## Runden entdecken

1. **Start → Runden entdecken** öffnen. **Outdoor** oder **Standard** für den Kartenhintergrund auswählen. Per GPS, Ortssuche oder Tipp auf die Karte den Start wählen.
2. Aktivität und Wunschlänge zwischen 2 und 40 km einstellen. **Runden finden** berechnet bis zu drei Vorschläge. Miniaturen zeigen den Verlauf, die tatsächliche Strecke und die geschätzte Zeit. Das Lesezeichen speichert die Auswahl unter „Karte & Route“.
3. **Runde auswählen → Navigation starten** antippen. Am Startpunkt beginnt die Führung. Die App zeigt Richtung, Reststrecke und Abweichungen. Unter „Mehr“ lassen sich Sprachansagen ein- und ausschalten. Am Ziel die Aufzeichnung beenden.

Spurpfad berechnet Vorschläge lokal mit BRouter oder online mit OSRM. Beide verwenden OpenStreetMap-Daten. Je nach Wegenetz können weniger oder keine Runden verfügbar sein. Gehen, Laufen und Trail nutzen das Fußprofil. Bitte Wegbeschaffenheit, Sperrungen und Regeln für Hunde vor Ort prüfen.

Neu berechnete Routen können Abbiegehinweise enthalten. Ältere Routen, GPX und direkt verbundene Punkte bieten nur Spurführung. Bei einer Abweichung gibt es keine automatische Neuberechnung. GPS und Sprachausgabe hängen vom Gerät ab. Die Testversion wurde mit simuliertem GPS geprüft.

## Datenschutz und Lizenzen

Beim Gebietsladen erhält brouter.de IP-Adresse und gewählte Region. Die lokale Routenberechnung gibt keine Wegpunkte an einen Routendienst weiter. Kartendarstellung, Ortssuche und Sprachausgabe können unabhängig davon online arbeiten.

Nach Zustimmung sendet die App für die Online-Routensuche Start und Zwischenpunkte an routing.openstreetmap.de (FOSSGIS), wo Anfragen protokolliert werden. Für bis zu drei Vorschläge prüft die App je Suche höchstens fünf Varianten. Die Standardkarte nutzt OpenStreetMap. Der Outdoor-Stil und die optionale Straßenprüfung laden nach Zustimmung Kartenausschnitte von OpenFreeMap. Der Anbieter erhält die IP-Adresse und sieht die angeforderten Bereiche. Die Straßenprüfung arbeitet unabhängig vom angezeigten Kartenstil. Ortssuche und Sprachausgabe können je nach Android-Anbieter online arbeiten.

Die Update-Prüfung ruft die Versionsdaten und bei gewähltem Download die APK von GitHub ab. Dabei erhält GitHub Verbindungsdaten wie die IP-Adresse. Die App überträgt für das Update keine Touren oder Tagebucheinträge.

Dieses Repository enthält die Android-Distribution und die dazugehörigen Versions- und Lizenzinformationen. [Hinweise zu eingebundenen Komponenten und Datenquellen](NOTICE.txt). Die jeweiligen Rechte an Bibliotheken und Daten verbleiben bei ihren Rechteinhabern.
