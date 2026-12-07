# 📑 YAML-Dokumentation: Marstek_Direct_Control_v1.3

Aktuelle Version: **`Marstek_Direct_Control_v1.3.yaml`** (Alias „Marstek v1.3 - 800W Setup“, Stand 02.07.2026, läuft so im Produktivsystem).
Die Vorgängerversion `Marstek_Direct_Control_v1.1.yaml` ist weiter unten dokumentiert.

## 🔄 Was ist neu in v1.3 (gegenüber v1.1)?

| Punkt | v1.1 | v1.3 |
| :--- | :--- | :--- |
| Trigger | alle 3 s | alle **15 s** |
| Dämpfung | symmetrisch Kp 0.7 | **asymmetrisch**: hoch Kp 0.7 (max +200 W), runter Kp 0.5 (max −100 W) |
| Schrittlimit | 200 W grob / 40 W fein | +200 W / −100 W |
| Totzone | 80 W | **85 W** |
| Zielwert | Scene-Sensor (Night/Dusk → +40 W, sonst −100 W) | **PV-Leistung Zweit-WR** (`pv_leistung_sensor`): < 200 W → +40 W, sonst −100 W |
| Anti-Windup | – | neuer Sollwert frühestens **20 s** nach letzter Änderung (`last_changed`) |
| Schreiben | bei jedem Schritt | nur wenn sich der geclampte Wert ändert |
| Drossel-Zweig | 40 W, wenn Regler > 40 W | 40 W, wenn Regler ≠ 40 W (einmalig) |
| SOC-Hysterese | aus < 15 %, ein > 20 % | aus **< 11 %**, ein > 20 % |

### 🛠️ Anpassen (v1.3)

Alle Entitäten stehen nur im Block `variables` ganz oben. Dort ändern genügt, der Rest der Automation nutzt nur diese Variablen. Einzige Ausnahme ist der Handschalter im Trigger (`input_boolean.marstek_hand_modus`), der muss zu `hand_id` passen.

| Variable | Funktion |
| :--- | :--- |
| `regler_id` | Marstek-Output (`number...time_period_1_output_value`). |
| `soc_sensor` | Ladestand des Speichers in %. |
| `modus_select` | Lademodus-Auswahl des Marstek. |
| `freigabe_id` | Helfer `marstek_entlade_freigabe`. |
| `hand_id` | Helfer `marstek_hand_modus`. |
| `netz_sensor` | Netzleistung am Übergabepunkt (z. B. Shelly Pro 3EM, Summe L1–L3, + = Bezug). |
| `pv_leistung_sensor` | PV-Leistung des zweiten Wechselrichters in W (z. B. Deye). Ohne Zweit-WR die PV-Eingangsleistung des Speichers eintragen. |

Der Scene-Sensor wird in v1.3 nicht mehr gebraucht.

---

# Vorgänger: Marstek_Direct_Control_v1.1

Diese Automation war das Herzstück der v2.1-Steuerung (die Helfer gelten unverändert auch für v1.3). Sie nutzt einen gedämpften Regelalgorithmus, um Netzbezug und PV-Einspeisung in Einklang zu bringen.

---

## 🔧 Benötigte Helfer (Voraussetzung)

Bevor die Automation importiert wird, müssen folgende **Helfer** in Home Assistant angelegt werden (*Einstellungen -> Geräte & Dienste -> Helfer -> Helfer erstellen -> Schalter*):

| Entität | Name | Funktion |
| :--- | :--- | :--- |
| `input_boolean.marstek_hand_modus` | Marstek Hand-Modus | **AN:** Pausiert die Automatik (für Wartung/Handbetrieb). |
| `input_boolean.marstek_entlade_freigabe` | Marstek Entladefreigabe | Wird von der Logik via SOC gesteuert (Hysterese). |

---

## 🛠️ Konfigurations-Bereich (User-Variables)

In der YAML-Datei müssen im Block `variables` die folgenden Entitäten an dein System angepasst werden:

| Variable | Funktion |
| :--- | :--- |
| `regler_id` | Die Entität für den Marstek-Output (`number...output_value`). |
| `soc_sensor` | Der aktuelle Ladestand des Speichers in %. |
| `scene_sensor` | Erkennt Tageszeit/Lichtstatus (für Zielwert-Offset). |
| `netz_sensor` | Die Datenquelle deines Stromzählers (z.B. Shelly 3EM). |
| `freigabe_id` | Verweist auf den oben erstellten Helfer `marstek_entlade_freigabe`. |

---

## 🧠 Funktionsweise der v1.1 Logik

### 1. P-Regelung mit Dämpfungsfaktor (0.7)
Statt den Speicher sofort auf den vollen Korrekturwert zu zwingen, rechnet die Automation:
`raw_step = Fehler * 0.7`
* **Vorteil:** Das System nähert sich dem Zielwert sanft an. Dies verhindert das gefürchtete "Überschießen" und Pendeln der Regelung bei schnellen Lastwechseln (z.B. wenn der Wasserkocher ausschaltet).

### 2. Die 80W Deadzone (Totzone)
Um die Hardware und das WLAN-Modul des Marstek zu schonen, greift die Regelung erst ein, wenn die Abweichung vom Zielwert mehr als **80 Watt** beträgt. 
* **Ergebnis:** Kleine Schwankungen werden ignoriert, was für eine extrem ruhige Kurve im Dashboard sorgt.

### 3. Dynamische Korrektur-Limits
Die Automation passt ihre Korrekturgeschwindigkeit automatisch an die Last an:
* **Grob-Modus:** Bei Fehlern > 200W darf der Marstek mit bis zu **200W pro Schritt** regeln.
* **Fein-Modus:** Bei kleinen Abweichungen korrigiert er in vorsichtigen **40W-Schritten**.

### 4. Strategische Offsets (Hybrid-Optimierung)
* **Tag-Modus (-100W):** Zielwert ist eine leichte Einspeisung. Dies schafft "Platz" für parallel arbeitende Wechselrichter (z.B. **Deye**), damit deren Energie priorisiert genutzt wird.
* **Nacht-Modus (40W):** Ein minimaler Netzbezug wird toleriert, um unnötige Zyklen bei Kleinstverbrauchern zu vermeiden.

---

## ⏱️ Zeitsteuerung & Intervall
Die Automation triggert fest alle **3 Sekunden**. In Kombination mit dem Dämpfungsfaktor ergibt das eine Reaktionszeit, die schnell genug für den Alltag ist, aber träge genug, um die Hardware und den MQTT-Bus nicht zu überlasten.

## ⚠️ Sicherheit: SOC-Hysterese
Die Entladefreigabe schützt den Akku vor schnellen Ein-/Ausschaltzyklen an der Kapazitätsgrenze:
* **Stopp:** Wenn SOC < 15% (Schutz vor Tiefentladung).
* **Start:** Erst wieder ab SOC > 20% (Hysterese-Puffer).

---

**Hinweis:** Diese Automation wurde für die Firmware-Stände von April 2026 optimiert und setzt ein via Hardware-Reset kalibriertes BMS voraus.
