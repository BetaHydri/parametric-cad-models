# Sliding Door Stopper – weicher TPU-Stopper für die Schiebetür eines Kastenwagens, in jeder Größe

[← Alle Modelle](../../README.de.md)

🌐 [English](README.md) | **Deutsch**

Ein flexibler Stopper mit Rampen und einem Loch für die untere Führungsschiene der Schiebetür eines Kastenwagens. Die Türrolle fährt eine Rampe hinauf, über die ebene Fläche, die zweite Rampe hinunter und **bleibt im Loch in der Mitte stehen**. Um wieder herauszurollen, muss sie erneut eine Rampe hinauf, die Tür **rollt am Hang nicht mehr von selbst auf oder zu**. Drucke ihn in **TPU (Shore 90A - 95A)**, klebe ihn auf die Schiene und stelle Länge, Breite, Höhe, Loch und Rampen im Customizer ein.

[![MakerWorld](https://img.shields.io/badge/MakerWorld-Modell-00AE42)](https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-parametrisch-yellow)
![Bambu Lab](https://img.shields.io/badge/Bambu%20Lab-P2S-green)
![Druckdateien](https://img.shields.io/badge/Druckdateien-nur%20MakerWorld-blue)

> **Das Modell mit allen Druckprofilen gibt es ausschließlich auf MakerWorld:**
> 👉 [MakerWorld-Link: https://makerworld.com/en/models/3682602-van-sliding-door-stopper](https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141)
>
> ![Sliding Door Stopper: drei Stopper in verschiedenen Größen](images/01_hero.jpg)

## Inhaltsverzeichnis

- [Highlights](#highlights)
- [Parametrische Optionen](#parametrische-optionen)
- [Druckprofile](#druckprofile)
- [So findest du deine Größe](#so-findest-du-deine-größe)
- [Montage](#montage)
- [Lizenz](#lizenz)

## Highlights

- **Die Tür bleibt, wo du sie abstellst.** Die Rolle fällt zwischen zwei Rampen in das Loch. Bergauf und bergab braucht die Tür einen Schubs, um den Stopper zu verlassen.
- **Rampen in beide Richtungen.** Die beiden Enden sind Rampen, und auch das Loch hat auf beiden Seiten Rampen, die Rolle gleitet weich hinein und heraus.
- **Zwei schmale Stege halten alles zusammen.** Ein Teil: zwei Stege an den Längskanten verbinden die beiden Rampenhälften, die Rolle läuft im offenen Loch dazwischen.
- **Weich und flach.** Die Rampen beginnen fast auf dem Druckbett und steigen gleichmäßig an, am Rampenanfang gibt es keinen Rand. Ein dünner Flansch folgt der Schiene.
- **Passt zu deinem Fahrzeug.** Länge, Breite, Höhe, Loch, Rampen und Stege sind Parameter.
- **Ohne Stützen, klein und schnell.** Das Teil liegt flach auf der Platte: etwa 4 g Filament und unter 25 Minuten.

![Hochformat mit den drei Stoppern](images/02_hero-hochformat.jpg)

## Parametrische Optionen

| Bereich | Parameter | Wirkung |
|---|---|---|
| Größe | `length`, `width` | Länge entlang der Schiene (30 - 100 mm, Standard 60) und Breite quer dazu (15 - 50 mm, Standard 25). Ein längerer Stopper hat sanftere Rampen. |
| Größe | `height` | Gesamthöhe inklusive Flansch, 3,5 - 12 mm. **3,5 - 4,5 mm werden empfohlen**, weil das doppelseitige Klebeband etwa 1 mm aufträgt. Standard 4,5 mm. |
| Loch für die Rolle | `hole_length` | Länge des Lochs entlang der Schiene am Boden, 6 - 30 mm (Standard 12). |
| Loch für die Rolle | `web_width` | Breite jedes der beiden Stege an den Längskanten, 3 - 8 mm (höchstens 5 mm wie das Original). Das Loch ist so breit wie das Teil minus beide Stege. |
| Loch für die Rolle | `hole_ramp_angle` | Winkel der Lochrampen, 15 - 70 Grad. Steiler hält die Rolle besser, flacher lässt sie leichter heraus. |
| Endrampen und Rand | `plateau` | Ebene Fläche zwischen Lochrampe und Endrampe, 0,5 - 12 mm. |
| Endrampen und Rand | `flange_t`, `flange_w` | Dicke (1 - 3 mm) und Breite (0 - 6 mm) des Flansches um den geneigten Körper. |
| Endrampen und Rand | `end_t` | Dicke ganz am Ende der Rampen, 0,2 - 1 mm (Standard 0,4 mm, zwei Schichten). |
| Endrampen und Rand | `wall_angle`, `corner_r` | Winkel der geneigten Außenwände der Stege und Radius der Ecken in der Draufsicht. |
| Druck | `count` | Anzahl der Stopper auf der Platte, 1 - 6. |

Der Customizer prüft deine Werte und passt unsinnige Kombinationen an, statt ein kaputtes Modell zu liefern: Rampen steiler als etwa 26 Grad werden flacher gemacht, die Stege behalten oben mindestens 1,6 mm, das Plateau ist mindestens 0,5 mm lang.

![Stopper 60 x 25 mm](images/03_60x25-hoehe-4-5.jpg)

## Druckprofile

Fertige Profile für den **Bambu Lab P2S** mit **Bambu TPU 90A**, 0,20 mm Schichthöhe, **100 % Infill**, 3 oder 4 Wände, ohne Stützen:

| Profil | Größe | Druckzeit | Filament |
|---|---|---|---|
| 60 x 25 x 4,5 mm (Standard) | Rampe 3,5 mm | etwa 24 Minuten | etwa 4,3 g |
| 60 x 25 x 4 mm | Rampe 3 mm | etwa 22 Minuten | etwa 3,9 g |
| 60 x 25 x 3,5 mm | Rampe 2,5 mm | etwa 19 Minuten | etwa 3,5 g |
| Schmal und flach 60 x 18 x 3,5 mm | Loch 12 x 12 mm, sehr flache Rampen | etwa 14 Minuten | etwa 2,5 g |
| Schmal, flach, langes Loch 60 x 20 x 3,5 mm | Loch 15 x 12 mm | etwa 16 Minuten | etwa 2,8 g |

![Schmaler, flacher Stopper, 18 mm breit](images/04_60x18-schmal-flach.jpg)

TPU 90A - 95A, 0,4-mm-Düse, Direktzufuhr, trockenes Filament, **100 % Infill wird für TPU empfohlen**. 85A ist sehr weich und braucht eine 0,6-mm-Düse.

![Schmaler Stopper mit langem Loch](images/05_60x20-schmal-langes-loch.jpg)

## So findest du deine Größe

1. **Rolle messen:** Breite der Rolle und die Höhe, die sie überwinden muss. Das doppelseitige Klebeband trägt etwa 1 mm auf, daher wird eine Gesamthöhe von **3,5 - 4,5 mm** empfohlen.
2. **Freie Schiene messen:** Länge und Breite des ebenen Teils, auf den der Stopper geklebt wird.
3. **Lochlänge:** etwa die Breite der Rolle plus 1 - 2 mm. 12 mm ist das Maß des originalen Gummistoppers.
4. **Lochrampenwinkel:** Fang mit 25 Grad an. Rollt die Tür an einem steilen Hang noch aus dem Loch, nimm eine steilere Rampe (35 - 45 Grad).

![Seitenansicht: die Rampen beginnen am Druckbett](images/06_seitenansicht.jpg)

## Montage

1. Schiene mit Isopropanol reinigen und trocknen lassen (kein Fett, Wachs oder Schmutz).
2. Ein Stück **doppelseitiges Automotive-Klebeband** (zum Beispiel 3M VHB, 0,5 - 1 mm) auf die ebene Unterseite kleben.
3. Den Stopper dort auf die Schiene drücken, wo die Rolle ruhen soll, und das Klebeband vor der Nutzung einige Stunden aushärten lassen.
4. Die Tür einmal darüber rollen und prüfen, ob die Rolle ins Loch fällt.

👉 MakerWorld-Link: https://makerworld.com/en/models/3682602-van-sliding-door-stopper#profileId-4229141

Profil: <https://makerworld.com/en/@BetaHydri>

## Lizenz

Dokumentation und Bilder in diesem Repository; Modell und Druckdateien werden
ausschließlich über MakerWorld verteilt. Dokumentation und Bilder: © BetaHydri.
Das Modell (einschließlich Quellcode) und alle Druckdateien stehen unter der auf
MakerWorld angegebenen Lizenz. Dieses Repository enthält bewusst keine Modell-,
Quellcode- oder Druckdateien.
