# STAND

Zuletzt aktualisiert: 29.11.2026

## Was es gibt
- Businessplan C (freigegeben): `docs/businessplan-c-apps.md`, lebende Fassung im [Claude Doc](https://claude.ai/artifact/6CxTDcxTqZ2UaHCa87SMAY)
- Leitfaden aus „Rechenfreunde“: `docs/leitfaden-ios-app-store.md`
- Entwurf Nebentätigkeitsanzeige: `docs/nebentaetigkeit/anzeige-entwurf.md`
- Nischenrecherche App 1: `docs/recherche/nischen-app-1.md` (Empfehlung: Offline-Protokoll-App)
- App 1 (Diktiergerät mit Protokollausgabe): **beendet am 29.11.2026**, Begründung `docs/app1-protokoll/benchmark.md`. Lastenheft, Spezifikation und Code-Anfang (`apps/Protokoll/`) bleiben erhalten.
- Kandidaten für die nächste App: `docs/recherche/kandidaten-naechste-app.md`
- **Neue App 1: Sauerteig-Playbook.** Projektordner `apps/Sauerteig/`, Marktrecherche `reports/Sauerteig Playbook Marktrecherche.md`, Look & Feel „Linolschnitt“ `docs/app-sauerteig/look-and-feel.md` (für gut befunden 29.11.2026)
- Ideenliste mit Bewertungsfilter und Idee 8: `docs/ideen/uebergabe-app-und-geschaeftsideen.md`, Begleitdokument im [Claude Doc „App- und Geschäftsideen“](https://claude.ai/artifact/D4C315Tm8VynTba1EqnPoa)

## Fokus (entschieden 19.11.2026)
**Plan C hat Vorrang.** Idee 8 ruht, bis ARRI der Nebentätigkeit zugestimmt hat. Danach prüfen 5–8 Bedarfsgespräche die Idee, noch ohne Code. Entscheidungsgrundlage:

Laut `docs/ideen/uebergabe-app-und-geschaeftsideen.md` hat Christian am 17.11.2026 **Idee 8 (OEM-Forecast- und Materialrisiko-Plattform, B2B-Web-Software)** gewählt. Am 19.11.2026 wurde **Plan C (kleine iPhone-Apps)** freigegeben. Beides parallel widerspricht der eigenen Regel „eine Idee für 8 Wochen“.

| | Plan C: iPhone-Apps | Idee 8: OEM-Plattform |
|---|---|---|
| Weg zu 1.000 €/Woche | ca. 1.000 Abonnenten à 4,99 €/Monat (Massenmarkt, schwer planbar) | z. B. ca. 11 Firmenkunden à 400 €/Monat (Annahme, Preis ungeprüft) |
| Nähe zu ARRI | gering | **hoch**: Idee stammt aus dem ARRI-Einkaufsalltag. Interessenkonflikt, § 69b UrhG, Zustimmung von ARRI unsicher |
| Haftung beim Einstellen | gering (Apple verkauft) | höher: Kundenverträge, Auftragsverarbeitung (Art. 28 DSGVO), Kundendaten, Verfügbarkeit |
| Zeitbedarf | Testen und Freigaben | Kundengespräche (5–8), Vertrieb, Support während der Arbeitszeit der Kunden |
| Lernziel iOS | ja | eher Web |

## Entwicklungsumgebung
- Mac: Xcode 27.2 (Angabe von Christian, 19.11.2026). Damit ist die Voraussetzung aus dem Leitfaden erfüllt (Xcode 16+, synchronisierte Ordnergruppen).
- Remote Control: Der Ordner „Claude“ auf Mac.fritz.box wird Cloud-Sitzungen nicht angeboten (Grund unbekannt). Bauen und Testen deshalb auf dem Mac.

## Stand bei Apple
- Noch keine App für dieses Projekt angelegt.
- Testgerät: iPhone 15 Pro oder neuer mit iOS 26+ (Angabe von Christian, 19.11.2026).
- Entwicklerkonto: dasselbe wie bei „Rechenfreunde“, als Händler mit Christians Privatadresse (19.11.2026). Die Jahresgebühr ist damit schon bezahlt.
- Hinweis: Apple zeigt die Händlerdaten (Adresse, Telefon, E-Mail) in der EU auf jeder Produktseite an, nach Art. 30/31 DSA. Wer die Privatadresse nicht zeigen will, kann vor App 1 auf eine ladungsfähige Geschäftsadresse wechseln. Entscheidung offen, nicht dringend.

## Nächste Schritte
1. **Claude:** Lastenheft für das MVP Sauerteig-Playbook.
2. **Christian:** Schreibtischprüfung Stufe 0 (Store-Einträge, Bewertungen, Google Trends, Visual-Intelligence-Test) und Markenprüfung des Namens.
3. **Christian:** Repo lokal holen (`git clone` bzw. `git pull`).
4. **Claude:** nach der Freigabe Pflichtenheft und Xcode-Projekt unter `apps/Sauerteig/`.

## Zurückgestellt
- Steuerberater (19.11.2026): erst bauen, dann klären.
- Nebentätigkeit: Christian klärt das selbst (19.11.2026). Bis dahin gilt: kein Gewerbe anmelden, nichts im App Store veröffentlichen, keine Einnahmen. Ob schon die private Entwicklung ohne Einnahmen unter die Klausel fällt, ist **nicht belegt** und hängt vom Wortlaut ab.

## Offene Punkte
- Gewerbe: Erst nach der Zustimmung von ARRI anmelden.
- Website: Das Webhosting bei Hostinger (Webspace für Impressum, Datenschutz, Support) endet am 21.02.2027 ohne Verlängerung. Apple verlangt Support- und Datenschutz-URL dauerhaft, deshalb vor der ersten Einreichung klären.
- E-Mail für alle Apps: `support@gerland-solutions.com` (App Store Connect, Support-Button, DSA), `kontakt@gerland-solutions.com` (Impressum, Website).
- Name der ersten App: Christian hat am 19.11.2026 „Rechenfreunde“ bestätigt, der Skill „App-Entwicklung E-Mail“ nennt „Lernfreunde“. Bitte klären.

## Nützliche Befehle
Siehe `docs/leitfaden-ios-app-store.md`, Abschnitt „Befehle“.
