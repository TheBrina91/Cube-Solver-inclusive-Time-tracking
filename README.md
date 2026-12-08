# Cube Solver inclusive Time tracking

Timer für Zauberwürfel mit Mischalgorithmus, Zeiten-Speicher und Lösungsanleitungen.

**Live ausprobieren:** https://thebrina91.github.io/Cube-Solver-inclusive-Time-tracking/

## Warum ich das gebaut habe
Ich löse selbst Zauberwürfel. Alle Würfel in diesem Projekt besitze ich auch. Ich wollte einen eigenen Timer, mit dem ich meine Zeiten trainiere und neue Würfel lösen lerne.

## Ziel und Ergebnis
Eine App, die Timer, Mischen und Anleitungen an einem Ort bündelt. Ergebnis: eine Web-App, die im Browser und offline als Handy-App läuft, plus eine Desktop-Version in Python.

## Was drin ist
- **Timer** für 11 Würfel: 2x2, 3x3, 3x3 Mirror, 4x4, Pyraminx, Skewb, Megaminx, Gear 3x3, Gear Zylinder, Gear Ball, Gear Pyraminx
- **Mischalgorithmus** passend zu jedem Würfel
- **Statistik:** letzte 5 Zeiten, beste 10, Ao5 (Schnitt aus 5) und bestes Ao5, Reset mit Auswahl
- **Lösungswege** (Anfänger, CFOP, Roux, 4x4-Parität, Gear-Würfel) mit 3D-Animation
- **3D-Ansicht** des gewählten Würfels

## Als App aufs Handy (offline)
1. Webseite in Chrome auf dem Android-Handy öffnen.
2. Menü (⋮) → „App installieren“ oder „Zum Startbildschirm hinzufügen“.
3. Die App startet danach wie eine normale App, auch ohne Internet.

## Desktop-App (optional)
1. `pip install customtkinter`
2. `python main.py` (Zeiten landen in `times.db`)

## Technik
- `index.html`: Web-App mit HTML, CSS und JavaScript, als installierbare App (PWA)
- `main.py`: Desktop-App mit Python, CustomTkinter und SQLite

## Mitwirkende
- Sabrina Preuß (@TheBrina91): Idee, fachliche Anforderungen, Umsetzung

## Lizenz
© 2026 Sabrina Preuß. Alle Rechte vorbehalten. Ansehen und Testen sind erlaubt, alles andere nur mit meiner Zustimmung. Details in der Datei [LICENSE](LICENSE).
