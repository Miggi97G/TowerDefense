# Sci-Fi Tower Defense – Bau-Prompt

Baue ein komplettes Sci-Fi Tower Defense Spiel für den Browser als eine einzige HTML-Datei mit CSS und JavaScript, ohne externe Bibliotheken. Cleanes, helles Design mit klaren Farben und moderner UI. Das Spiel muss sofort spielbar sein, flüssig laufen und auf Desktop und Handy funktionieren.

## Spielfeld und Karte
- Rasterbasiertes Spielfeld, Gegner laufen auf einem festen Weg spiralförmig von aussen zur Mitte, wo die Basis steht.
- Türme können nur auf freien Feldern neben dem Weg gebaut werden, nicht auf dem Weg.
- Startkarte: Spirale zur Mitte. Weitere Karten sind über das Spieler-Level freischaltbar: andere Wegformen, engere Kurven, zwei Eingänge, Engpass in der Mitte. Schwerere Karten geben mehr XP und Gold.
- Kartenwahl vor Spielstart, gesperrte Karten zeigen die benötigte Spieler-Stufe.

## Türme (5 Typen)
1. Blaster: schnell, wenig Schaden, günstig.
2. Railgun: langsam, sehr hoher Schaden, durchschlägt Gegner in einer Linie.
3. Tesla: Kettenblitz, springt auf mehrere Gegner über.
4. Frost: verlangsamt Gegner, wenig Schaden, Support.
5. Raketen: Flächenschaden, gut gegen Gruppen, langsam.

## Turm-Level und Upgrades
- Jeder Turm sammelt XP durch Kills und levelt automatisch. Pro Level mehr Schaden und Reichweite. Level und Kill-Zähler am Turm anzeigen.
- Zusätzlich Upgrade-Pfade mit Gold: Bei Stufe 2 und 3 wählt der Spieler einen von zwei Pfaden, zum Beispiel Blaster: Doppellauf für Feuerrate oder Plasmamunition für Schaden. Jeder Turmtyp hat eigene Pfade.
- Turm anklicken zeigt: Level, Kills, Schaden, Reichweite, Upgrade-Optionen mit Kosten und Verkaufspreis.
- Reichweite beim Bauen und beim Auswählen anzeigen.

## Gegner und Wellen
- Endlos-Modus, jede Welle wird stärker: mehr Leben, mehr Gegner, neue Typen.
- Gegnertypen: normale Drohnen, schnelle Läufer, gepanzerte Panzer, Schwärme.
- Jede 10. Welle ein grosser Boss mit sehr viel Leben und Spezialfähigkeit, zum Beispiel Schild oder er spawnt kleine Gegner. Boss gibt eine fette Gold- und XP-Belohnung und kostet bei Durchbruch mehrere Leben.
- Anzeige: aktuelle Welle und in wie vielen Wellen der nächste Boss kommt.

## Wirtschaft
- Gold für jeden Kill.
- Zinsen auf gespartes Gold nach jeder Welle, zum Beispiel 5 Prozent.
- Leben verlieren, wenn Gegner die Basis erreichen. Bei 0 Leben ist der Run vorbei.

## Spieler-Level und Freischaltungen
- Der Spieler sammelt XP durch Kills und überstandene Wellen und steigt im Level auf.
- Levelaufstieg schaltet frei: neue Turm-Upgrades und Upgrade-Pfade, neue Karten, stärkere Held-Fähigkeiten.
- Fortschritt wird im Browser gespeichert (localStorage): Spieler-Level, XP, freigeschaltete Karten und Upgrades bleiben erhalten, auch wenn die Seite geschlossen wird.

## Held: Terminator-Einheit
- Ein auswählbarer Held auf dem Schlachtfeld, der automatisch kämpft und seine Fähigkeiten automatisch einsetzt. Der Spieler muss ihn nicht steuern.
- Der Held profitiert vom Spieler-Level: mehr Schaden, mehr Leben, stärkere Fähigkeiten.
- Fähigkeiten mit Cooldown, automatisch ausgelöst: Orbitaler Schlag (grosser Flächenschaden), EMP (alle Gegner kurz betäuben), Overdrive (Türme in der Nähe feuern schneller).
- Stirbt der Held, respawnt er nach einer Zeit an der Basis.
- Vor Spielstart Held auswählen, später weitere Helden über Spieler-Level freischaltbar.

## Steuerung und UI
- Turm aus einer Leiste auswählen, auf freies Feld klicken zum Bauen. Kosten und Werte anzeigen, nicht leistbare Türme ausgegraut.
- Buttons: Welle starten, Pause, doppelte Geschwindigkeit, Neustart.
- Anzeige: Gold, Leben, Welle, Spieler-Level und XP-Balken, nächster Boss.
- Game-Over-Bildschirm mit erreichter Welle, gesammelter XP und Button für neuen Run.
- Effekte: Projektile, Treffer, Explosionen, Frost- und Blitz-Effekte, Boss-Warnung vor Boss-Wellen.
- Kein Sound nötig, aber stumme Effekte sauber animieren.

## Technik
- Eine einzige HTML-Datei, Canvas oder DOM, sauberer und kommentierter Code.
- Spielstand und Fortschritt in localStorage speichern und beim Laden wiederherstellen.
- Responsive: Spielfeld und UI passen sich an Bildschirmgrösse an, Touch-Bedienung auf dem Handy.
