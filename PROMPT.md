# Zone Defense 3D – Master-Prompt

Erstelle ein visuell beeindruckendes, direkt im Browser spielbares **3D „Zone Defense Tower Defense“-Spiel mit Three.js/WebGL** im modernen Militär-RTS-Stil, inspiriert von Empire Earth und Age of Empires: isometrische RTS-Kamera schräg von oben (schwenken, drehen, zoomen), warmes Sonnenlicht, weiche Schatten, Nebel, detailliertes Terrain mit Gras, Sandstrand, animiertem Wasser mit Schaum, Segelschiffen, Stegen, Bäumen, Felsen, Bergen und Wolken. Eine einzige HTML-Datei, Three.js eingebettet, 60 FPS, Web-Audio-Sound-Synthese (mutebar), `localStorage` für Highscores/Fortschritt.

## Zeitalter (Start im Mittelalter)
Fünf Zeitalter mit komplettem Era-Morphing von Grafik, Gebäuden, Türmen, Mauern, Gegnern, Geschossen, Effekten und UI:
1. **Mittelalter:** Steinmauern mit Zinnen, Fachwerk, Bogenschützen, Balliste, Speerwerfer, Katapult, Alchemie- und Langbogen-Turm; Gegner Landsknechte, Ritter, Reiterei, Rammböcke, Belagerungstürme.
2. **Schwarzpulver:** Backstein/Schiefer, Arkebusiere, Kanonen-Turm, Orgelgeschütz, Mörser, Bastion; Musketiere, Galeonen.
3. **Moderne:** Camo, Verbundpanzerung, Gatling, SAM, Laser-Zielerfassung; Fahrzeuge, Panzer, Jets, Bomber, Gunships, Zeppeline.
4. **Near-Future:** Carbon, Rail/Gauss-Spulen, cyan Energie-Arcs, Drohnenschwärme, Mechs, Dropships.
5. **Nano-Zeitalter:** glatte Nano-Legierungen, Hex-Schilde, Nanobot-Auren, Plasma- und Schwarm-Türme, selbstheilende Strukturen, Nano-Trägerschiffe.

## Spielmodi und Karten
1. **Zentral-Verteidigung (360° Zone):** Festung/HQ in der Mitte einer grossen Inselkarte (98×72 Felder), Gegner greifen von allen Seiten an.
2. **Front-Verteidigung:** kompaktere Karte (56×40 Felder), Festung unten am Bildrand, Gegner kommen von oben und landen an der Spawn-Küste. Hinter der Festung steht eine Stadt, die man verteidigt: Stadtmauer mit Tor, Fachwerkhäuser, Kirche mit Uhrturm, Rathaus, Marktplatz mit Brunnen und Ständen, Hauptstrasse mit Bewohnern, Laternen, Felder und Hügel. Die Stadt morphiert mit dem Zeitalter und zahlt laufend Credits. Kein Wasser hinter der Festung, Baufläche fast bis zum unteren Rand.
Startkapital 1250 Credits, zu Beginn steht nur die Festung (plus Start-Vorratslager). Minimap unten links mit Gegnern, Transporten, Festung, Stadt, Vorkommen und Kamera-Blickfeld, Klick springt mit der Kamera dorthin.

## Gegner-Anlieferung passend zum Zeitalter
Gegner erscheinen nicht einfach, sie werden sichtbar angeliefert: Landungsboote im Mittelalter, Galeonen im Schwarzpulver-Zeitalter, Landungsboote plus Transportflugzeuge mit Fallschirmjägern in der Moderne, Dropships in der Near-Future, Nano-Trägerschiffe im Nano-Zeitalter. Zeppeline lassen Truppen ab, Flieger kommen von weit draussen. Lufteinheiten fliegen hoch mit Bodenschatten und ignorieren Mauern.

## Türme, Mauern, HQ und Era-Cap
- 6 Turm-Archetypen: MG/Gatling (Anti-Infanterie), AT-Geschütz (Armor Piercing), Flak (Anti-Air, Splash), Artillerie/Mörser (AoE, Mindestreichweite), Tesla/Schock (Chain/Crowd Control), Scharfschützen/Rail (Long Range, Crit, Durchschlag). Namen und Aussehen pro Zeitalter. Reichweite grosszügig (dreifach gegenüber Standard-TD).
- Jeder Turm sammelt Kill-XP (`level`, `xp`, `xpToNext`, `kills`) und levelt automatisch. Era-Aufstieg nur, wenn das HQ-Zeitalter (`hqEraCap`) es erlaubt, sonst sichtbares CAP-Badge und sofortiger Aufstieg nach HQ-Upgrade.
- Skill-Wahl alle 5 Level (5, 10, 15, …): klickbares Icon, Auswahl aus 3 Skills (Doppellauf, Hohlladung/Armor-Shred, Flak-Splitter, EMP-Überladung, Zielerfassungs-Laser, Nano-Reparatur-Aura), Sterne/Anbauten am Turm.
- Mauern komplett zubauend erlaubt, kein Bauverbot. Zerstörbare Mauern mit HP und Schadenszuständen; ohne freien Weg berechnen Bodeneinheiten den günstigsten Durchbruch, greifen die schwächste Mauer an und strömen durch die Bresche. Mauern morphieren pro Ära (Stein → Stahlbeton → Verbundpanzerung → Energiefeld → selbstheilende Nano-Mauer), Reparatur und Verkauf mit Teil-Refund.
- HQ-Upgrade durch die 5 Zeitalter erhöht HP, Income und Era-Cap; alle bestehenden Türme, Mauern, Festung, Stadt, Gegner und Wirtschaftsgebäude verwandeln sich automatisch mit.

## Gegner-Roster
Infanterie in Trupps, Pioniere mit Mauer-Bonus, Sanitäter, Scharfschützen, Juggernauts/Exosuits, Jeeps, APCs, die Truppen absetzen (auch Überlebende bei Zerstörung), leichte/schwere Panzer, Mörser-Trucks, Spinnen-Mechs/Hover-Tanks, Zeppeline mit Fallschirmjägern, Propeller- und Kampfjets, Bomber in Formation, Gunships, Drohnenschwärme und Nano-Träger. Bosse alle 10 Wellen, zeitalter-spezifisch. Wellen-Vorschau und „Nächste Welle früher rufen“ mit Bonus. Gegner greifen auch Wirtschaftsgebäude an.

## Wirtschaftssystem
- Ressourcen pro Zeitalter: Mittelalter Stein/Holz/Nahrung, Schwarzpulver Stein/Eisen/Nahrung/Pulver, Moderne Metall/Öl/Nahrung/Elektronik, Near-Future Metall/Energie/Uran, Nano Nanomaterial/Energie/Uran/Daten. Credits bleiben als Währung, Startvorrat 120 Stein / 100 Holz / 80 Nahrung.
- Vorkommen als 3D-Objekte auf der Karte (Zentral 25, Front 14): Felsen, Wald, fruchtbare Felder, später Eisenadern, Salpeter, Metall, Ölfelder, Silizium, Energiequellen, Uran, Naniten-Quellen, Datenknoten. Endliche Vorkommen mit Restmenge, Farm/Energie/Daten unerschöpflich.
- Abbaugebäude nur auf passendem Vorkommen platzierbar, passende Vorkommen leuchten grün, Vorschau mit Ertrag pro Sekunde: Steinbruch, Holzfällerlager, Bauernhof, Eisenmine, Pulvermühle, Metallmine, Ölbohrturm, Silizium-Mine, Uranmine, Kraftwerk, Nanofabrik, Datenzentrum.
- Sichtbarer Abbau: Arbeiter hacken, sägen und ernten animiert, später Bohrer, Pumpjack und Arbeitsdrohnen; Partikel fliegen, der Ressourcen-Stapel am Gebäude wächst.
- Transport zum Vorratslager: Karren im Mittelalter, später Wagen, LKW, Hover-Transporter und Transportdrohnen fahren sichtbar per Wegfindung (weichen Mauern aus, Warnung wenn zugebaut) zum Vorratslager, laden ab, erst dann zählen die Ressourcen. Start-Lager bei der Festung, weitere platzierbar, letztes Lager nicht verkaufbar.
- Kosten: Mauern und Türme teilweise in Ressourcen, HQ-Upgrade als Ressourcen-Mix (z. B. 900 Credits + 150 Stein + 100 Holz + 80 Nahrung); Fehlendes kann teurer mit Credits ausgeglichen werden, kein Soft-Lock. Nahrung über 10 Vorrat gibt +35 % Einkommen für Festung und Stadt. Vorräte werden beim Zeitalterwechsel umgewandelt (z. B. Holz→Eisen).
- Bau-Leiste mit Tabs ⚔ Verteidigung / ⛏ Wirtschaft, Ressourcenleiste oben mit Icons, Bestand und Ertrag.

## UX, HUD und Steuerung
Schlankes Military-HUD: Modus-Badge, Welle plus Vorschau, Credits und Ressourcen, HQ-HP, Era-Status, Speed 1×/2×/3×, Pause, Audio-Toggle, Turm-/Gebäude-Inspektor (Kills, XP-Balken, Era-Lock, Skills, Restmenge). Hotkeys: 1–6 Türme, W Mauer, R Reparieren, X Verkaufen, B Bau-Tab, 7–0 Abbaugebäude, L Vorratslager, Space Pause. Kamera schwenken, drehen (Rechtsziehen/Q/E/Buttons), zoomen (Mausrad/Pinch). Rauch, Feuer, Explosionen, Mündungsfeuer, Tracer, Krater und Trümmer, die verblassen. Balancing-Werte gesammelt in Daten-Tabellen am Skript-Anfang.
