# Schneeschaufel-Krieg

Browser-Spiel für 2: Zwei Nachbarn räumen um die Wette Schnee. Wer genug Schnee aufs Nachbardach wirft, löst eine Dachlawine aus. Wer zuerst seine Einfahrt frei hat, fährt mit dem Auto los.

**Stand:** Prototyp 0.4. Eine einzige Datei (`index.html`), keine Abhängigkeiten, einfach im Browser öffnen.

## Steuerung
| | Rot (links) | Blau (rechts) |
|---|---|---|
| Gehen | A / D | ← / → |
| Ausholen & werfen | W halten, loslassen | ↑ halten, loslassen |
| Eigenes Dach abklopfen (am Haus) | S halten | ↓ halten |
| Geschenk einsetzen | E | Enter |

`R` startet die Runde neu. Spielmodi: 2 Spieler an einer Tastatur oder gegen Bot. Rundenzeit wählbar (1/2/3/5 min).

## Regeln
- 85 % der Einfahrt frei → Sieg. Ist die Zeit um, gewinnt, wer weniger Schnee hat.
- Dach bei 100 % → Lawine in die eigene Einfahrt.
- Gelbe Kisten im Schnee: ausgraben, bis zu 2 im Rucksack, Einsatz der Reihe nach.
  - Streusalz (Einfahrt taut) · Schneefräse (6 s Turbo) · Riesenball (nächster Wurf doppelt) · Gartenzwerg (fliegt aufs Nachbardach, +25 %) · Alte Socke (nichts)
  - Kaputte Schaufel wirkt sofort: 4 s Pause
- Zufalls-Events: Föhn (alles taut), Schneesturm (alles schneit zu)

## Technik
Vanilla JS + Canvas, logische Auflösung 1280×640. Schnee als Höhenprofil in 4-px-Spalten (wie bei Worms), Physik mit festem Zeitschritt 1/120 s.

## Nächste Schritte
1. ~~0.4: Geschenke erklären sich selbst~~ erledigt (Symbole, Dampf bei Salz/Föhn, Schneespritzer bei Fräse, Hinweis beim ersten Fund)
2. Test mit 3–5 Leuten ohne Erklärung
3. Danach: Bot verbessern, Online 1 gegen 1 per Link, CrazyGames
