# OWBN – Programme für die Fachgruppe Ortung

Drei Windows-Programme aus der Fachgruppe Ortung des THW-Ortsverbands Wiesbaden – für den Einsatz, für die
Führungsausbildung und für die Planung der Ausbildungsdienste. Hier liegen **nur die Installer**, kein Quellcode.

| Programm | Wofür | Download |
|---|---|---|
| **OWBN – Einsatztracker Ortung** | Lagedarstellung im Einsatz mit Meshtastic-Trackern | [Neueste Version](https://github.com/Benschyb/OWBN-Downloads/releases?q=Einsatztracker) |
| **OWBN – Zugtrupp-Planspiel** | Führungsübung für den Zugtrupp eines Technischen Zuges | [Neueste Version](https://github.com/Benschyb/OWBN-Downloads/releases?q=planspiel) |
| **OWBN – Dienstplaner** | Samstagsdienste der Fachgruppe Ortung planen | [Neueste Version](https://github.com/Benschyb/OWBN-Downloads/releases?q=dienstplaner) |

Alle Downloads: **[Releases](https://github.com/Benschyb/OWBN-Downloads/releases)** – je Programm steht dort immer nur die neueste Version, mit dem
ganzen Versionsverlauf.

---

## OWBN – Einsatztracker Ortung

Lagedarstellung für die Fachgruppe Ortung: Die Trupps tragen Meshtastic-Tracker, der Laptop zeigt ihre Positionen
live auf einer Offline-Karte.

- Trupps mit Status, Rückmeldungen mit Erinnerung, Chat mit den Trupps
- Suchgebiete und Sektoren auf der Karte zeichnen, Funde erfassen
- Offline-Karten zum Herunterladen, Koordinaten in UTMREF (UTM umschaltbar)
- Einsatzprotokoll und Einsatzbericht als PDF
- Trainingsmodus mit simulierten Trupps – der Ausbilder steuert die Übung vom Tablet aus
- Internet-Brücke (MQTT) für Trupps außerhalb der Funkreichweite
- Bedienungs- und Ausbilder-Anleitung als PDF im Programm

**Benötigt:** Meshtastic-Geräte (z. B. per USB am Laptop). Ohne Geräte läuft der Trainingsmodus.

## OWBN – Zugtrupp-Planspiel

Führungsübung für den Zugtrupp: Lage, Kräfte, Aufträge und Meldungen in Echtzeit – der Ausbilder spielt Lage
und Einheiten vom Tablet aus ein.

- Zug mit Einheiten und Fahrzeugen, Lagekarte, Aufträge, Versorgung und Ablösung
- Meldungen und Einsatztagebuch, Fachberater und Kräfte von außen anfordern
- 18 Einsatzfälle (z. B. Hochwasser, Gebäudeeinsturz, Stromausfall, Bahnunfall, Personensuche), dazu Zufallsfälle
  und Zwischenfälle
- Ausbilder-Tablet im WLAN: Fall steuern, Ereignisse einspielen, Einheiten stören, Notizen
- Auswertung mit Ampeln, Musterlösung, Zeitraffer und Auswertungsbogen als PDF
- Tutorial mit kurzen Videos, Bedienungs- und Ausbilder-Anleitung als PDF

## OWBN – Dienstplaner

Plant die Samstagsdienste der Fachgruppe Ortung – vom Curriculum zum fertigen Dienstplan.

- Curriculum der Fachausbildung einlesen und je Thema Gerät, Helferzahl und passendes Gelände festlegen
- Gelände mit Fotos, Koordinate (UTMREF), Fahrzeit und Hinweisen – auch als PDF
- Vorbereitete Übungen der Gruppe mit Ablauf, Vorbereitung und angehängten Skizzen
- Dienstvorschlag mit Uhrzeiten, Pausen, Verlegung, Stationen oder als durchgehende Übungslage
- Zeiten einzelner Blöcke ändern – alle späteren Blöcke rücken automatisch mit
- Dienstplan als PDF, nach dem Dienst eine kurze Zusammenfassung zum Weiterleiten
- Gemeinsam planen: alles exportieren und beim anderen importieren
- Bedienungsanleitung als PDF im Programm

**Wichtig:** Das Curriculum ist THW-intern und **nicht** im Programm enthalten – jeder liest es bei sich selbst ein.

---

## Installation

1. Unter [Releases](https://github.com/Benschyb/OWBN-Downloads/releases) beim gewünschten Programm die Datei `…-Setup-….exe` (unter „Assets“)
   herunterladen.
2. Starten und den Schritten folgen. Windows fragt eventuell nach, weil das Programm nicht signiert ist:
   „Weitere Informationen“ → „Trotzdem ausführen“.
3. Eine vorhandene Installation wird einfach aktualisiert – **alle Daten bleiben erhalten**.

**Voraussetzung:** Windows 10 oder 11 (64 Bit). Kein Internet nötig – außer für Updates, Karten-Downloads und
„In Karte öffnen“.

## Updates

Alle drei Programme suchen beim Start höchstens einmal am Tag still nach einer neuen Version und zeigen dann unten
rechts einen Hinweis. Von Hand: **Hilfe → Nach Updates suchen …**. Nach einem Update erscheint einmal „Was ist
neu“.

## Daten und Datenschutz

- Alle Daten bleiben auf dem eigenen Rechner (Ordner im Benutzerverzeichnis) und werden nirgendwohin gesendet.
- Die Update-Prüfung fragt nur die öffentliche Versionsliste dieser Seite ab – ohne persönliche Daten.
- Der Dienstplaner führt bewusst keinen Ausbildungsstand einzelner Helfer.

---

*Fachgruppe Ortung – THW Ortsverband Wiesbaden. Kein offizielles Programm der Bundesanstalt THW.*
