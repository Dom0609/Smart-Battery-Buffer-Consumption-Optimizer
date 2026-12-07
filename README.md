# 🔋 Smart Battery Buffer & Consumption Optimizer (v2.2)

Dieses Repository bietet eine stabile Steuerung für **Marstek B2500 / Hame HMJ-2** Speichersysteme in Home Assistant. 

**Vielseitig einsetzbar:** Die Steuerung ist für Hybrid-Systeme (z.B. mit zusätzlichem Deye-Wechselrichter) optimiert, funktioniert aber ebenso hervorragend in Standard-Setups mit nur einem Wechselrichter.

---

### 🛠️ Der Weg zu v2.1 (Learning by Doing)
Dieses Projekt war ein ziemlicher Prozess. Von der ersten MQTT-Steuerung über Versuche mit Zähler-Emulationen bis hin zur jetzigen Version war es ein holpriger Weg mit vielen Korrekturen und Frustmomenten. 

Am Ende stellte sich heraus: Die stabilste Software bringt wenig, wenn das BMS der Hardware nicht sauber kalibriert ist. Die v2.1 kombiniert nun die Hardware-Erkenntnisse (BMS-Fix) mit einer gedämpften Software-Regelung, die auch bei Lastwechseln Ruhe ins System bringt.

---

## 📢 DER "BMS-FIX": Die Hardware-Basis (April 2026) 🛠️
Ein dekalibriertes BMS war bei meinen Tests die Hauptursache für MPPT-Abschaltungen und instabile Regelungen. Bevor die Automation genutzt wird, empfehle ich dringend diesen Kalibrierungsweg:

1. 📈 **Volladen:** Den Akku auf 100% laden.
2. 🔄 **Reset:** Hardware-Reset in der Marstek-App bei 100% SOC auslösen.
3. 📉 **Entladen:** Kontrolliert auf 0% entladen lassen (idealerweise ohne extreme Lastspitzen).
4. 🔌 **Laden:** Ohne Entnahme wieder auf 100% laden lassen.

---

## 🚀 PROJEKT-EVOLUTION
* **v1.0.8** ➔ Erste MQTT-Direktsteuerung.
* **v2.0** ➔ Versuch der Zähler-Emulation via AstraMeter.
* **v2.1** ➔ **"The Precision Update"**: Rückkehr zur Direktsteuerung nach erfolgreichem BMS-Fix. Höchste Stabilität durch Software-Dämpfung.
* **v2.2** ➔ **Automation v1.3** (aktuell im Einsatz): 15-s-Takt, asymmetrische Dämpfung (hoch schnell, runter langsam), Anti-Windup gegen den 40↔800-W-Sägezahn, Netzziel über PV-Leistung statt über den unzuverlässigen Scene-Sensor.

---

## 💡 WARUM v2.2 (v1.3 AUTOMATION)?
* 🎯 **Asymmetrische Dämpfung:** Hochregeln mit Kp 0.7 (max +200 W/Schritt) gegen Netzbezug, Runterregeln mit Kp 0.5 (max -100 W/Schritt). Kein Aufschwingen mehr.
* ⏱️ **Anti-Windup:** Neuer Sollwert erst 20 s nach der letzten Änderung, weil der Marstek Sollwerte träge umsetzt.
* 💤 **85W Deadzone:** Hält das System bei kleinen Schwankungen ruhig und schont die Hardware.
* 🔋 **Flexibilität:** Funktioniert im Verbund mit anderen WR oder als alleinige Haussteuerung.

---

## 🏗️ MEIN SETUP (Beispiel)
* **Speicher:** Marstek B2500 / Hame HMJ-2
* **Solar:** 1680Wp (Massive Überbelegung für starke Performance auch bei Bewölkung)
* **Hybrid-Betrieb:** Parallelbetrieb mit einem Deye (Grundlast) und einem Marstek MI800 (Speicher-WR).
* **Single-Betrieb:** Die Automation funktioniert identisch, wenn nur der MI800 vorhanden ist. In diesem Fall können die Offsets (Tag/Nacht) in der YAML nach Belieben reduziert werden.
* **Messung:** Shelly Pro 3EM am zentralen Netzübergang.

---

## 🤝 MITARBEIT & FEEDBACK
Das System läuft bei mir jetzt hervorragend, aber jedes Hausnetz und jedes Setup ist individuell. 
* Wenn dir Fehler auffallen oder du eine bessere Idee für die Regel-Logik hast: **Immer her damit!**
* Eröffne gerne ein **Issue** oder beteilige dich an den **Discussions**.
* Besonders Optimierungen für Reaktionszeiten oder smartere Offsets sind jederzeit willkommen.

---

## 🛠️ INSTALLATION & SETUP
1. **MQTT:** Local MQTT via Marstek-Support freischalten lassen.
2. **Bridge:** [hm2mqtt](https://github.com/tomquist/hm2mqtt) Add-on installieren.
3. **Automation:** Die Datei `/homeassistant/Marstek_Direct_Control_v1.3.yaml` importieren und Entitäten anpassen (v1.1 bleibt als Referenz im Ordner).
4. **Doku:** Beachte die spezifische [YAML-Dokumentation im Unterordner](/homeassistant/).

---

## ❤️ CREDITS
Ein riesiges Dankeschön geht an **tomquist** für die herausragende Arbeit an `hm2mqtt` und `AstraMeter`. Dieses Projekt baut auf seinem Fundament auf.

**📅 Stand:** 7. Dezember 2026  
**👨‍💻 Entwickler:** Dom0609
