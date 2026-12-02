# Schneeschaufel-Krieg

Browser-Spiel für 2: Zwei Nachbarn räumen um die Wette Schnee. Wer genug Schnee aufs Nachbardach wirft, löst eine Dachlawine aus. Wer zuerst seine Einfahrt frei hat, fährt mit dem Auto los.

**Stand:** Prototyp 0.5. Eine einzige Datei (`index.html`), keine Abhängigkeiten, einfach im Browser öffnen.

## Steuerung
| | Rot (links) | Blau (rechts) |
|---|---|---|
| Gehen | A / D | ← / → |
| Ausholen & werfen | W halten, loslassen | ↑ halten, loslassen |
| Eigenes Dach abklopfen (am Haus) | S halten | ↓ halten |
| Geschenk einsetzen | E | Enter |

`R` startet die Runde neu. Spielmodi: 2 Spieler an einer Tastatur, gegen Bot oder **online über Link**. Rundenzeit wählbar (1/2/3/5 min).

## Regeln
- 85 % der Einfahrt frei → Sieg. Ist die Zeit um, gewinnt, wer weniger Schnee hat.
- Dach bei 100 % → Lawine in die eigene Einfahrt.
- Gelbe Kisten im Schnee: ausgraben, bis zu 2 im Rucksack, Einsatz der Reihe nach.
  - Streusalz (Einfahrt taut) · Schneefräse (6 s Turbo) · Riesenball (nächster Wurf doppelt) · Gartenzwerg (fliegt aufs Nachbardach, +25 %) · Alte Socke (nichts)
  - Kaputte Schaufel wirkt sofort: 4 s Pause
- Zufalls-Events: Föhn (alles taut), Schneesturm (alles schneit zu)

## Online-Modus
- „Online · Link teilen“ erstellt einen Raum und zeigt einen Link (`…/#ssk-xxxxxx`). Wer ihn öffnet, ist automatisch verbunden.
- Rot = Host: rechnet das ganze Spiel. Blau = Gast: schickt nur Tasten, bekommt 30× pro Sekunde den Spielstand.
- Online steuert jeder mit WASD **oder** Pfeiltasten, Geschenk mit E oder Enter.
- Verbindung direkt Browser zu Browser (WebRTC über PeerJS, Vermittlung über den kostenlosen PeerJS-Server). Kein eigener Server nötig.
- Grenzen: In manchen Firmen-/Uni-Netzen klappt WebRTC ohne TURN-Server nicht. Ist der Tab von Rot im Hintergrund, pausiert das Spiel für beide.
- Funktioniert nur auf einer echten Webseite (z. B. GitHub Pages), nicht in der Claude-Artifact-Vorschau.

## Technik
Vanilla JS + Canvas, logische Auflösung 1280×640. Schnee als Höhenprofil in 4-px-Spalten (wie bei Worms), Physik mit festem Zeitschritt 1/120 s.

## Nächste Schritte
1. ~~0.4: Geschenke erklären sich selbst~~ erledigt (Symbole, Dampf bei Salz/Föhn, Schneespritzer bei Fräse, Hinweis beim ersten Fund)
2. Test mit 3–5 Leuten ohne Erklärung
3. ~~Online 1 gegen 1 per Link~~ erledigt (0.5)
4. Danach: Bot verbessern, CrazyGames
