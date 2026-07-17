# gartenpilot

> Letzte Aktualisierung: 2026-07-17
> Siehe auch: [[current-priorities]], [[open-loops]]

## Ziel

Das Hochbeet auf der Terrasse bewässert sich selbst: Ein ESP32 misst die
Bodenfeuchte über kapazitive Sensoren und öffnet bei Bedarf ein Ventil —
Zeitplan und Schwellwerte konfigurierbar, Urlaub ohne Gießdienst möglich.

## Status (Juli 2026)

- **Sensorik:** Prototyp läuft seit Juni stabil, Werte landen alle 10 Minuten auf dem Raspberry-Pi-Home-Server
- **Bekanntes Problem:** ca. 4 % Drift bei praller Mittagssonne — Vergleichsmessung mit Referenztopf läuft (siehe [[2026-07-17]])
- **Bewässerung:** noch nicht gebaut; Ventiltyp-Entscheidung offen (siehe [[open-loops]]), Trägerplatinen bestellt

## Nächste Schritte

1. Vergleichsmessung auswerten, Kalibrier-Offset in die Firmware übernehmen
2. Ventilsteuerung auf dem Breadboard testen, sobald die Trägerplatinen da sind
3. Ventiltyp entscheiden (Magnetventil vs. Pumpe vs. Schwerkraft-Tank)
4. Erster End-to-End-Test: Sensorwert unter Schwelle → Ventil öffnet → Beet wird nass
