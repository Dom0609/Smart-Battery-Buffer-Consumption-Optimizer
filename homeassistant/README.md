# 📑 YAML-Dokumentation: Marstek_Direct_Control_v1.3

Diese Automation ist das Herzstück der v2.2-Steuerung und läuft bei mir so seit Juli 2026. Sie regelt den Marstek-Ausgang gedämpft auf ein Netzziel, damit Netzbezug und PV-Einspeisung zusammenpassen.
Die Vorgängerversion `Marstek_Direct_Control_v1.1.yaml` liegt weiter im Ordner.

---

## 🔧 Benötigte Helfer (Voraussetzung)

*Einstellungen → Geräte & Dienste → Helfer → Helfer erstellen → Schalter*:

| Entität | Name | Funktion |
| :--- | :--- | :--- |
| `input_boolean.marstek_hand_modus` | Marstek Hand-Modus | **AN:** Pausiert die Automatik, Ausgang wird einmalig auf 40 W gesetzt. |
| `input_boolean.marstek_entlade_freigabe` | Marstek Entladefreigabe | Wird von der Logik über den SoC gesteuert (Hysterese). |

---

## 🛠️ Konfigurations-Bereich (User-Variables)

| Variable | Funktion |
| :--- | :--- |
| `regler_id` | Marstek-Output (`number...time_period_1_output_value`). |
| `soc_sensor` | Ladestand des Speichers in %. |
| `modus_select` | Lademodus-Auswahl des Marstek. |
| `freigabe_id` / `hand_id` | Die beiden Helfer von oben. |
| `netz_sensor` | Netzleistung am Übergabepunkt (z. B. Shelly Pro 3EM), positiv = Bezug. |
| `pv_leistung_sensor` | PV-Leistung, an der Tag/Nacht erkannt wird (bei mir der Shelly am Deye). |

---

## 🧠 Funktionsweise der v1.3 Logik

### 1. Asymmetrische P-Regelung
* **Hoch (Netzbezug):** `Schritt = Fehler × 0.7`, maximal **+200 W** pro Schritt. Bezug wird schnell abgebaut.
* **Runter (Einspeisung):** `Schritt = Fehler × 0.5`, maximal **-100 W** pro Schritt. Kurze Lastspitzen (Wasserkocher aus) ziehen den Speicher nicht sofort nach unten.

### 2. Anti-Windup (20 s)
Der Marstek setzt neue Sollwerte mit Verzögerung um. Die Automation schreibt deshalb frühestens **20 s nach der letzten Sollwertänderung** erneut und nur, wenn sich der gerundete Wert wirklich ändert. Das beseitigt den 40↔800-W-Sägezahn der Vorgänger.

### 3. Deadzone 85 W
Abweichungen unter **85 W** werden ignoriert.

### 4. Netzziel über PV-Leistung
Der Scene-Sensor des Geräts (Day/Night) hat sich als unzuverlässig erwiesen. Stattdessen:
* **PV ≥ 200 W:** Ziel **-100 W** (leichte Einspeisung, Platz für den parallelen Deye).
* **PV < 200 W:** Ziel **+40 W** (minimaler Bezug, keine unnötigen Zyklen).

### 5. Stellbereich
40 bis 800 W, gerundet auf 10 W.

---

## ⏱️ Zeitsteuerung & Intervall
Trigger alle **15 Sekunden** (v1.1: 3 s). Zusammen mit Anti-Windup und Dämpfung reicht das für den Alltag und entlastet MQTT und Gerät.

## ⚠️ Sicherheit: SoC-Hysterese
* **Stopp:** SoC < 11 %
* **Start:** erst wieder ab SoC > 20 %

---

**Hinweis:** Optimiert für die Firmware-Stände 2026 und ein per Hardware-Reset kalibriertes BMS (siehe Haupt-README).
