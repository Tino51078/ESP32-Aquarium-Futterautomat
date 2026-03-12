# DIY ESP32 Aquarium Futterautomat

Ein Open-Source Hardwareprojekt für einen automatischen Aquarium-Futterautomaten mit ESP32 und Schrittmotor.

Das Projekt umfasst:

* 3D-Druckteile
* Elektronik-Schaltplan
* vollständige Bauanleitung
* Hardwareliste

Die Firmware ist in zwei Varianten verfügbar.

---

# Funktionen

* automatische Nullpunktbestimmung
* Anti-Jam Mechanismus
* zwei Futterkammern
* Zeitsteuerung über Internetzeit (NTP)
* manuelle Fütterung über Taster
* Debug-Ausgabe im Serial Monitor

Optional:

* Alexa Sprachsteuerung
* Steuerung über SinricPro

---

# Firmware Versionen

## Version ohne Alexa

Preis: **5 €**

Funktionen:

* automatische Fütterung
* zwei Futterkammern
* Internetzeit Synchronisation
* Anti-Jam Mechanismus
* manuelle Fütterung per Taster

---

## Version mit Alexa

Preis: **7,50 €**

Zusätzliche Funktionen:

* Alexa Sprachsteuerung
* Steuerung über SinricPro

Beispiel Sprachbefehle:

Alexa, Kammer 1
Alexa, Kammer 2
Alexa, Fische füttern

---

# Hardware

## Elektronik

| Bauteil                              | Menge   |
| ------------------------------------ | ------- |
| ESP32 Dev Module                     | 1       |
| NEMA17 Schrittmotor                  | 1       |
| A4988 Stepper Driver                 | 1       |
| A4988 Breakout Board / Shield        | 1       |
| DC-DC Step-Down Converter (12V → 5V) | 1       |
| Endschalter                          | 1       |
| Mikrotaster                          | 1       |
| 12V Netzteil                         | 1       |
| DC Hohlbuchse                        | 1       |
| Dupont Kabel                         | mehrere |

---

# Pinbelegung

STEP → GPIO 14
DIR → GPIO 15
ENABLE → GPIO 2
BUTTON → GPIO 13
ENDSTOP → GPIO 16

---

# 3D-Druck

Alle STL-Dateien befinden sich im Ordner:

hardware/stl

Empfohlene Druckeinstellungen:

Layerhöhe: 0.2 mm
Infill: 20 %
Material: PLA oder PETG

---

# Bauanleitung

Die vollständige Aufbauanleitung befindet sich hier:

documentation/bauanleitung.pdf

Die Bauanleitung gilt für beide Firmware-Versionen.

---

# Schaltplan

Der Schaltplan befindet sich im Ordner:

hardware/electronics

---

# Sicherheit

Dieses Projekt arbeitet mit 12V Gleichspannung.

Der Aufbau erfolgt auf eigene Verantwortung.

---

# Lizenz

## Firmware

Die Hardware dieses Projekts ist Open Source.

Die Firmware ist separat erhältlich.

Firmware ohne Alexa – 5 €  
Firmware mit Alexa – 7,50 €

Wenn du das Projekt unterstützen und die Firmware erhalten möchtest, kannst du sie hier herunterladen:

Firmware ohne Alexa:  
https://ko-fi.com/s/c7901c2d55

Firmware mit Alexa:  
https://ko-fi.com/s/a59a90cb2d

The hardware of this project is open source.

The firmware is available separately.

Firmware without Alexa – 5 €  
Firmware with Alexa – 7.50 €

Support the project and receive the firmware here:

LINK_ZU_KOFI

Firmware without Alexa – https://ko-fi.com/s/c7901c2d55  
Firmware with Alexa – https://ko-fi.com/s/a59a90cb2d

---

# Projektstatus

Version 1.0

---

# Autor

DIY Projekt
