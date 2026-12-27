# LocoNet-Pico Servoboard

LocoNet-Modul mit Raspberry Pi Pico für 16 Servos (J12–J27).
KiCad-Projekt, Schaltplan als PDF und Fertigungsdaten liegen in [`loconet-pico/`](loconet-pico/).

![Bestücktes Servoboard im Testaufbau](bilder/servoboard.jpg)

*Bestücktes Board im Testaufbau, noch mit der kleinen Klemme J11 (2,54 mm Raster).*

## LocoNet-Anbindung

- **Empfang:** Transistor-Eingangsstufe statt Spannungsteiler.
  R3 47k / R7 10k an Q3 (BC337) ergeben eine Schaltschwelle von ca. 3,4–4 V
  (logisch „1“ ab 4 V wird sicher erkannt),
  Q4 invertiert zurück (Leitung High = RX High), keine Invertierung in der Firmware nötig.
  Last am Bus ≥ 47 kΩ.
- **Senden:** Q1 (BC557) / Q2 (BC337) ziehen die Leitung über D1 (1N5818) auf Masse.
- **Schutz:** TVS-Diode D3 (P6KE18CA) am LocoNet, nah an J9/J10.
- **RJ12-Buchsen J9/J10:** Pin 1 geht nur zu Pin 1 der anderen Buchse, Pin 6 nur zu Pin 6.
  Pin 1 und Pin 6 sind **nicht** miteinander verbunden.

### Korrektur Pin 1 / Pin 6 (Dezember 2026)

Bis zu dieser Korrektur waren Pin 1 und Pin 6 beider Buchsen miteinander verbunden.
An einem LocoNet-Funkempfänger hat das einen Kurzschluss verursacht (gelbe LED wurde dunkler).
Jetzt läuft Pin 6 auf der Oberseite unter den Buchsen-Pins von J9 nach J10,
Pin 1 auf der Unterseite über den Pins zwischen den Pads von D3 hindurch.

**Schon gefertigte Platinen** lassen sich auf der Oberseite mit drei Schnitten umbauen:

1. Leiterbahn unter J9 zwischen Pin 1 und Pin 6 durchtrennen.
2. Leiterbahn unter J10 zwischen Pin 1 und Pin 6 durchtrennen.
3. Die lange Leiterbahn von J9 Pin 6 nach J10 Pin 1 durchtrennen.

Danach sind Pin 1 und 6 offen. Das Board selbst braucht diese Pins nicht.
Wer sie zwischen den Buchsen durchreichen will, lötet auf der Unterseite
zwei Drähte: J9-1 nach J10-1 und J9-6 nach J10-6.

## Getestet mit

- Zentrale: YaMoRC YD7001
- Rocrail ab Revision 7547

## Stromversorgung

Die Servos brauchen externe 5 V über J11. USB reicht nur zum Testen mit 1–2 Servos.
GND von Pico und externer Quelle verbinden.
