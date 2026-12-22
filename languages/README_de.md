# NebenkostenLuchs — Nebenkostenabrechnung prüfen

**Die Nebenkostenabrechnung in Minuten prüfen – Einspruchsbrief inklusive.**

[English](../README.md) | [中文](README_zh.md) | Deutsch | [Español](README_es.md) | [日本語](README_ja.md) | [Français](README_fr.md)

NebenkostenLuchs ist eine Chrome-/Edge-Erweiterung (Manifest V3), die deine Nebenkostenabrechnung direkt im Browser prüft: 31 Regelprüfungen mit Rechtsbezug, live neu berechnete Kostenanteile, die Einwendungsfrist ab Eingang der Abrechnung, Benchmark- und Vorjahresvergleich sowie ein bearbeitbarer Einspruchsbrief als PDF. Wohnungen, Abrechnungen, Briefe und Berichte bleiben auf deinem Gerät. Kein Konto, kein Upload, keine Telemetrie.

## Funktionen

- **Prüfung in drei Schritten** – Abrechnungskopf, Kostenpositionen, Heizung & CO₂. Anteil und Ergebnis werden live neu berechnet; ein PDF-Import (Pro) kann Kopfwerte und Kostenpositionen aus einer textbasierten Abrechnung vorbefüllen.
- **Abrechnungskopf** – Wohnung, Abrechnungszeitraum, Tag des Eingangs, Wohnfläche und Gebäudefläche, angerechnete Vorauszahlungen (oder monatliche Vorauszahlung), Nachzahlung oder Guthaben, ausgewiesene Gesamtkosten, Rechnungsdatum und Notiz.
- **Kostenpositionen** – eine Zeile pro Position auf der Abrechnung: Kostenart aus dem BetrKV-Katalog (oder aus dem Wortlaut erkannt), Originalbezeichnung, Gesamtkosten, Umlageschlüssel (Fläche, Verbrauch, Personen, Wohnungen, sonstige, nicht angegeben), dein Anteil und ob die Kosten im Mietvertrag vereinbart sind.
- **Heizung & Warmwasser** – getrennte oder gemeinsame Zeilen, in der Abrechnung genannter Verbrauchsanteil, ob nach Verbrauch abgerechnet wurde, ob die monatliche Verbrauchsinformation ankam und ob die Zähler fernauslesbar sind.
- **CO₂** – Heizenergie, Gebäudeemissionen (kg CO₂/m²/Jahr), CO₂-Gesamtkosten und der in der Abrechnung genannte Vermieteranteil.

## Die 31 Regelprüfungen

Jeder Befund nennt die Regel und den Rechtsbezug, erklärt die Bedeutung und was du tun kannst.

- **Formelles und Rechnerisches (F01–F09)** – Zeitraum länger oder kürzer als 12 Monate, Abrechnung nach Ablauf der 12-Monats-Frist des § 556 Abs. 3 BGB zugegangen, Vorauszahlungen passen nicht zum Monatsbetrag, Summe der Positionen weicht von den Gesamtkosten ab, Flächenanteil falsch berechnet, Ergebnis folgt nicht aus den eigenen Zahlen, fehlende Angaben, Eingangsdatum fehlt oder ist nur ungefähr.
- **Kostenarten (K01–K07)** – nicht umlagefähige Kosten wie Hausverwaltung, Instandhaltung, Bankgebühren und Mietausfall (§ 1 Abs. 2 BetrKV), „sonstige Betriebskosten“, die der Mietvertrag nicht abdeckt (§ 2 Nr. 17 BetrKV), unbekannte Kostenarten, Kabel-TV-/Breitbandgebühr für Tage nach dem 30. Juni 2024 (§ 2 Nr. 15 BetrKV), Hauswart-Zeile mit Reparaturarbeiten, derselbe Posten doppelt, keine Heizungszeile gefunden.
- **Umlage (V01–V04)** – messbare Kosten nur nach Fläche umgelegt (§ 556a Abs. 1 BGB), Gebäudefläche gegenüber dem Vorjahr um mehr als 10 % verändert, Wohnfläche in der Abrechnung weicht vom Mietvertrag ab, Umlageschlüssel gegenüber dem Vorjahr geändert.
- **Heizung (H01–H04)** – Verbrauchsanteil außerhalb der 50–70 % des § 7 Abs. 1 HeizkostenV, Abrechnung nicht nach Verbrauch (15 %-Kürzung nach § 12 Abs. 1 HeizkostenV), keine monatliche Verbrauchsinformation (3 %-Kürzung), Zähler nicht fernauslesbar (3 %-Kürzung für Zeiträume bis in 2027).
- **CO₂ (C01–C03)** – CO₂-Aufteilung für dein Gebäude nach dem CO2KostAufG, zu niedriger Vermieteranteil an den CO₂-Kosten oder nicht prüfbare Aufteilung, weil der Emissionswert fehlt.
- **Benchmark und Vorjahr (B01–B04, Pro)** – eine Kostenart oder die Gesamtkosten über dem bundesweiten Durchschnitt des DMB-Betriebskostenspiegels, Kostenveränderungen gegenüber dem Vorjahr oder keine Vorjahresabrechnung zum Vergleichen.

## Befunde und Beträge

- **Feste Beträge** sind zu viel berechnet oder nicht mehr geschuldet (zum Beispiel nicht umlagefähige Kosten, Kabel-TV nach dem 30. Juni 2024, ein falsch berechneter Flächenanteil oder ein zu niedriger CO₂-Vermieteranteil).
- **Mögliche Kürzungen (Schätzung)** sind prozentuale Kürzungen nach der HeizkostenV und ausdrücklich als Schätzung gekennzeichnet, nicht als Zusage.
- **Hinweise** erklären die CO₂-Aufteilung und andere Zusammenhänge, ohne Geld zurückzufordern.
- Jeder Befund sagt, **was er bedeutet** und **was du tun kannst**. Befunde, die als Auffälligkeit mit Betrag gelten, sind für den Einspruchsbrief vorausgewählt; alle anderen geeigneten Befunde kannst du einzeln anhaken, reine interne Hinweise bleiben außen vor.
- **So wurden die Beträge berechnet** – Flächenanteil, Vorauszahlungen und Ergebnis werden unter den Befunden als Formel gezeigt.

## Einwendungsfrist

- Ab dem Tag, an dem die Abrechnung bei dir eingegangen ist: 12 Monate (§ 556 Abs. 3 BGB), Feiertage des gewählten Bundeslands werden berücksichtigt.
- Die Übersicht zeigt je Abrechnung einen Countdown und unterscheidet abgelaufen, heute fällig, vorläufig (ungefähres Eingangsdatum) und fehlendes Eingangsdatum.
- **Browser-Erinnerungen 30, 7 und 1 Tag vor der Frist** (lokale tägliche Prüfung, kein Netzwerk). Pro exportiert die Frist zusätzlich als Kalenderdatei (`.ics`) mit Erinnerung.
- Abrechnungen laufen durch **Entwurf → Geprüft → Einspruch gespeichert → Erledigt**; beim Erledigen kann eine Notiz ergänzt werden.

## Dokumente

Alle drei Dokumente werden lokal mit pdf-lib erzeugt, verwenden formelles Deutsch, tragen kein Branding und lassen sich vor dem Export in der Vorschau bearbeiten.

- **Einspruchsbrief (PDF)** – listet die ausgewählten Befunde mit der Bitte, jede Position zu streichen, zu korrigieren oder zu erläutern, dazu deine Angaben und die Vermieteradresse sowie eine Frist zur Korrektur (14 Tage voreingestellt). Bei einer Nachzahlung ist ein Absatz zur **Zahlung unter Vorbehalt** standardmäßig enthalten und lässt sich ausschalten; eine Belegeinsicht-Anfrage kann ergänzt werden. Nach dem Export steht die Abrechnung auf „Einspruch gespeichert“.
- **Belegeinsicht-Anfrage (PDF)** – bittet um die Originalrechnungen und Verträge zu den ausgewählten Kostenarten.
- **Prüfbericht (PDF)** – dein Prüfergebnis mit allen Befunden, ihrer Bedeutung und einem Vorschlag zum Vorgehen.

## Benchmark und Vorjahresvergleich (Pro)

- Kosten pro m² und Monat im Vergleich zum bundesweiten Durchschnitt des **DMB-Betriebskostenspiegels 2024** – ein statistischer Durchschnitt, keine rechtliche Obergrenze.
- Position für Position im Vergleich zur Vorjahresabrechnung derselben Wohnung: Anstiege pro m² und Monat, neue Positionen und weggefallene Positionen.
- Für den Vergleich trägst du die Abrechnung des Vorjahres für dieselbe Wohnung ein.

## PDF-Import (Pro)

- Liest **textbasierte PDF-Abrechnungen** im Tab der Erweiterung mit dem mitgelieferten pdf.js; gescannte Bilder ohne Textebene werden nicht verarbeitet, die Zahlen trägst du dann von Hand ein.
- Zeigt die gefundenen Kopfwerte und Kostenpositionen jeweils mit einer Sicherheitsstufe. **Nichts wird übernommen, bis du bestätigst**; vor dem Ersetzen vorhandener Werte gibt es einen Hinweis.
- Das Eingangsdatum wird bewusst **nicht** aus dem PDF gelesen – trag den Tag ein, an dem der Brief in deinem Briefkasten lag.

## Wohnungen, Einstellungen und Daten

- **Wohnungen** – Name, Adresse, Adresse von Vermieter/Verwaltung, Bundesland, monatliche Vorauszahlung; die Historie ist nach Wohnung gruppiert.
- **Einstellungen** – Oberflächensprache (automatisch oder eine von sechs), Frist-Erinnerungen an/aus, Bundesland, dein Name und deine Adresse für Briefe, Wohnungen, Datenverwaltung.
- **Historie** – alle Abrechnungen je Wohnung mit Status, Zeitraum und Ergebnis sowie die Vorjahrestabelle.
- **Backup** – alle Daten als JSON exportieren und auf einem anderen Gerät oder nach einer Neuinstallation wieder importieren; „Alle Daten löschen“ entfernt alles außer deiner Lizenz.
- **Sechs Oberflächensprachen** – Englisch (Standard), Deutsch, Spanisch, Französisch, Japanisch und Chinesisch. Briefe und Berichte bleiben deutsch.

## Datenschutz & Berechtigungen

| Berechtigung | Zweck |
|---|---|
| `storage` | Wohnungen, Abrechnungen, Einstellungen, deine Angaben für Briefe, Erinnerungs- und Lizenzstatus lokal speichern |
| `unlimitedStorage` | Größere lokale Abrechnungsdatensätze, Kostenpositionen und gespeicherte Texte |
| `alarms` | Tägliche lokale Prüfung anstehender Einwendungsfristen für Browser-Erinnerungen |
| `notifications` | Lokale Browser-Benachrichtigung 30, 7 und 1 Tag vor einer Einwendungsfrist |
| `https://api.annmax1983.com/*` | Nur Lizenz-Aktivierung und -Prüfung |

- Keine Content-Scripts, kein Zugriff auf besuchte Seiten, keine Berechtigungen für `tabs`, `scripting` oder `downloads`.
- Keine Analyse, keine Telemetrie, kein Konto. Die kostenlosen Funktionen lösen keine Netzwerkanfrage aus.
- Kein Remote-Code: alle Skripte, `pdf-lib` und `pdf.js` sind im Paket enthalten (CSP `script-src 'self'`).

## Free vs Pro

- **Free** – 1 Wohnung und 1 Abrechnung mit allen Regelprüfungen, Rechtsbezügen, Beträgen, Fristen, Browser-Erinnerungen sowie JSON-Backup zum Exportieren und Importieren.
- **Pro** – unbegrenzt viele Wohnungen und Abrechnungen, PDF-Import für textbasierte Abrechnungen, Benchmark- und Vorjahresvergleich, Einspruchsbrief, Belegeinsicht-Anfrage und Prüfbericht als PDF sowie Kalenderexport (`.ics`). Einmalige Lizenz, kein Abo.

Die Lizenz wird höchstens alle zwei Stunden geprüft. Ohne Lizenzschlüssel erfolgt keine Netzwerkanfrage; ist der Lizenzserver nicht erreichbar, arbeitet eine nicht abgelaufene gecachte Lizenz weiter.

## Build und Tests

```bash
npm install
npm test                  # node --test tests/*.test.mjs
npm run locales           # die sechs Locales prüfen (Keys, Platzhalter, Längen)
npm run pages             # index.html und privacy-policy.html aus tools/templates/ neu bauen
npm run build             # minifizieren, prüfen und das publish-Zip schreiben
node tools/shoot.js       # Store-Screenshots und promo.png aus der echten Arbeitsseite
```

`npm run build` verweigert das Paket, wenn Versionen auseinanderlaufen, eine im Manifest oder einer Seite referenzierte Datei fehlt, einem Locale ein Key fehlt oder ein in HTML/JS genutzter `data-i18n`-Key keine Nachricht hat.

## Bekannte Grenzen

- Die Dokumente (Einspruchsbrief, Belegeinsicht-Anfrage, Prüfbericht) sind unabhängig von der Oberflächensprache deutsch.
- Der PDF-Import verarbeitet nur textbasierte PDFs; für Scans gibt es kein OCR.
- Prozentuale Kürzungen (15 % und 3 %) sind Schätzungen, der Benchmark ist ein statistischer Durchschnitt und keine rechtliche Obergrenze.
- Desktop-Chrome und Microsoft Edge (Manifest V3, Chrome 116+). Nicht mit Google oder Microsoft verbunden.
- NebenkostenLuchs hilft beim Prüfen einer Nebenkostenabrechnung und beim Vorbereiten von Schreiben; es ist keine Rechtsberatung und ersetzt keine Prüfung durch einen Mieterverein oder einen Anwalt. Prüfe deinen Mietvertrag und hole Rat ein, bevor du Zahlungen zurückhältst.

Weitere Tools und Support: https://annmax1983.com/extensions/nebenkostenluchs
