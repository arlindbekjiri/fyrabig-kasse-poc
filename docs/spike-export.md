# Spike: Export des Kassenbuchs nach Banana

## 1. Frage

Kann unser Kassenbuch so exportiert werden, dass Banana es als Buchungen importieren kann, und welche Angaben fehlen uns dafür?

## 2. Was Banana für den Import verlangt

Alle Quellen abgerufen am 10.12.2026.

- Der Import läuft über das Menü «Aktionen > In Buchhaltung importieren». Der Dateityp heisst «Text file with column headers», also eine Textdatei mit Spaltenüberschriften. [1]
- Banana nimmt eine Textdatei mit Tabulator als Trennzeichen oder eine CSV-Datei mit Komma oder Semikolon. Jede Zeile ist ein Datensatz. [2]
- Die erste Zeile enthält die Spaltennamen. Sie müssen genau dem englischen XML-Namen der Spalte in Banana entsprechen. Gross- und Kleinschreibung zählt. [2]
- Das Datum hat das Format JJJJ-MM-TT, zum Beispiel 2026-12-10. Beträge haben einen Dezimalpunkt und kein Tausendertrennzeichen. Der Zeichensatz ist am besten UTF-8. [2]
- Die wichtigsten Spalten für die doppelte Buchhaltung sind `Date`, `Description`, `AccountDebit`, `AccountCredit`, `Amount` und `VatCode`. Jede andere Spalte der Tabelle Buchungen ist auch möglich. [1]
- Die Belegnummer steht in der Spalte `Doc`. Das Beispiel in der Quelle hat die Belegnummern 1 bis 4. [2]
- Die MWST-Codes stehen in einer eigenen Tabelle in der Banana-Datei. Als Codes für den Umsatz ab 1.1.2024 nennt Banana V81, V26 und V38. Dass V26 zu 2.6 Prozent und V38 zu 3.8 Prozent gehört, steht dort nicht ausdrücklich. [3]
- Wie negative Beträge importiert werden, steht in den Quellen nicht. Nicht geklärt.

Quellen:

1. Banana: Import Double-entry transactions in CSV format. https://www.banana.ch/doc/en/node/9947
2. Banana: Import CSV and Text file with columns header. https://www.banana.ch/doc/en/node/9966
3. Banana: Beschreibung der MWST-Codes und Ziffern in der MWST-Abrechnung. https://www.banana.ch/apps/de/node/9722

## 3. Was unser Kassenbuch liefert

- Zeitpunkt des Eintrags (Uhrzeit vom Server)
- Artikel oder Beschreibung, zum Beispiel «Bauernbrot»
- Betrag in Rappen
- MWST-Satz des Artikels (8.1, 2.6 oder 3.8 Prozent)
- Zahlungsart (bar, Karte, TWINT)
- Kennzeichen, ob der Eintrag eine Korrektur eines früheren Eintrags ist
- Beim Tagesabschluss: Soll-Bestand, gezählter Betrag und Differenz mit Grund

## 4. Abgleich

| Angabe in Banana | Unser Feld | Lücke |
|---|---|---|
| `Date` | Zeitpunkt | Wir geben nur das Datum aus, im Format JJJJ-MM-TT. Die Uhrzeit fällt weg. |
| `Doc` | keines | Wir haben keine Belegnummer. Wir können eine laufende Nummer erzeugen. |
| `Description` | Artikel oder Beschreibung | Keine Lücke. |
| `Amount` | Betrag in Rappen | Wir teilen durch 100 und schreiben mit Punkt, zum Beispiel 6.50. |
| `AccountDebit` | Zahlungsart | Uns fehlt die Kontonummer. Bar, Karte und TWINT brauchen wohl verschiedene Konten. Nicht geklärt. |
| `AccountCredit` | keines | Uns fehlt das Ertragskonto. Nicht geklärt. |
| `VatCode` | MWST-Satz | Wir haben den Satz, nicht den Code. Banana nennt V81, V26 und V38 als Umsatz-Codes. Die Zuordnung zu 2.6 und 3.8 Prozent steht dort nicht ausdrücklich. |
| keine eigene Spalte gefunden | Kennzeichen Korrektur | Ob eine Korrektur als negativer Betrag importiert wird, ist nicht geklärt. |
| keine eigene Spalte gefunden | Tagesabschluss mit Differenz | Eine Kassendifferenz braucht ein eigenes Konto. Nicht geklärt. |

## 5. Fazit

Ja, ein Import ist grundsätzlich möglich. Wir nehmen die Textdatei mit Tabulator, wie in Quelle 1. Im PoC exportieren wir die Spalten `Date`, `Doc`, `Description`, `AccountDebit`, `AccountCredit`, `Amount` und `VatCode`. Als MWST-Codes nehmen wir V81, V26 und V38 aus Quelle 3. Nur die Kontonummern sind im PoC Fantasiewerte.

Im Pitch sagen wir ehrlich: Wir haben den Import noch nicht in Banana getestet. Offen sind die Kontonummern, die Zuordnung der Codes V26 und V38 zu den Sätzen, die Korrekturen und die Kassendifferenzen. bexio und Abacus haben wir nicht geprüft.

## 6. Offene Fragen an einen Treuhänder

1. Welche Kontonummern verwenden Sie für Kasse, Karte, TWINT und den Ertrag?
2. Verwenden Sie V26 für 2.6 Prozent und V38 für 3.8 Prozent?
3. Ist der Betrag mit oder ohne MWST anzugeben?
4. Wollen Sie jeden Verkauf einzeln oder eine Summe pro Tag, Zahlungsart und MWST-Satz?
5. Wie sollen Korrekturen aussehen, als negativer Betrag oder als Buchung mit vertauschten Konten?
6. Auf welches Konto buchen Sie Kassendifferenzen?
