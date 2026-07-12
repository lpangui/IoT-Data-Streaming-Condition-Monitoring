# IoT Data Streaming & Condition Monitoring

## Projektbeschreibung

Im Rahmen des Moduls **MW220 Internet of Things (IoT)** an der Hochschule Ludwigshafen wurde das Projekt **„Lego Mindstorms Color Sorter meets Industrie 4.0“** entwickelt.

Ziel des Projekts war die Integration eines Lego Mindstorms Systems in eine industrielle IoT-Umgebung. Dabei wurde eine Datenpipeline zur Erfassung, Übertragung, Verarbeitung und Speicherung von Sensordaten umgesetzt.

Der Schwerpunkt dieses Teilprojekts lag auf dem Aufbau eines **Data-Streaming-Systems mit Datenharmonisierung und Persistierung**. Die Sensordaten des Lego Mindstorms Systems wurden in Echtzeit übertragen, verarbeitet und in einer relationalen Datenbank gespeichert.

Die gespeicherten Daten bilden die Grundlage für weitere Anwendungen wie ein **Condition Monitoring zur Zustandsüberwachung des Systems**.

---

# Projektziele

Die zentralen Ziele des Projekts waren:

- Aufbau einer IoT-Datenpipeline für Echtzeit-Sensordaten
- Übertragung von Daten mittels MQTT Publish/Subscribe
- Verarbeitung und Harmonisierung heterogener Sensordaten
- Speicherung der Daten in einer relationalen Datenbank
- Vorbereitung der Datenbasis für Condition Monitoring
- Umsetzung eines industriellen IoT-Use-Cases

---

# Systemarchitektur

Die entwickelte IoT-Pipeline besteht aus mehreren Komponenten:

**Lego Mindstorms Sensoren → MQTT Broker → Node-RED → Datenharmonisierung → MariaDB → Condition Monitoring**

---

# Funktionale Komponenten

## MQTT Data Streaming

Für die Echtzeitkommunikation wurde das MQTT-Protokoll nach dem Publish/Subscribe-Prinzip verwendet.

Die Sensoren veröffentlichen Messwerte als MQTT-Nachrichten. Diese werden von definierten Subscriber-Komponenten empfangen und weiterverarbeitet.

- MQTT Topic-Struktur
- Beispiel einer übertragenen JSON-Nachricht
- MQTT Client mit empfangenen Sensordaten

**siehe Bild MQTT-Ansicht im Ordner Illustrationen für eine tiefere Betrachtung**

---

## Verarbeitung mit Node-RED

Node-RED wurde zur Verarbeitung und Transformation der Sensordaten eingesetzt.

Die Daten wurden:
- empfangen
- analysiert
- harmonisiert
- für die Speicherung vorbereitet

Durch die grafische Programmierung konnten Datenflüsse übersichtlich modelliert werden.

**siehe Bilder "node-red-flow" im Ordner Illustrationen für eine tiefere Betrachtung**
- Node-RED Flow mit MQTT Input, Verarbeitung und Datenbank-Output

---

## Datenharmonisierung

Die eingehenden Sensordaten wurden in ein einheitliches Datenformat überführt.

Beispielsweise wurden:

- Zeitstempel mittels des Windowing-Ansatzes ergänzt
- relevante Messwerte extrahiert

Dadurch konnten die Sensordaten effizient gespeichert und später analysiert werden.
**siehe Bild "Windowing" im Ordner Illustrationen für eine tiefere Betrachtung**

---

## Persistierung in MariaDB

Die harmonisierten Sensordaten wurden in einer relationalen Datenbank gespeichert.

Die Datenbank ermöglicht:

- langfristige Speicherung
- strukturierte Analyse
- Grundlage für Condition Monitoring

**siehe Bilder "Datenspeicherung Umgebung und Maschine" im Ordner Illustrationen für eine tiefere Betrachtung**

**siehe Programmcode der gesamten Umsetzung der Datenpersistierung- und harmonisierung im Ordner Code**

---

# Condition Monitoring

Die gespeicherten Sensordaten dienen als Grundlage für eine Zustandsüberwachung des Lego Mindstorms Systems.

Durch die Analyse historischer und aktueller Sensordaten können beispielsweise:

- Abweichungen erkannt
- Betriebszustände überwacht
- mögliche Fehler identifiziert

werden.

---

# Verwendete Technologien

| Technologie | Verwendung |
|---|---|
| MQTT | Echtzeit-Kommunikation zwischen IoT-Komponenten |
| Node-RED | Verarbeitung und Transformation der Sensordaten |
| JSON | Austauschformat für Sensordaten |
| JavaScript | Verarbeitung und Logik innerhalb der Datenpipeline |
| MariaDB | Persistierung der Sensordaten |
| SSH | Zugriff auf entfernte Systeme |
| PuTTY | Remote-Verbindung und Administration |

---

## Lernergebnisse

Durch das Projekt konnten praktische Kenntnisse in den Bereichen **Internet of Things, Datenkommunikation, Echtzeit-Datenverarbeitung, Datenmodellierung und industrielle Datenanalyse** aufgebaut werden.

Das Projekt zeigt den vollständigen Aufbau einer IoT-Datenpipeline und verbindet Sensordatenerfassung, Datenverarbeitung und Persistierung innerhalb eines Industrie-4.0-Szenarios.
