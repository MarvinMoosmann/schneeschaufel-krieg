# Schneeschaufel-Krieg

Browser-Spiel für 2: Zwei Nachbarn räumen um die Wette Schnee. Wer genug Schnee aufs Nachbardach wirft, löst eine Dachlawine aus. Wer zuerst seine Einfahrt frei hat, fährt mit dem Auto los.

**Stand:** Prototyp 0.7. Live: https://marvinmoosmann.github.io/schneeschaufel-krieg/ Eine einzige Datei (`index.html`), keine Abhängigkeiten, einfach im Browser öffnen.

## Steuerung
| | Rot (links) | Blau (rechts) |
|---|---|---|
| Gehen | A / D | ← / → |
| Ausholen & werfen | W halten, loslassen | ↑ halten, loslassen |
| Eigenes Dach abklopfen (am Haus) | S halten | ↓ halten |
| Geschenk einsetzen | E | Enter |

`R` startet die Runde neu. Spielmodi: 2 Spieler an einer Tastatur, gegen Bot oder **online über Link**. Rundenzeit wählbar (1/2/3/5 min).

## Karriere (Einzelspieler)
- 24 Level auf 6 Karten: Vorstadt (1–4), Reihenhaus (5–8), Bauernhof (9–12), Bergdorf (13–16), Berghütte (17–20), Polarnacht (21–24)
- Karten werden breiter (1280 → 1920 px Welt), schneien stärker und haben empfindlichere Dächer
- Der Bot wird pro Level genauer, schneller, nutzt Geschenke öfter und zielt mehr aufs Dach (`diff(L)`)
- **Twists** ab Level 3 (Liste `TW_L` in `index.html`), teils kombiniert:

| Twist | Wirkung |
|---|---|
| Geschenkeregen | dreimal so viele Geschenke |
| Eiliger Termin | 75 s, Auto **muss** raus, sonst verloren |
| Schneepflug | fährt alle ~20 s durch und schiebt Schnee in beide Einfahrten |
| Glatteis | Figuren rutschen nach |
| Lawinengefahr | Dächer halten nur 60 % |
| Nachbar mit Fräse | Bot bekommt alle 16 s die Fräse |
| Starker Wind | Wind lenkt Würfe ab, Pfeil oben zeigt Richtung und Stärke |
| Ohne Geschenke | nichts im Schnee |
| Stromausfall | alles dunkel, nur Stirnlampen und Fenster leuchten |
| Föhnsturm | Föhn/Schneesturm alle ~10 s |
| Boss (Level 24) | maximal starker Bot, Fräse alle 11 s |

- Fortschritt bleibt im Browser gespeichert (localStorage `ssk-unl`)
- Verloren? „Nochmal“, **Video ansehen → Level überspringen** oder **Video → Nochmal mit 2 Geschenken**
- Vor jedem 2. Level eine kurze Werbepause (midgame)

## Werbung
- `Ads` nutzt das CrazyGames-SDK v3, wenn `window.CrazyGames.SDK` existiert: `requestAd('rewarded'|'midgame')`, `gameplayStart/Stop`, Ton aus während der Werbung.
- Ohne SDK läuft ein Platzhalter (5 s Video bzw. 2 s Pause), damit man den Ablauf testen kann.
- **Vor dem Einreichen:** SDK-Script von CrazyGames einbinden und Ablauf mit deren QA-Tool prüfen (Doku: docs.crazygames.com).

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
4. ~~Karriere mit Leveln, Karten, Werbe-Schnittstelle~~ erledigt (0.6), ~~24 Level + Twists~~ erledigt (0.7)
5. Balance der 24 Level mit echten Spielern testen
6. CrazyGames-SDK einbinden und einreichen
