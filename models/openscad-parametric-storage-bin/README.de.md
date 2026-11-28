# Parametric Open-Front Storage Bin – Offener Behälter mit Schrägfase, Stapelrand und Rillen

[← Alle Modelle im Überblick](../../README.de.md)

🌐 [English](README.md) | **Deutsch**

Parametrischer, vorne offener Aufbewahrungsbehälter für den FDM-Druck: niedrige
Frontwand, diagonal abfallende Seitenwände, optional stapelbar, mit
senkrechten Rillen an den Außenwänden und mit deinem eigenen Text auf der
Front – alles im MakerWorld-Customizer.

[![MakerWorld](https://img.shields.io/badge/MakerWorld-Modell-00AE42)](https://makerworld.com/en/models/2867878-stackable-parametric-open-front-storage-bin)
![OpenSCAD](https://img.shields.io/badge/OpenSCAD-parametric-yellow)
![Bambu Lab](https://img.shields.io/badge/Bambu%20Lab-P1S%20%7C%20P2S%20%7C%20A1%20%7C%20A1%20mini%20%7C%20H2C%20%7C%20H2D-green)
![Print files](https://img.shields.io/badge/Print%20files-MakerWorld%20only-blue)

> **Das Modell mit allen Druckprofilen gibt es ausschließlich auf MakerWorld:**
> 👉 [MakerWorld-Link: https://makerworld.com/en/models/2867878-stackable-parametric-open-front-storage-bin](https://makerworld.com/en/models/2867878-stackable-parametric-open-front-storage-bin)
>
> ![Open-Front Storage Bins mit Schrauben, Bohrern und Kleinteilen vor einer Werkstattwand](images/01_hero.jpg)

Der **Parametric Open-Front Storage Bin** ist ein Behälter, in den du von vorne
greifst: Die Frontwand ist niedrig, die Seitenwände fallen diagonal zur Front
hin ab. Breite, Tiefe, Höhe, Frontwandhöhe und Länge der Fase stellst du frei
ein. Optional bekommt der Behälter einen Stapelrand, der in die Unterseite des
nächsten Behälters greift, senkrechte Rillen an den Außenwänden und deinen
eigenen Text auf der Front. Er druckt flach auf dem Bett und braucht keine
Stützen.

## Inhaltsverzeichnis

- [Das Problem](#das-problem)
- [Die Idee](#die-idee)
- [Highlights](#highlights)
- [Text auf der Front](#text-auf-der-front)
- [Parametrische Optionen](#parametrische-optionen)
- [Konstruktion](#konstruktion)
- [Varianten](#varianten)
- [Druckempfehlungen](#druckempfehlungen)
- [Anwendungsbeispiele](#anwendungsbeispiele)
- [Fehlersuche / FAQ](#fehlersuche--faq)
- [Entwicklungsgeschichte](#entwicklungsgeschichte)
- [Downloads](#downloads)
- [Lizenz](#lizenz)

## Das Problem

Wer Schrauben, Bohrer, Kabel oder Werkzeug sortiert, kennt die Lücke zwischen
Fach und Behälter:

- Die Kiste aus dem Laden ist 5 mm zu breit oder 15 mm zu tief für das Fach.
- Behälter mit hoher Frontwand zwingen dich, den Inhalt über die Kante zu
  heben – bei Kleinteilen nervig.
- Wer Behälter stapelt, ohne dass sie einrasten, baut einen wackeligen Turm.
- Stapelhilfen kosten oft Innenraum, weil Rand und Wand doppelt Platz brauchen.
- Ein Behälter im Wohnmobil-Staufach muss exakt in das vorhandene Fach passen.

## Die Idee

Der Behälter wurde ursprünglich für die technischen Fächer eines HYMER Grand
Canyon S entworfen und ist darüber hinaus überall nützlich, wo ein Einsatz
passgenau ins Regal, in die Schublade oder in den Van soll. Die Grundform ist
eine Wanne mit hoher Rückwand, niedriger Frontwand und Seitenwänden mit
Schrägfase. Alles andere sind Optionen auf dieser Form: Stapelrand,
Rillenstruktur und Fase an der Unterkante. Alle Maße sind Millimeter, alle
Werte Customizer-Parameter, und alle Eingaben werden intern begrenzt – jede
Reglerkombination ergibt ein gültiges Modell.

## Highlights

- **Freie Maße:** `width` und `depth` von 40 bis 500 mm, `height` von 20 bis
  500 mm, automatisch auf den druckbaren Bereich des gewählten Druckers
  begrenzt.
- **Offene Front mit Schrägfase:** `front_height` setzt die niedrige Frontwand,
  `chamfer_len` die Länge der diagonalen Fase an den Seitenwänden
  (0 = senkrechte Stufe).
- **Stapelbar ohne Platzverlust:** Eine Lippe aus der inneren Wandhälfte greift
  in eine Aussparung in der Bodenunterseite des nächsten Behälters. Der
  Innenraum bleibt unverändert.
- **Rillenstruktur:** senkrechte Rillen an den Außenwänden in drei Profilen
  (rechteckig, V-förmig, gerundet), symmetrisch pro Wand verteilt.
- **Eigener Text auf der Front:** ein oder zwei Zeilen, erhaben, graviert oder
  in einer zweiten Farbe (erhaben oder bündig). Der Text bleibt immer auf der
  Frontfläche und arbeitet mit den Rillen und dem Stapelrand zusammen.
- **Druckerpresets:** `P1S`, `P2S`, `A1`, `A1 mini`, `H2C`, `H2D` und eine
  eigene Bettgröße. Der Behälter wird immer in die Mitte der Druckplatte
  gesetzt und bleibt im druckbaren Bereich.
- **Fase an der Unterkante** (`bottom_chamfer`) gegen den Elefantenfuß.
- **Druckfreundlich:** ein Körper, flach auf dem Bett, ohne Stützen.
- **Robuste Eingaben:** Wand, Boden, Fasenlänge und Rillentiefe werden
  begrenzt, damit nichts durchschneidet.

![Mehrere Behälter in verschiedenen Größen mit Titel und Funktionssymbolen](images/06_titel-uebersicht.jpg)

## Text auf der Front

Neu im Customizer: Der Abschnitt **Label on the Front** setzt deinen eigenen
Text auf die niedrige Frontwand, zum Beispiel „Screws“ und „M4“ in zwei
Zeilen.

![Zwei Behälter: links mit eingravierter Schrift, rechts mit erhabener Schrift in einer zweiten Farbe](images/09_beschriftung.jpg)

| Stil (`label_style`) | Ergebnis | Filamente |
|---|---|---|
| Off | Kein Text (Standard) | 1 |
| Raised text | Buchstaben stehen aus der Frontwand heraus | 1 |
| Engraved text | Buchstaben sind in die Frontwand eingeschnitten | 1 |
| Raised text in a second colour | Farbige Buchstaben stehen aus der Wand heraus | 2 |
| Flush text in a second colour | Farbige Buchstaben sitzen bündig in der Wand, glatte Oberfläche | 2 |

- **Zwei Zeilen, eigene Schrift und Größe:** Die zweite Zeile ist optional.
  Größe 0 bedeutet automatisch: so groß wie möglich.
- **Nie über den Rand:** Der Text bleibt mit einem freien Rand
  (`label_margin`, standardmäßig 3 mm) innerhalb der Frontfläche. Ein langer
  Text wird automatisch kleiner; unter 4 mm Buchstabenhöhe wird er weggelassen,
  und die Vorschau zeigt eine rote Warnung.
- **Mit Rillen:** Die Rillenstruktur hört nur knapp um die Buchstaben auf
  (etwa 1,2 mm je Zeile) und läuft über, unter und neben dem Text weiter.
- **Mit Stapelrand:** Der Text sitzt nur auf der niedrigen Frontwand, Lippe und
  Aussparung bleiben unberührt.
- **Wand bleibt stabil:** Gravierter und bündiger Text lassen mindestens 0,8 mm
  (bündig: 0,6 mm) Wand hinter den Buchstaben stehen.
- **Zwei Farben:** Die Buchstaben sind ein eigenes Objekt in der Textfarbe,
  Bambu Studio weist das zweite Filament zu.

## Parametrische Optionen

Die Namen entsprechen den Customizer-Parametern des Modells.

### Drucker / Bauvolumen

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `printer` | Dein Drucker: `P1S / P1P / X1 / X1C`, `P2S`, `A1`, `A1 mini`, `H2C`, `H2D` oder `Custom bed size` | `H2D` | Auswahl |
| `max_build_x` | Bettbreite X, nur bei `Custom bed size` | 350 | 100–500 mm |
| `max_build_y` | Betttiefe Y, nur bei `Custom bed size` | 320 | 100–500 mm |
| `max_build_z` | Druckhöhe Z, nur bei `Custom bed size` | 325 | 100–500 mm |

Der Behälter wird auf den druckbaren Bereich des gewählten Druckers begrenzt
(Bett minus 6 mm Rand je Seite): `A1 mini` 168 × 168 × 180 mm, `A1`, `P1S` und
`P2S` 244 × 244 × 256 mm, `H2C` 288 × 308 × 320 mm, `H2D` 338 × 308 × 320 mm;
bei `Custom bed size` Bett X und Y minus 12 mm. Beim P1S bleibt die Ecke vorne
links (12 × 22 mm) frei. Wähle im Bettmenü der **MakerWorld-Vorschau denselben
Drucker**: Der Customizer kann diese Auswahl nicht lesen. Im Export sitzt der
Behälter in der Mitte der Platte.

### Außenmaße

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `width` | Breite (links–rechts) | 120 | 40–500 mm |
| `depth` | Tiefe (vorne–hinten) | 100 | 40–500 mm |
| `height` | Gesamthöhe an der Rückwand | 70 | 20–500 mm |

### Offene Front

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `front_height` | Höhe der niedrigen Frontwand, begrenzt auf `height` − 5 | 30 | 5–495 mm |
| `chamfer_len` | Länge der Schrägfase entlang der Tiefe ab der Front, 0 = senkrechte Stufe; begrenzt auf `depth` − `wall` | 35 | 0–495 mm |

### Wände

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `wall` | Wandstärke von Seiten, Front und Rückwand; bei Stapelrand mindestens 3,0 | 2,0 | 1,2–4,0 mm, Schritt 0,1 |
| `floor_t` | Bodenstärke | 2,0 | 1,2–4,0 mm, Schritt 0,1 |

### Stapelrand

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `stackable` | Lippe oben und Aussparung unten | 0 | 0 = Aus, 1 = An |
| `stack_lip_h` | Höhe der Lippe bzw. Tiefe der Aussparung | 3,0 | 1,0–8,0 mm, Schritt 0,1 |
| `stack_clearance` | Spiel zwischen Lippe und Aussparung je Seite | 0,2 | 0,1–0,6 mm, Schritt 0,05 |

### Label on the Front (Beschriftung der Front)

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `label_style` | Textstil | off | Off, Raised, Engraved, Raised in a second colour, Flush in a second colour |
| `label_text` | Erste Zeile | Screws | Text |
| `label_text2` | Zweite Zeile, darf leer bleiben | M4 | Text |
| `label_font` | Schrift | Liberation Sans Bold | Schrift |
| `label_size` | Buchstabenhöhe der Zeile 1, 0 = automatisch (höchstens 12 mm) | 0 | 0–30 mm, Schritt 0,5 |
| `label_size2` | Buchstabenhöhe der Zeile 2, 0 = 70 % von Zeile 1 | 0 | 0–30 mm, Schritt 0,5 |
| `label_align` | Links, Mitte oder rechts auf der Frontfläche | center | Auswahl |
| `label_vpos` | Oben, Mitte oder unten auf der Frontfläche | middle | Auswahl |
| `label_depth` | Wie weit die Buchstaben herausstehen oder eingeschnitten sind | 0,8 | 0,4–2,0 mm, Schritt 0,2 |
| `label_margin` | Freier Abstand zwischen Text und jedem Rand der Frontfläche | 3 | 2,5–10 mm, Schritt 0,5 |

### Colours (Farben)

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `col_bin` | Farbe des Behälters | #c9d3dc | Farbe |
| `col_label` | Farbe des Textes (Zweifarb-Stile) | #c0392b | Farbe |

### Kosmetik

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `bottom_chamfer` | Fase an der äußeren Unterkante (gegen Elefantenfuß) | 0,6 | 0–2,0 mm, Schritt 0,1 |

### Relief / Textur

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `relief_enabled` | Senkrechte Rillen an den Außenwänden | 0 | 0 = Aus, 1 = An |
| `relief_style` | Rillenprofil | 2 | 0 = Rechteck, 1 = V-Rille, 2 = Gerundet |
| `relief_count` | Ungefähre Gesamtzahl der Rillen am gesamten Umfang | 240 | 4–500 |
| `relief_depth` | Tiefe jeder Rille | 0,6 | 0,2–1,2 mm, Schritt 0,1 |
| `relief_width` | Breite jeder Rille | 1,0 | 0,5–4,0 mm, Schritt 0,1 |
| `relief_corner` | Mindestabstand der Rillen zu jeder Ecke | 1,0 | 1,0–15 mm, Schritt 0,5 |
| `relief_walls` | Welche Wände Rillen bekommen | 0 | 0 = Alle, 1 = Nur Seiten, 2 = Nur Front und Rückwand |

### Qualität

| Parameter | Bedeutung | Standard | Bereich / Einheit |
|---|---|---|---|
| `$fn` | Render-Glätte (im aktuellen Modellstand werten die gerundeten Rillen ihn nicht aus; sie nutzen fest 24 Segmente) | 64 | 16–128, Schritt 8 |

![Einzelner Behälter mit feiner Rillenstruktur und schrägen Seitenwänden](images/07_vorschau-render.png)

## Konstruktion

### OpenSCAD-Ansatz

Das Modell ist reines OpenSCAD ohne externe Bibliotheken und läuft im
MakerWorld-Customizer. Der Behälter ist ein einzelner Körper: Eine Bodenplatte,
eine Rückwand über die volle Höhe, eine niedrige Frontwand und zwei Seitenwände
werden vereinigt; Fase, Stapelaussparungen und Rillen werden anschließend
abgezogen.

### Parametrische Logik

Alle Eingaben laufen zuerst durch eine Begrenzung. Daraus ergeben sich die
internen Werte:

| Größe | Formel / Regel |
|---|---|
| Breite, Tiefe, Höhe | min(Eingabe, druckbarer Bereich des Druckers) je Achse; erhabene Buchstaben zählen zur Tiefe |
| Frontwandhöhe | min(`front_height`, Höhe − 5) |
| Fasenlänge | zwischen 0 und `depth` − `wall` |
| Wandstärke | min(`wall`, min(Breite, Tiefe) / 2 − 1); bei Stapelrand mindestens 3,0 |
| Bodenstärke | min(`floor_t`, Höhe − 1) |
| Lippenhöhe | min(`stack_lip_h`, Höhe − Frontwandhöhe − 1, Boden − 0,4) |
| Rillentiefe | min(`relief_depth`, Wand − 0,4) |
| Rillenabstand | Gesamtumfang 2 × (Breite + Tiefe) / `relief_count` |

Mit den Voreinstellungen (120 × 100 × 70 mm, Frontwand 30 mm, Fase 35 mm,
Wand 2,0 mm) ergeben sich: Innenbreite 116 mm; die Seitenwand steigt über 35 mm
Tiefe um 40 mm an (rund 49° gegen die Waagerechte).

Die Werte sind aus den Formeln und den Standardwerten abgeleitet.

Hinweis zum Stapelrand: Weil die Lippenhöhe auch durch die Bodenstärke begrenzt
ist (unter der Aussparung bleiben mindestens 0,4 mm Boden stehen), ergibt sich
bei der Standard-Bodenstärke von 2,0 mm eine Lippe von höchstens 1,6 mm. Für die
vollen 3 mm der Voreinstellung `stack_lip_h` brauchst du eine Bodenstärke von
mindestens 3,4 mm.

### Besondere Algorithmen

- **Seitenwand als Polygon:** Jede Seitenwand ist ein extrudiertes Fünfeck. Es
  beginnt an der Front auf der Höhe der Frontwand und steigt über die
  Fasenlänge schräg bis zur vollen Höhe an. Die rechte Wand ist die gespiegelte
  linke.
- **Stapelrand aus der inneren Wandhälfte:** Die äußere Hälfte der Wandstärke
  wird an der Oberkante der Rückwand und der Seitenwände um die Lippenhöhe
  abgetragen. Es bleibt die innere Hälfte als Lippe stehen; die Außenkontur
  bleibt glatt. In der Fasenzone wird auch die innere Hälfte abgeflacht, damit
  die Schräge nicht in den Boden des oberen Behälters ragt.
- **Passende Aussparung:** Die Aussparung in der Bodenunterseite entspricht der
  Lippenkontur plus `stack_clearance` je Seite und ist nur so lang wie die
  Lippe (Rückwand und die hinteren Seitenabschnitte). Sie ist nie tiefer als
  die Lippenhöhe.
- **Rillen pro Wand symmetrisch:** Aus dem Gesamtumfang und `relief_count` folgt
  ein Sollabstand. Pro Wand wird die nutzbare Länge (Wandlänge minus 2 ×
  `relief_corner`) durch diesen Abstand geteilt und auf eine ganze Anzahl
  gerundet. Die Rillen werden gleichmäßig verteilt und zentriert, daher fällt
  nie eine Rille auf eine Ecke.
- **Rillenprofile:** Rechteck, V-Rille (Dreieck) und gerundet (Ellipsenabschnitt
  mit der Breite `relief_width` und der Tiefe `relief_depth`).
- **Rillenhöhe je Wand:** Rillen an der Frontwand laufen vom Boden bis zur
  Frontwandhöhe, an den übrigen Wänden vom Boden bis zur Gesamthöhe. In der
  Fasenzone schneiden sie nur dort, wo Wand steht.
- **Kleiner CSG-Baum:** Alle Rillen einer Wand werden zu einer einzigen
  Extrusion zusammengefasst. Das vermeidet den OpenSCAD-Abbruch bei zu vielen
  Elementen.
- **Fase an der Unterkante:** Vier dreieckige Prismen schneiden die untere
  Außenkante ab.
- **Beschriftung der Front:** Jede Textzeile wird zuerst auf die freie Breite
  angepasst, dann werden beide Zeilen gemeinsam auf die freie Höhe skaliert;
  die fertigen Buchstaben werden auf den sicheren Bereich der Frontfläche
  beschnitten, so kann kein Buchstabe den Rand erreichen. Erhabene Buchstaben
  werden mit der Wand vereinigt, gravierte abgezogen, und bei zwei Farben
  bekommt die Wand eine Tasche, die die Buchstaben der zweiten Farbe füllen.
- **Glatte Fläche um den Text:** Bei aktiven Rillen bekommt jede Textzeile ihre
  eigene glatte Fläche, 1,2 mm um den echten Umriss der Buchstaben (Hülle der
  Zeile), sodass die Rillen bei jeder Schrift bis an den Text heranlaufen.
- **Plattenposition:** Der Behälter wird als Gruppe mittig auf die Platte
  gesetzt, erhabene Buchstaben eingerechnet; beim P1S bleibt die Ecke vorne
  links frei.

```mermaid
flowchart LR
    M[Maße + Druckerpreset] --> K[Begrenzung]
    K --> B[Körper: Boden + Rückwand + Front + Seitenwände]
    B --> C[Bodenkante: bottom_chamfer]
    B --> S[Stapelrand: Lippe + Aussparung]
    B --> R[Rillen pro Wand]
    C --> O[Einteiliger Druckkörper]
    S --> O
    R --> O
```

### Modularität

Der Code trennt Körper, Seitenwand, Bodenfase, Lippen- und Aussparungs-Schnitte
sowie Rillenprofil und Rillenverteilung. Die Optionen (Stapelrand, Rillen,
Fase) sind unabhängig schaltbar. Hebt der Stapelrand eine zu dünne Wand auf
3,0 mm an, schreibt das Modell einen Hinweis in die Konsole.

### Druckoptimierungen

- **Flach auf dem Bett:** Der Boden liegt unten, Seitenwände und Rückwand
  stehen senkrecht. Die Schrägfase ist nur eine Kontur in der Seitenansicht und
  braucht keine Stützen.
- **Fase unten** (`bottom_chamfer`) gegen Elefantenfuß.
- **Mindestwand bei Rillen:** Die Rillentiefe lässt mindestens 0,4 mm Wand
  stehen.
- **Rechteckige Lippe:** Die Lippe ist rechteckig und passt flächenbündig in die
  rechteckige Aussparung. Schrägen an der Lippe führten im Entwicklungsverlauf
  immer zu Spalten oder Kollisionen.
- **Ecken frei von Rillen:** `relief_corner` hält die Ecken als geschlossene
  Wand stabil.

![Stapelbare Variante, Referenzansicht mit abgesetzten Kanten an den Seitenwänden](images/05_stapelbar-referenz.jpg)

## Varianten

Zu dem Modell gehören sechs Referenzvarianten, die auf MakerWorld als
Druckprofile verfügbar sind. Alle sind für den Bambu Lab P2S mit Bambu PETG
Basic (0,4-mm-Düse), 0,20 mm Layerhöhe, 3 Wänden und 15 % Gyroid-Infill erstellt
und im Bambu Studio testgeslict. Die Werte stammen aus der Variantenliste des
Projekts.

| Variante | Maße B × T × H | `front_height` | `chamfer_len` | Besonderheit |
|---|---|---|---|---|
| `b1_standard` | 120 × 100 × 70 | 30 | 35 | Grundform |
| `b2_breit_flach` | 180 × 120 × 50 | 25 | 0 | Breit und flach, senkrechte Stufe statt Fase |
| `b3_hoch_rillen` | 100 × 90 × 110 | 40 | 30 | Rillen gerundet, alle Wände, 200 Rillen |
| `b4_stapelbar` | 120 × 100 × 70 | 30 | 35 | `stackable` = 1 |
| `b5_tief_vrille` | 90 × 140 × 90 | 35 | 40 | V-Rillen nur an Front und Rückwand, 40 Rillen |
| `b6_klein_rillen` | 80 × 70 × 60 | 25 | 25 | Rillen gerundet, nur Seiten, 120 Rillen |

Alle Varianten sind Einstellungen desselben Modells; im Customizer stellst du
beliebige andere Werte ein.

![Hoher Behälter mit senkrechten Rillen auf dunklem Holztisch](images/03_hoch-rillen.jpg)

## Druckempfehlungen

Die Referenzprofile sind für den **Bambu Lab P2S** mit **Bambu PETG Basic**
erstellt. Zusätzlich wurde das Modell mit Bambu PLA Basic auf dem H2D
getestet. Es lässt sich auch auf P1S, A1, A1 mini und H2C drucken; über die
Presets begrenzt das Modell die Maße auf den druckbaren Bereich.

| Einstellung | Empfehlung |
|---|---|
| Material | PETG (Profile) oder PLA |
| Layerhöhe | 0,20 mm |
| Wände | 3 |
| Boden / Deckel | 4 Schichten |
| Infill | 15 % Gyroid, mehr für höhere Steifigkeit |
| Supports | keine |
| Brim | optional, nur bei sehr hohen und schmalen Behältern |
| Ausrichtung | flach auf dem Bett, Boden unten |

**Besondere Hinweise**

- Bei der Stapelvariante müssen alle Behälter dieselbe `width`, `depth`,
  `wall` und `stack_lip_h` haben, sonst passt die Lippe nicht in die
  Aussparung.
- Das Spiel `stack_clearance` (0,2 mm je Seite) hängt vom Drucker ab: Sitzt der
  Stapel zu locker, verringere es; klemmt er, erhöhe es.
- Rillen bei 0,20 mm Layerhöhe drucken sauber ohne Stützen.
- Buchstaben unter etwa 4 mm drucken mit einer 0,4-mm-Düse nicht sauber, darum
  wird der Text darunter weggelassen. Für zweifarbigen Text brauchst du ein
  zweites Filament.
- Die Bilder in diesem Repository zeigen teils Rillen mit dem Standardwert
  `relief_count` = 240; bei kleinen Behältern wirkt eine geringere Anzahl oft
  ruhiger.

![Breiter, flacher Behälter mit Rillen an der Frontwand](images/04_flach-breit-rillen.jpg)

## Anwendungsbeispiele

- **Werkstatt-Regal:** Schrauben, Dübel und Bohrer in Behältern, die von vorne
  zugänglich sind.
- **Wohnmobil und Van:** Technikfächer, Kabel, Sicherungen und Kleinteile –
  der Ursprung des Modells.
- **Schublade und Regalfach:** Maßgenau über `width`, `depth` und `height`
  passend zum Fach.
- **Homelab und Elektronik:** Patchkabel, Netzteile, SSDs oder Kleinteile für
  Projekte, geordnet nach Typ.
- **Gestapelter Turm:** Mehrere Behälter mit `stackable` = 1 übereinander,
  Inhalt bleibt von vorne erreichbar.
- **Küche und Basteln:** Gewürze, Stifte, Perlen oder Nähzubehör.
- **Farbcodierung:** Behälter in verschiedenen Farben für unterschiedliche
  Inhalte.
- **Beschriftete Behälter:** „Screws M4“, „Muttern“, „Kabel“ auf der Frontwand –
  erhaben, graviert oder in einer zweiten Farbe.

![Werkstattszene mit mehreren gefüllten Behältern](images/02_werkstatt-szene.jpg)

## Fehlersuche / FAQ

| Symptom | Ursache | Fix |
|---|---|---|
| Behälter ist kleiner als eingestellt | Maße werden auf den druckbaren Bereich des gewählten Druckers begrenzt | Passenden Drucker oder `Custom bed size` mit größerem Bett wählen |
| Text fehlt | Er wäre auf der Frontfläche kleiner als 4 mm Buchstabenhöhe (rote Warnung in der Vorschau) | Text kürzen, Behälter breiter oder Frontwand höher machen oder `label_margin` verkleinern |
| Text ist kleiner als eingestellt | Der Text wird automatisch verkleinert, damit er auf die Frontfläche passt | Behälter breiter oder Frontwand höher machen |
| Text hat keine zweite Farbe | Ein einfarbiger Stil ist gewählt | „Raised text in a second colour“ oder „Flush text in a second colour“ wählen und ein zweites Filament nutzen |
| Behälter liegt nicht in der Plattenmitte | Der Drucker im Bettmenü weicht vom Parameter `printer` ab | An beiden Stellen denselben Drucker wählen |
| `front_height` wirkt nicht | Wert wird auf `height` − 5 begrenzt | `height` erhöhen oder `front_height` verringern |
| Fase fehlt | `chamfer_len` ist 0 | `chamfer_len` erhöhen |
| Fase wird kürzer als eingestellt | Wert wird auf `depth` − `wall` begrenzt | `depth` erhöhen |
| Wand wird dicker als eingestellt | Stapelrand verlangt mindestens 3,0 mm Wand | Mit `stackable` = 1 ist 3,0 mm das Minimum; ein Hinweis steht in der Konsole |
| Stapel sitzt nicht bündig | Behälter haben unterschiedliche Maße oder Wandstärken | `width`, `depth`, `wall` und `stack_lip_h` angleichen |
| Lippe ist niedriger als `stack_lip_h` | Lippe ist durch Boden − 0,4 mm und die Wandhöhe begrenzt | `floor_t` erhöhen |
| Stapel zu locker oder zu stramm | Spiel passt nicht zum Drucker | `stack_clearance` verringern bzw. erhöhen |
| Rillen fehlen an einer Wand | `relief_walls` schließt diese Wand aus, oder die nutzbare Länge ist zu klein | `relief_walls` prüfen, `relief_corner` verkleinern |
| Rillen sind flacher als eingestellt | Tiefe wird auf Wand − 0,4 mm begrenzt | `wall` erhöhen oder `relief_depth` verringern |
| Rillen zu dicht oder zu weit | `relief_count` verteilt sich über den Gesamtumfang | `relief_count` anpassen |
| Behälter löst sich vom Bett | Kleine Auflagefläche bei hohen, schmalen Behältern | Brim im Slicer aktivieren |

## Entwicklungsgeschichte

Das Projekt begann Ende Mai 2026 mit einem parametrischen offenen Behälter
(Schrägfase, niedrige Front) und Bambu-Studio-Dateien für konkrete Einbauplätze
im Wohnmobil. Am selben Tag kam die optionale Stapelfunktion dazu; die Lippe
wurde mehrfach neu entworfen: Jede Schräge an der Lippe verschob das Problem nur
an eine andere Stelle, bis die Lippe rein rechteckig wurde und die Aussparung
auf die Lippenlänge verkürzt wurde. Anfang Juni 2026 folgten die Rillenstruktur
mit drei Profilen sowie die Mindestwand von 3,0 mm für den Stapelrand. Anfang
August 2026 entstanden die sechs Referenzvarianten mit Profilen für den P2S und
die Studio- und Szenenbilder. Ende November 2026 folgten die Beschriftung der
Front (erhaben, graviert, zweifarbig und bündig, zwei Zeilen), die
Druckerpresets A1 und A1 mini und die Platzierung in der Plattenmitte.

Die Bilder in diesem Repository sind Renderings der Modellgeometrie
beziehungsweise daraus abgeleitete Szenenbilder; was in den Behältern liegt
und die Werkstattumgebung sind illustrativ.

![Drei gestapelte Behälter mit Rillenstruktur in Gelb, Beige und Rot](images/08_gestapelt-rillen.jpg)

## Downloads

Print files are intentionally available exclusively on MakerWorld.

👉 MakerWorld-Link: https://makerworld.com/en/models/2867878-stackable-parametric-open-front-storage-bin

Profil: <https://makerworld.com/en/@BetaHydri>

## Lizenz

Dokumentation und Bilder in diesem Repository: © BetaHydri. Das Modell (inkl.
Quellcode) und alle Druckdateien werden ausschließlich über MakerWorld unter
der dort angegebenen Lizenz verteilt. Dieses Repository enthält bewusst keine
Modell-, Quellcode- oder Druckdateien.
