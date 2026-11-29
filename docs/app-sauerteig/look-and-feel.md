# Look & Feel: Sauerteig-Playbook („Linolschnitt“)

Stand: 29.11.2026 · Status: von Christian für gut befunden („gefällt mir gut“) · Entwürfe: [Artifact „Look & Feel Sauerteig“](https://claude.ai/artifact/L5LkECkfr7pKY9vvLYR7UF) (privat, Quellen gesichert in `entwuerfe/`)

## Leitidee
**„Gedruckt von Hand, gelesen mit Ruhe.“** Der Linolschnitt lebt nur in Illustrationen, Stempeln und Akzenten. Die Oberfläche bleibt still: Papier, viel Luft, eine Sache pro Screen. Ziel: gesund, clean, eigenständig. Die App soll sich anfühlen wie etwas, das man für sich und die Familie tut.

## Farben

| Token | Hell | Dunkel | Verwendung | Kontrast (WCAG) |
|---|---|---|---|---|
| `paper` | #FAF7F0 | #141A2E | Grund | – |
| `ink` | #2B3A67 | #EDE7DA | Text, Hauptdruck | 10,3 : 1 · 14,0 : 1 |
| `inkSub` | #5B6488 | #A9B2D6 | Nebentext | 5,4 : 1 (auf Karte 4,55) · 8,2 : 1 |
| `poppy` | #D9583B | #F08A6C | „Jetzt“-Akzent, nur Flächen und große Schrift | 3,6 : 1 (nicht für kleinen Text) · 7,0 : 1 |
| `poppyText` | #B4442B | #F08A6C | Buttons, Links, aktiver Tab | 5,2 : 1, Weiß darauf 5,5 : 1 |
| `poppyOnCard` | #9A3722 | #F08A6C | kleiner Akzenttext auf Weizen-Karte | #B4442B dort nur 4,33 : 1 → abgedunkelt |
| `wheat` | #E9C46A | #E9C46A | Erfolg, Stempel | Indigo darauf 6,6 : 1 |
| `card` | #F3E3B6 | #1E2640 | hervorgehobene Karte | – |
| `line` | #E3DCCB | #2E3858 | Trennlinien | – |

Kontraste mit der WCAG-Formel berechnet (relative Leuchtdichte). Fließtext braucht mindestens 4,5 : 1.

## Schrift
- **Titel:** Fraunces, eine Serif mit Charakter. Lizenz: SIL Open Font License, darf in Apps eingebettet werden. Vor der Nutzung den Lizenztext prüfen und beilegen.
- **Text:** SF Pro (System), mit Dynamic Type bis zur größten Stufe.

## Vier Regeln
1. **Ruhe vor Reiz:** eine Aufgabe pro Screen, große Schrift, viel Papier.
2. **Druck nur im Bild:** Körnung und Schnittkanten nur in Illustrationen und Stempeln, nie in Buttons oder Text.
3. **Ein Akzent:** Mohn markiert, was jetzt dran ist, höchstens einmal pro Screen.
4. **Stempel statt Punkte:** Jeder geschaffte Schritt füllt den Backpass. Kein Konfetti, keine Ranglisten, keine Streaks.

## Do / Don't
- **So ja:**
  - Eigene Linolschnitt-Motive: Laib, Glas mit Gummiband, Hände, Ähre, Mond
  - Flache Flächen mit sichtbaren Schnittkanten
  - Fotos nur vom eigenen Teig
  - Du-Form, beruhigende Sätze („Das ist normal.“)
- **So nicht:**
  - Braun, Holz, Rustikal-Look
  - Weizen-Clipart, Stockfotos
  - KI-Farbverläufe, dunkle Tech-Optik
  - Punkte, Streaks, Konfetti, Abo-Popups
  - Ob die Konkurrenz wirklich so aussieht, ist nicht systematisch geprüft. Christian prüft es beim Store-Check (Stufe 0).

## Screens (Entwurf)
1. **Heute:** nächster Schritt mit Zeit und „Erledigt“, danach die Folgeschritte mit Nacht-Symbol, Starter-Kurzinfo, Einstieg in die Diagnose
2. **Starter, Tag 4 von 14:** Glas mit Gummiband, Erwartung („ruht, das ist normal“), Backpass mit 14 Tagen, nächstes Füttern
3. **Backplaner:** Zielzeit, Küchentemperatur, Nachtruhe, Zeitleiste rückwärts gerechnet
4. **Lernpfad:** Spuren Weizen-Mischbrot und Roggen, Video-Lektion mit Praxisaufgabe, Kapitel mit Stempelstatus
5. **Diagnose:** Frage für Frage mit Linolschnitt-Vergleichsbildern, Protokolldaten fließen mit ein

## Illustrationen
In `illustrationen/` liegen SVGs: Laib mit Ähre, Starterglas, Mond und 4 Stempel. Der Linolschnitt-Effekt (Kantenwelle und Druckkorn) ist ein SVG-Filter. Für die App werden die Motive als **PDF-Vektoren mit eingebranntem Effekt** exportiert, weil Xcode keine SVG-Filter rendert. Das ist eine Ableitung, beim ersten Export prüfen.

## SwiftUI-Umsetzung
- Farben als Color Sets im Asset-Katalog, jeweils mit Hell- und Dunkel-Variante, Namen wie die Tokens oben
- Fraunces einbetten (`UIAppFonts` in der Info.plist), Text in SF Pro mit Dynamic Type
- Illustrationen und Stempel als PDF-Assets mit „Preserve Vector Data“
- Stempel-Animation: kurze Skalierung mit Federung plus `sensoryFeedback`
- Keine externen Bibliotheken (Leitfaden)
