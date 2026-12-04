# DammZahlen

Mathe-Legetafel für Klasse 1 und 2 – für interaktive Tafeln (CTOUCH, Clevertouch …) und Tablets,
im Aussehen von [DammBoard](https://github.com/Teyro/DammBoard). Ausgerichtet am
[Bildungsplan Grundschule Mathematik Hamburg 2022](https://www.hamburg.de/resource/blob/122898/35b9d1599f2fa43cc76f979697addfe3/mathematik-gs-2022-data.pdf):
Zahlvorstellung bis 100, Kraft der Fünf, Zehner- und Hunderterübergang, Zahlzerlegung.

Die Lehrkraft legt Material auf die Tafel, die Kinder schieben, wenden und legen.

## Funktionen (0.1)

- **Zehnerfeld, Zwanzigerfeld, Hunderterfeld** mit Fünferstruktur; Plättchen rasten in die Felder ein
- **Wendeplättchen** rot/blau – antippen wendet; Vorrat links: herausziehen, zurücklegen = weg.
  Blau hat zusätzlich einen hellen Ring (auch bei Farbschwäche unterscheidbar)
- **Doppeldecker-Linienbus**: unten 10, oben 10 Plätze (je 5 + 5), Kinder einsteigen lassen
- **Rechenrahmen** 20 und 100 (Kugel antippen schiebt), **Zahlenstrahl** 0–20 / 0–100 mit Marke, **Rechenstrich**
- **Zehnerübergang zum Zuschauen**: Schritt für Schritt erst bis zum vollen Zehner, dann der Rest –
  mit Plättchen, Sprüngen am Rechenstrich und der Rechnung (auch Minus und Hunderterübergang)
- **Rechnung automatisch**: unter jedem Feld „8 + 5 = 13“, am Bus „unten 3 · oben 2 · zusammen 5“
- **Blitzblick**: kurz zeigen, dann zudecken – „Wie viele?“
- **Kindermodus** (optional mit PIN): Kinder können nur schieben und wenden; „Zurücksetzen“ stellt die Aufgabe wieder her
- Stift, Karten mit Aufgaben, mehrere Seiten, Rückgängig; mehrere Finger gleichzeitig (Partnerarbeit)
- Die Tafel wird still auf dem Gerät gesichert. **Keine Namen, keine Lernstände, kein Konto.**
- Automatische Updates aus den GitHub-Releases (nur mit derselben Signatur)

## Neu in 0.2

- **Stellenwert**: Stellentafel Z | E mit Zehnerstangen und Einerwürfeln aus dem Vorrat; ab 10 Einern „10 E → 1 Z“ (bündeln),
  Zehnerstange antippen tauscht sie in 10 Einer (entbündeln); darunter „3 Z 5 E = 35“
- **Zahlenhaus** und **Zahlenmauer** zum Ausfüllen über einen großen Ziffernblock; Vorgaben der Lehrkraft sind fest
- **Aufgaben erzeugen**: Plus, Minus, Ergänzen, Verdoppeln, Halbieren, gemischt – bis 10, 20 oder 100, mit oder ohne
  Zehnerübergang, optional mit Feld zum Legen; „Prüfen“ zeigt grün/rot und „5 von 6 richtig“
- **Vorlagen**: fertige Beispiele, eigene Vorlagen auf dem Board und in einem geteilten Ordner (für alle Boards)
- Material-Panel mit Vorschaubildern, Menü beim Antippen eines Materials (füllen, leeren, wenden, verdoppeln, entfernen)
- Fehlerbehebungen: kein doppeltes Greifen mit zwei Fingern, Blitzblick überlagert sich nicht, Sichern beim Verlassen der App

## Geplant

0.3 Rechengeld, Lernuhr, Lineal, Einmaleins-Punktefeld, weitere Szenen (Fähre, U-Bahn, Eierkarton …) ·
0.4 Geobrett, Spiegeln, Tangram, Strichliste und Diagramm, Würfel

## Lizenz

Freie Software unter der **GNU GPL v3** (siehe `LICENSE`).
Schrift: **Grundschrift** von Christian Urff (www.urff.info), Lizenz [CC BY 3.0](http://creativecommons.org/licenses/by/3.0/).

## Installieren über F-Droid

Alle Damm-Apps gibt es im eigenen F-Droid-Repo – mit automatischen Updates:
**https://teyro.github.io/damm-fdroid/** (Anleitung und QR-Code).
In F-Droid unter *Einstellungen → Paketquellen → +* diese Adresse eintragen:
`https://teyro.github.io/damm-fdroid/repo?fingerprint=db7f158b6eb2c7eb17e79aa4a9ae0e9487c3c2228fe7de60b37a1979408c0604`
