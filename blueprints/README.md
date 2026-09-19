# Blueprints

Sammlung meiner Home Assistant Blueprints. Jedes Blueprint liegt als DE- und EN-Variante vor und lässt sich direkt über den Import-Button in Home Assistant laden.

## Übersicht

| Blueprint | Beschreibung | Import |
| --- | --- | --- |
| Update-Benachrichtigungen | Push für alle verfügbaren HA-Updates | [DE](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/notify_all_updates_de.yaml) / [EN](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/notify_all_updates_en.yaml) |
| Batteriestand | Prüfung aller Batteriesensoren mit zweistufiger Warnung | [DE](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/batterie_warnung_de.yaml) / [EN](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/batterie_warnung_en.yaml) |
| TeamTracker | Spiel-Benachrichtigungen für ein getracktes Team | [DE](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/teamtracker_push_de.yaml) / [EN](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/teamtracker_push_en.yaml) |
| Dreame Raumreinigung | Universeller Blueprint für Dreame-Sauger | [DE](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/mova_dreame_raumreinigung_de.yaml) / [EN](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/mova_dreame_raumreinigung_en.yaml) |

---

### 🔔 Update-Benachrichtigungen

Benachrichtigung für alle verfügbaren HA-Updates per Push-Notification.

- Bis zu 3 Geräte (1 Pflicht, 2 optional)
- iOS & Android Support
- Backup vor Installation
- Erinnerungs-Intervall konfigurierbar
- Manueller Start möglich
- Benachrichtigung verschwindet nach Installation
- Integrations-Icon in Benachrichtigung ein-/ausblendbar

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/notify_all_updates_de.yaml)

---

### 🔋 Batteriestand-Erkennung & Benachrichtigung

Regelmäßige Prüfung aller Batteriesensoren mit zweistufiger Warnung und automatischem Aufräumen der Notifications.

- Bis zu 3 Geräte (1 Pflicht, 2 optional)
- iOS & Android Support
- Zweistufige Warnung: normal & kritisch (mit konfigurierbarem `interruption-level`)
- Sensor-Zähler im Benachrichtigungstitel
- Persistente HA-Notification (wird automatisch gelöscht wenn alles OK ist)
- Push-Notifications werden nach Batteriewechsel automatisch entfernt
- Erinnerungs-Intervall konfigurierbar
- Zeitfenster & Wochentag konfigurierbar
- Sensoren ausschließbar (z.B. Smartphones)

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/batterie_warnung_de.yaml)

---

### ⚽ TeamTracker Spiel-Benachrichtigungen

Push-Benachrichtigungen für ein per TeamTracker-Integration getracktes Fußball-Team.

- Bis zu 3 Geräte (1 Pflicht, 2 optional)
- Anstoß-Erinnerung mit konfigurierbarer Vorlaufzeit
- Benachrichtigung bei Spielbeginn
- Halbzeitstand
- Tore (eigene & Gegentore), jeweils mit Einordnung (Führung übernommen / Ausgleich / Vorsprung ausgebaut / verkürzt)
- Endstand inkl. Sieg / Niederlage / Unentschieden
- Alle Benachrichtigungstypen einzeln ein-/ausschaltbar

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/teamtracker_push_de.yaml)

---

### 🧹 Dreame Raumreinigung – Universell

Universeller Blueprint für alle Dreame-Sauger. Ersetzt Einzelraum-Automationen und den Gesamtlauf `Alles reinigen` mit Split trocken/nass. Pro Raum eine Automation aus diesem Blueprint.

- Funktioniert mit jedem Dreame-Sauger (`vacuum.*`)
- Segmente kommagetrennt (`5` oder `5,7,8`) oder per JSON-Mapping (`room_map`)
- Alle Auslöser optional, auch manueller Start über `automation.trigger`
- Unterstützung für `input_button`, zusätzliche Entitäten und Zeit-Auslöser
- Erster und zweiter Lauf getrennt konfigurierbar (z.B. trocken dann nass)
- Reinigungsmodus, Washing Mode und Mop Extension einstellbar
- Saugstärke und Wischfeuchte global, raumspezifisch und zeitabhängig
- Teppich-, Boden- und erweiterte Optionen (AI-Hinderniserkennung, Gap Extension u.a.)
- Bedingungen: Anwesenheit, Tür, Babysitter, Gäste, Kalender, Batterie, Wasser, Verfügbarkeit
- Benachrichtigungen bei Start, Ende oder Block

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/mova_dreame_raumreinigung_de.yaml)

---

## English

### 🔔 Update Notifications

Push notification for all available HA updates.

- Up to 3 devices (1 required, 2 optional)
- iOS & Android support
- Backup before installation
- Configurable reminder interval
- Manual trigger possible
- Notification clears after installation
- Integration icon in notification can be toggled

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/notify_all_updates_en.yaml)

---

### 🔋 Battery Level Detection & Notification

Regular check of all battery sensors with two-level warnings and automatic notification cleanup.

- Up to 3 devices (1 required, 2 optional)
- iOS & Android support
- Two-level warnings: normal & critical (with configurable `interruption-level`)
- Sensor count in notification title
- Persistent HA notification (automatically dismissed when all batteries are OK)
- Push notifications automatically cleared after battery replacement
- Configurable reminder interval
- Configurable time window & day of week
- Sensors can be excluded (e.g. smartphones)

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/batterie_warnung_en.yaml)

---

### ⚽ TeamTracker Game Notifications

Push notifications for a soccer team tracked via the TeamTracker integration.

- Up to 3 devices (1 required, 2 optional)
- Kickoff reminder with configurable lead time
- Notification when the game starts
- Halftime score
- Goals (yours & opponent's), each labeled (took the lead / equalized / extended the lead / reduced the gap)
- Final score including win / loss / draw
- All notification types can be toggled individually

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/teamtracker_push_en.yaml)

---

### 🧹 Dreame Room Cleaning – Universal

Universal blueprint for all Dreame vacuums. Replaces single-room automations and the `clean all` run with a dry/wet split. One automation per room from this blueprint.

- Works with any Dreame vacuum (`vacuum.*`)
- Segments as comma-separated list (`5` or `5,7,8`) or via JSON mapping (`room_map`)
- All triggers optional, also supports manual start via `automation.trigger`
- Supports `input_button`, additional entities and time trigger
- First and second run configurable separately (e.g. dry then wet)
- Cleaning mode, washing mode and mop extension configurable
- Suction and humidity globally, per room and time-based
- Carpet, floor and advanced options (AI obstacle avoidance, gap extension etc.)
- Conditions: presence, door, babysitter, guests, calendar, battery, water, availability
- Notifications on start, finish or when blocked

[![Import Blueprint](https://my.home-assistant.io/badges/blueprint_import.svg)](https://my.home-assistant.io/redirect/blueprint_import/?blueprint_url=https://raw.githubusercontent.com/ArnaudFeld/my-homeassistant/main/blueprints/mova_dreame_raumreinigung_en.yaml)
