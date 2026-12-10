# Risiken und Planung

Fyrabig Kasse, M245 PoC-Projekt, Klasse 5IA23b, BBW Berufsbildungsschule Winterthur.
Team: Arlind Bekjiri, Dion Lecaj, Ali Olayan, Fabian Camenisch.
Erste Fassung, Stand 10.12.2026.

## 1 Projektbeschreibung

Problem: Kleinstbetriebe mit Laden kassieren tagsüber mit einer einfachen Kasse oder dem Handy und tippen die Umsätze abends ein zweites Mal ins Kassenbuch oder in Excel. Das kostet Zeit (unsere Annahme: 15 bis 30 Minuten pro Tag) und führt zu MWST-Fehlern. Ein Kassenbuch in Excel lässt sich ausserdem unbemerkt ändern.

Zielgruppe: Einzelfirmen und Kleinst-KMU in der Deutschschweiz mit Laden oder Stand, 1 bis 3 Personen, viele Barzahlungen. Zum Beispiel Cafés, Coiffeursalons, Hofläden, Kioske und Marktstände.

Lösung: Eine Kassen-App im Browser für Tablet und Smartphone. Jeder Verkauf steht sofort im Kassenbuch, mit dem MWST-Satz des Artikels. Einträge lassen sich nicht still ändern, eine Korrektur ist ein neuer Eintrag und der alte bleibt sichtbar. Der Tagesabschluss führt Schritt für Schritt durch den Kassensturz. Der Treuhänder bekommt die Daten als Export.

Rollen im Team (wie in Aufgabe 8):

- Arlind Bekjiri: Produkt und Fachlichkeit (Kassenbuch-Regeln, MWST)
- Dion Lecaj: Lead Developer (Architektur, Backend, CI/CD)
- Ali Olayan: UX und Design (Kassen-Oberfläche, Nutzertests)
- Fabian Camenisch: Business und Pitch (Preise, Gespräche mit Ladeninhabern, Präsentation)

Was der Prototyp beweisen soll: Die Kernidee funktioniert technisch. Ein Verkauf wird zu einem Kassenbucheintrag, den niemand still ändern kann. Der Tagesabschluss rechnet Soll-Bestand und Differenz richtig. Die Daten lassen sich für den Treuhänder exportieren. Der Prototyp läuft öffentlich im Netz und arbeitet nur mit Fantasiedaten.

Ausgangslage: Der Prototyp aus Aufgabe 9 (https://fyrabig-kasse.vercel.app) ist eine einzelne HTML-Seite. Sie hat keinen Server, keine Datenbank und speichert nichts. Im PoC bauen wir die Teile wirklich, die dort nur gezeigt werden.

Nicht im PoC: Login, echte Zahlungen mit TWINT und Karte, Offline-Betrieb, Treuhänder-Zugang, Abo und Add-ons, digitale Quittung per QR-Code, mehrere Kassen.

## 2 Risikotabelle

Wahrscheinlichkeit und Auswirkung sind mit tief, mittel oder hoch bewertet. Die Tabelle ist nach Priorität sortiert: hohe Wahrscheinlichkeit und hohe Auswirkung zuerst.

| Nr. | Risiko | Wahrscheinlichkeit | Auswirkung | Massnahme |
|---|---|---|---|---|
| 1 | Zu wenig Zeit. Für Aufgabe 12 gibt es nur den 11.12. und den 18.12., und am 11.12. ist ausserdem der Pitch-Tag von Note 1. Danach folgen die Festtage bis zur Abgabe von Aufgabe 13 am 08.01. | hoch | hoch | Umfang auf die drei kritischen Umsetzungspunkte beschränken. Alles andere ist ausdrücklich nicht im PoC. Aufgaben schon heute verteilen und einen Teil ausserhalb des Unterrichts erledigen. |
| 2 | Nur wenige im Team verstehen den Code. Das Backend liegt bei einer Person, und jede Person muss im 1:1 Check ohne Internet und ohne KI erklären können, was im Projekt passiert. | hoch | hoch | Jede Person baut mindestens ein Stück echten Codes (siehe arbeitsweise.md). Jeder Pull Request wird von einer anderen Person gelesen, und die Autorin oder der Autor erklärt ihn kurz. Einmal pro Woche erklärt jemand dem Team ein Stück Code ohne KI. |
| 3 | Der Änderungsschutz im Kassenbuch gelingt nur in der App. Die Datenbank würde Ändern und Löschen trotzdem erlauben, und die Uhrzeit käme vom Gerät statt vom Server. | mittel | hoch | Änderungsschutz in der Datenbank erzwingen (Ändern und Löschen verboten), nicht nur in der App. Uhrzeit vom Server setzen. Ein automatischer Test versucht zu ändern und zu löschen und muss scheitern. |
| 4 | Falsche Beträge bei MWST und Rundung. Wir kennen die Rundungsregel für 8.1, 2.6 und 3.8 % noch nicht sicher, und Kommazahlen rechnen ungenau. | mittel | hoch | Beträge als ganze Rappen speichern, nie als Kommazahl. Rundungsregel schriftlich festlegen und mit Testfällen absichern, bevor die Oberfläche gebaut wird. |
| 5 | Der Soll-Bestand im Kassensturz stimmt bei Sonderfällen nicht, zum Beispiel bei Korrektur, Einlage oder Entnahme. In den Nutzertests haben wir nur den einfachen Fall geprüft. | mittel | hoch | Testfälle aus Aufgabe 9 übernehmen (Soll 412.50, gezählt 407.50, Differenz minus 5.00) und je einen Fall mit Korrektur, Einlage und Entnahme dazu. Die erste Zählung wird sofort gespeichert, damit keine Differenz wegtippbar ist. |
| 6 | Das Deployment scheitert. Bisher haben wir nur statische Seiten veröffentlicht (Prototyp und Pitch auf Vercel), noch nie eine App mit Datenbank. | mittel | hoch | In der ersten Lektion von Aufgabe 12 eine minimale Version mit Datenbank öffentlich veröffentlichen, bevor Funktionen dazukommen. Der PoC läuft nur mit Fantasiedaten. Schweizer Hosting ist Sache nach dem PoC. |
| 7 | Das Internet fällt im Laden aus, und eine Kasse im Browser kann dann nicht mehr verkaufen. Niemand im Team hat bisher einen Offline-Betrieb gebaut. | mittel | hoch | Im PoC nicht umgesetzt. Im Pitch und im PoC-Fazit nennen wir es ehrlich als offenes Risiko und beschreiben, wie wir es später lösen würden (Verkäufe lokal zwischenspeichern). |
| 8 | Der Export passt nicht zu bexio, Banana oder Abacus. Wir haben deren Importformate noch nicht geprüft. | hoch | mittel | Nur ein Format bauen, zuerst eine einfache CSV-Datei. Das Format von Banana zu Beginn von Aufgabe 12 in einem kurzen Spike prüfen. Die anderen Formate stehen im Fazit als nächster Schritt. |
| 9 | Wir behaupten mehr, als wir belegen können. «Hält einer Steuerprüfung stand» ist eine fachliche und rechtliche Aussage, und niemand im Team ist Treuhänder. | hoch | mittel | Der PoC beweist nur die Technik: Einträge sind nicht still änderbar. Wir sagen nicht, dass das Kassenbuch gesetzeskonform ist. Die Frage beantwortet ein Treuhänder, den wir im Gespräch anfragen. |
| 10 | Die Anbindung der Zahlungsanbieter (TWINT, Karte) ist nicht machbar. Dafür braucht es ein Konto, einen Vertrag und einen Testzugang, und niemand im Team hat das bisher aufgesetzt. | hoch | tief | Im PoC ausgeklammert. Die Zahlungsart wird nur als Auswahl gespeichert (bar, Karte, TWINT), es fliesst kein Geld. Das Risiko bleibt im Fazit sichtbar. |
| 11 | Nur Personen bis 27 Jahre getestet – ältere Nutzer kommen evtl. schlechter mit der Bedienung zurecht | mittel | hoch | Zusätzlichen Test mit älteren Personen (z. B. 40+) durchführen |
| 12 | Hinweis «Löschen geht nicht» wird von Nutzern übersehen | mittel | hoch | Hinweis auffälliger gestalten (Farbe, Grösse oder Pop-up) |

## 3 Priorisierung

Zuerst kommen die Risiken 1 und 2 (hoch und hoch). Sie lösen wir nicht mit Code, sondern mit der Arbeitsweise (siehe arbeitsweise.md): kleiner Umfang, klare Verteilung, gegenseitiges Review.

Danach kommen die Risiken 3 bis 7 (mittel und hoch). Die Risiken 3, 4, 5 und 6 bauen wir im Prototyp zuerst und echt. Das Risiko 7 lassen wir bewusst offen und sagen es im Pitch.

Die Risiken 8 bis 10 haben tiefere Priorität. Risiko 8 bekommt einen kleinen Spike, die Risiken 9 und 10 behandeln wir durch klare Aussagen und nicht durch Code.

## 4 Kritische Umsetzungspunkte

Diese drei Punkte muss der Prototyp in Aufgabe 12 auf jeden Fall echt zeigen.

### 4.1 Kassenbuch mit Änderungsschutz (Risiken 3 und 4)

Ein Verkauf mit Artikel und MWST-Satz wird als Eintrag im Kassenbuch gespeichert. Beträge liegen als Rappen vor. Eine Korrektur ist ein neuer Eintrag. Die Datenbank erlaubt kein Ändern und kein Löschen von Einträgen. Ein automatischer Test belegt das.

### 4.2 Tagesabschluss mit Kassensturz (Risiko 5)

Die App berechnet den Soll-Bestand. Man gibt den gezählten Betrag ein, die Differenz wird mit Grund gespeichert. Die erste Zählung bleibt sichtbar, wer nochmals zählt, erzeugt eine Korrektur mit Uhrzeit. Automatische Tests prüfen die Beispielzahlen und die Sonderfälle.

### 4.3 Durchgängiger Datenfluss, öffentlich erreichbar (Risiken 6 und 8)

Ein Verkauf läuft vom Erfassen über das Kassenbuch und den Tagesabschluss bis zum Export als CSV. Das Ganze läuft öffentlich im Netz, nicht nur auf einem Laptop. Das Deployment steht ab der ersten Lektion von Aufgabe 12 und wird bei jeder Änderung mitgeführt.
