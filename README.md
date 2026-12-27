# Spurpfad für Android

[**Spurpfad 0.5.0 direkt herunterladen (.apk)**](https://raw.githubusercontent.com/IGemiXI/Spurpfad/main/Spurpfad-0.5.0.apk)

Spurpfad ist eine Android-Testversion zum Planen, Aufzeichnen und Vergleichen von Touren zu Fuß und auf dem Rad.

## Installieren und aktualisieren

Die APK auf dem Android-Gerät öffnen und die Installation bestätigen. Wer bereits 0.1 oder 0.2 verwendet, kann 0.5.0 darüber installieren. Vor dem Update kann unter „Mehr“ eine Sicherung exportiert werden.

Ab 0.3.0 unter **Mehr → App-Update → Auf Updates prüfen** nach einer neuen Version suchen. Android verlangt eine Bestätigung der Installation. Die App prüft Dateigröße, SHA-256, Paketname, Versionsnummer und Signatur.

- Paketname `de.spurpfad.outdoor`
- Version 0.5.0 · Build 5
- SHA-256 der APK `4bb149545199c43628851332f467b1f4bd3b10b5e8c88d93c987ecd67cc15301`

## Neu in Version 0.5.0

- **Outdoor** hebt Wege, Grünflächen und Gewässer hervor. Der Stil kann in „Runden entdecken“, „Karte & Route“ und „Mehr“ gewählt werden.
- **Straßen meiden** ist optional und gilt für neu berechnete Runden und manuelle Fuß- und Radrouten. „Schnellstraßen“ prüft auf Autobahnen und Schnellstraßen, „+ Hauptstraßen“ zusätzlich auf Hauptstraßen. Für gespeicherte Routen, GPX und direkte Linien erfolgt keine nachträgliche Prüfung.
- **Andere Runden suchen** probiert weitere Richtungen aus und behält bisherige Vorschläge, wenn keine neue Runde passt. „Runden wechseln“ schaltet zwischen zwei erfolgreichen Suchen um. Eine einzelne nicht berechenbare Variante beendet die Suche nicht mehr.

Der Straßenfilter prüft einen Abstand von etwa 25 m zu Linien mit den Kartenmerkmalen motorway, trunk oder expressway, optional auch primary. Die Klassifizierung in den Kartendaten kann unvollständig sein. Auch Parallelwege, Kreuzungen und Brücken können herausfallen. Bei fehlenden Straßendaten wird keine ungeprüfte Route als gefilterter Treffer angeboten. Bei einer manuellen Planung mit Konflikt bitte die Wegpunkte anpassen.

## Runden entdecken

1. **Start → Runden entdecken** öffnen. **Outdoor** oder **Standard** für den Kartenhintergrund auswählen. Per GPS, Ortssuche oder Tipp auf die Karte den Start wählen.
2. Aktivität und Wunschlänge zwischen 2 und 40 km einstellen. **Runden finden** berechnet online bis zu drei Vorschläge. Miniaturen zeigen den Verlauf, die tatsächliche Strecke und die geschätzte Zeit. Das Lesezeichen speichert die Auswahl unter „Karte & Route“.
3. **Runde auswählen → Navigation starten** antippen. Am Startpunkt beginnt die Führung. Die App zeigt Richtung, Reststrecke und Abweichungen. Unter „Mehr“ lassen sich Sprachansagen ein- und ausschalten. Am Ziel die Aufzeichnung beenden.

Die Vorschläge werden automatisch mit OSRM und OpenStreetMap-Daten erstellt. Je nach Wegenetz können weniger oder keine Runden verfügbar sein. Gehen, Laufen und Trail nutzen das Fußprofil. Bitte Wegbeschaffenheit, Sperrungen und Regeln für Hunde vor Ort prüfen.

Neu berechnete Routen können Abbiegehinweise enthalten. Ältere Routen, GPX und direkt verbundene Punkte bieten nur Spurführung. Bei einer Abweichung gibt es keine automatische Neuberechnung. GPS und Sprachausgabe hängen vom Gerät ab. Die Testversion wurde mit simuliertem GPS geprüft.

## Datenschutz und Lizenzen

Nach Zustimmung sendet die App für die Routensuche Start und Zwischenpunkte an routing.openstreetmap.de (FOSSGIS), wo Anfragen protokolliert werden. Für bis zu drei Vorschläge prüft die App je Suche höchstens fünf Varianten. Die Standardkarte nutzt OpenStreetMap. Der Outdoor-Stil und die optionale Straßenprüfung laden nach Zustimmung Kartenausschnitte von OpenFreeMap. Der Anbieter erhält die IP-Adresse und sieht die angeforderten Bereiche. Die Straßenprüfung arbeitet unabhängig vom angezeigten Kartenstil. Ortssuche und Sprachausgabe können je nach Android-Anbieter online arbeiten.

Die Update-Prüfung ruft die Versionsdaten und bei gewähltem Download die APK von GitHub ab. Dabei erhält GitHub Verbindungsdaten wie die IP-Adresse. Die App überträgt für das Update keine Touren oder Tagebucheinträge.

Dieses Repository enthält die Android-Distribution und die dazugehörigen Versions- und Lizenzinformationen. [Hinweise zu eingebundenen Komponenten und Datenquellen](NOTICE.txt). Die jeweiligen Rechte an Bibliotheken und Daten verbleiben bei ihren Rechteinhabern.
