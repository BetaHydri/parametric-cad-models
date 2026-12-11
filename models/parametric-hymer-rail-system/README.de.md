# Parametric Hymer Rail Box & Hook System – Hängeboxen, Deckel und Haken mit einstellbarer Passung

[← Alle Modelle](../../README.de.md)

🌐 [English](README.md) | **Deutsch**

Ein Generator für Hängeboxen, Deckel und Haken für die HYMER-Multifunktionsschiene. Wähle eine Boxgröße oder gib deine eigene ein, lege die Zahl der Haken fest und stelle ein, wie die Haken in deine Schiene passen. Ein Passungs-Testteil mit fünf beschrifteten Haken zeigt dir die richtige Einstellung, bevor du eine ganze Box druckst. Alles im MakerWorld-Customizer, ohne Stützen.

Dieses Modell steht in keiner Verbindung zu HYMER.

[![MakerWorld](https://img.shields.io/badge/MakerWorld-Modell-00AE42)](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-parametric-yellow)
![Bambu Lab](https://img.shields.io/badge/Bambu%20Lab-P1S%20%7C%20P2S%20%7C%20H2C-green)

> Das Modell mit allen Druckprofilen gibt es ausschließlich auf MakerWorld:
> [MakerWorld-Link](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)

![Hängeboxen in zwei Größen mit Haken, lose Haken und ein Passungs-Testteil auf einer Eichenwerkbank, mit Titel und Funktionssymbolen](images/01_hero.jpg)

## Inhaltsverzeichnis

- [Das Problem](#das-problem)
- [Die Idee](#die-idee)
- [Highlights](#highlights)
- [Customizer-Optionen](#customizer-optionen)
- [Konstruktion](#konstruktion)
- [Varianten](#varianten)
- [Druckempfehlungen](#druckempfehlungen)
- [Fehlersuche / FAQ](#fehlersuche--faq)
- [Entwicklungsgeschichte](#entwicklungsgeschichte)
- [Downloads](#downloads)
- [Lizenz](#lizenz)

## Das Problem

Boxen und Haken für das HYMER-Schienensystem gibt es in vielen Versionen, und Nutzer berichten immer wieder dasselbe: Die Schienen unterscheiden sich je nach Modell und Baujahr.

- Eine Box, die in einem Fahrzeug passt, steht im nächsten aus der Wand heraus.
- Ein Haken, der in einer Schiene hält, hängt in der nächsten locker oder fällt heraus.
- Jede neue Größe brauchte ein eigenes Modell mit eigenen Haken.

## Die Idee

Ein Modell erzeugt die ganze Familie. Der Haken ist aus der vermessenen Geometrie des originalen HYMER-Hakens gebaut und stimmt mit den Standardwerten auf 0,1 mm mit dem Original überein. Alles, was die Passung bestimmt, ist eine Einstellung: das Spiel des Hakens in der Schiene, die Höhe des Hakens an der Box und der Abstand der Box zur Wand. Ein Passungs-Testteil mit fünf Haken lässt dich das richtige Spiel in einem kurzen Druck finden.

## Highlights

- **Hängebox** in drei Voreinstellungen (klein 90 x 80 x 65, quadratisch 90 x 87,5 x 90, mittel 180 x 100 x 60 mm) oder in jeder Größe bis 240 x 160 x 160 mm.
- **Haken:** automatisch (2 Haken, 3 Haken bei Boxen über 120 mm Breite mit einem in der Mitte, das lange Boxen stabiler hält) oder 1 bis 5, mit einstellbarem Randabstand.
- **Oberflächenrelief:** senkrechte, waagerechte oder diagonale Rillen an Vorder- und Seitenwänden, in rechteckiger, V- oder gerundeter Form.
- **Schienenspiel** von -0,4 bis +0,5 mm: enger, wenn der Haken locker hängt, weiter, wenn er nicht einrastet.
- **Hakenhöhe und Hakenversatz:** verschiebe die Haken nach oben oder unten und nach innen oder außen, damit die Box bündig an der Wand sitzt.
- **Rastnase**, die den Haken in der Schiene verriegelt, einstellbar oder abschaltbar.
- **Deckel** mit Zapfen und Aussparungen für die Haken, auf einer eigenen Platte.
- **Passungs-Testteil** mit dem Spiel neben jedem Haken.
- **Nur Haken**, flach gedruckt für die stärksten Haken. Klebe sie auf eigene Gegenstände, um auch diese in die Schiene zu hängen.

## Customizer-Optionen

| Gruppe | Optionen |
|---|---|
| Was drucken | Box mit Haken, nur Haken, Passungs-Testteil; Deckel an oder aus; dein Drucker (nur für eine Größenwarnung) |
| Boxgröße | Voreinstellung oder freie Breite, Tiefe und Höhe; Wandstärke 2,4–4 mm; Bodenstärke; Eckenrundung |
| Oberflächenrelief | Glatt, senkrechte, waagerechte oder diagonale Rillen an Vorder- und Seitenwänden; Rillenform (rechteckig, V, gerundet), Tiefe, Breite, Abstand, Winkel, glattes Band, Eckabstand |
| Haken | Anzahl (automatisch oder 1 bis 5), Randabstand, Hakenhöhe, Hakenversatz, Schienenspiel, Rastnase an/aus, Rastnasenhöhe |
| Deckel und Testteil | Deckelspiel, Schrittweite des Spiels zwischen den Testhaken |
| Farben | Farbe von Box und Haken, Farbe des Deckels |

![Dieselbe kleine Box glatt und mit senkrechten, waagerechten und diagonalen Rillen](images/05_relief_options.jpg)

## Konstruktion

Der Haken ist ein flaches Profil, 12 mm breit entlang der Schiene: eine Montageleiste, ein 5 mm breiter Absatz und eine gebogene Zunge von etwa 3 mm Dicke, die in die Schiene greift. Eine kleine Rastnase in der mittleren Breite von 4 mm rastet in der Schiene ein. Die Hakenplatte sitzt in der Rückwand der Box, die hinter dem Haken verdickt wird, wenn du die Haken in die Box hinein verschiebst. Der Deckel hat einen Zapfen, der mit einstellbarem Spiel in die Box passt.

### Eigene Gegenstände an der Schiene

Die Haken sind nicht an die Box gebunden. Die Rückseite jedes Hakens ist flach, etwa 26 x 12 mm, du kannst also "Nur Haken" drucken und die Haken mit der Zunge nach oben auf jeden Gegenstand kleben (Werkzeughalter, Ablage, Handyständer). Nimm mindestens zwei Haken mit Abstand und dasselbe Schienenspiel, das du mit dem Testteil gefunden hast. Ein aufgeklebter Gegenstand steht etwa 1,7 mm weiter von der Wand ab als die Boxen, deren Haken teilweise in der Rückwand stecken. Die Klebestelle bestimmt, wie viel Gewicht hält, teste also zuerst mit wenig Last.

## Varianten

| Profil | Inhalt |
|---|---|
| Passungs-Testteil | Fünf Haken auf einer Platte, Spiel -0,2 bis +0,2 mm |
| Haken x4 | Vier Haken, flach gedruckt |
| Kleine Box 90 x 80 x 65 | Box mit zwei Haken |
| Quadratische Box 90 x 87,5 x 90, senkrechte gerundete Rillen | Box mit zwei Haken und Rillenrelief |
| Mittlere Box 180 x 100 x 60, diagonale Rillen | Box mit drei Haken und Rillenrelief |

Alle anderen Größen kommen aus dem Customizer.

![Passungs-Testteil: fünf Haken auf einer Platte mit dem Schienenspiel neben jedem Haken](images/02_fit_test_coupon.jpg)

![Vier lose Haken, flach gedruckt](images/03_hooks_x4.jpg)

![Kleine Box 90 x 80 x 65 mit zwei Haken an der Rückwand](images/04_small_box.jpg)

![Quadratische Box mit senkrechten gerundeten Rillen und zwei Haken](images/06_square_box_vertical_rounded.jpg)

![Mittlere Box mit diagonalen Rillen und drei Haken](images/07_medium_box_diagonal.jpg)

## Druckempfehlungen

- Bambu-Lab-P2S-Profil, PETG, 0,20 mm Schichthöhe, 4 Wände, 20 % Gyroid-Füllung. Das Profil lässt sich auch auf anderen 256-mm-Druckern öffnen.
- PETG für alles, was im Fahrzeug bleibt. PLA wird in einem heißen Auto weich.
- Haken und Testteil druckst du flach, Boxen stehend, ohne Stützen. Die Unterseite der Hakenzunge ist ein kurzer Überhang, nutze die volle Bauteilkühlung.
- Drucke zuerst das Testteil und nimm den Haken, der fest einrastet und hält.

## Fehlersuche / FAQ

**Der Haken rastet nicht ein.** Erhöhe das Schienenspiel, zum Beispiel um 0,1 mm, oder drucke das Testteil.

**Der Haken hängt locker oder fällt heraus.** Verringere das Schienenspiel.

**Die Box steht aus der Wand heraus.** Nutze einen negativen Hakenversatz. Die Wand wird hinter den Haken bei Bedarf verdickt.

**Die Box hängt zu tief oder zu hoch.** Ändere die Hakenhöhe.

**Der Customizer meldet, dass sich die Haken überlappen.** Die Box ist für diese Hakenzahl zu schmal. Mache sie breiter oder nimm weniger Haken.

## Entwicklungsgeschichte

Version 1.0.0 baut auf meinen früheren HYMER-Haken- und Boxmodellen auf und bringt Boxgröße, Hakenzahl und Passung in einen Generator. Neu sind das Passungs-Testteil, die einstellbare Passung und der Deckel. Der frühere Küchenhaken nutzt ein anderes Schienenprofil und gehört nicht zu diesem Generator. Siehe das [Änderungsprotokoll](CHANGELOG.de.md).

Die Bilder in diesem Repository sind Renderings der Modellgeometrie oder daraus abgeleitete Szenenbilder; die Hintergrundszenen sind einfache Illustrationen zur Einordnung und kein Teil des Modells. Es sind keine Fotos von Drucken enthalten.

## Downloads

- Modell, Druckprofile und Customizer: [MakerWorld](https://makerworld.com/en/models/3795772-parametric-hymer-rail-box-hook-system)
- Alle meine Modelle: [makerworld.com/en/@BetaHydri](https://makerworld.com/en/@BetaHydri)

## Lizenz

Dokumentation und Bilder (c) BetaHydri. Modell und Druckdateien nur über MakerWorld.
