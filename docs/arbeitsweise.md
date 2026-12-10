# Arbeitsweise

Fyrabig Kasse, M245 PoC-Projekt. Erste Fassung, Stand 10.12.2026.

Wir sind zu viert: Arlind Bekjiri, Dion Lecaj, Ali Olayan und Fabian Camenisch. Diese Seite hält fest, wie wir zusammenarbeiten. Sie hängt an den Risiken 1 und 2 in risiken.md (zu wenig Zeit, Code nicht verstanden).

## 1 Aufgabenverteilung

Jede Aufgabe ist ein GitHub-Issue mit einer verantwortlichen Person und einem Label für den kritischen Umsetzungspunkt (K1, K2, K3 aus risiken.md). Wer ein Issue übernimmt, schreibt es sich zu. Der Stand steht immer im Issue-Board, nicht in Chats.

- Dion Lecaj: Datenbank und Änderungsschutz mit Test (K1), Deployment und Schnittstelle (API) zwischen Oberfläche und Backend (K3).
- Arlind Bekjiri: Rundungsregel, MWST-Testfälle (K1), Berechnung von Soll-Bestand und Differenz mit Tests (K2), CI (K3) und geschützter main (Repo-Besitzer).
- Ali Olayan: Oberfläche für Verkauf, Zahleneingabe und Differenz mit Grund und Bemerkung (K2).
- Fabian Camenisch: CSV-Export und Fantasiedaten (K3), Pre-Commit-Hook (K3), Spike zum Banana-Format, Anfrage an einen Treuhänder.

Diese Verteilung ist ein Vorschlag von Dion. Wir bestätigen oder ändern sie in der nächsten Team-Runde.

Jede Person schreibt in diesem Projekt echten Code und hat am Ende mindestens einen eigenen Commit mit Inhalt. Das Backend liegt nicht nur bei einer Person: Wer etwas aus einem fremden Bereich braucht, baut es zusammen mit der verantwortlichen Person.

## 2 Git-Workflow

- Jede Person stellt Git auf den eigenen Namen und die eigene E-Mail-Adresse ein. Es gibt keine gemeinsamen Konten.
- Gearbeitet wird auf eigenen Branches mit dem Namen feature/thema, zum Beispiel feature/kassensturz. Niemand pusht direkt auf main.
- Änderungen kommen per Pull Request nach main. Ein anderes Teammitglied prüft den Pull Request, bevor er gemergt wird.
- Wir mergen ohne Squash, damit die Commits der einzelnen Personen im Verlauf sichtbar bleiben.
- Pull Requests bleiben klein, damit man sie in wenigen Minuten lesen kann.

## 3 KI-Einsatz und Review

Risiken, Annahmen und Entscheide sammeln wir zuerst im Team ohne KI. Danach stellen wir der KI gezielte Gegenfragen.

Beim Programmieren darf die KI Code, Tests und Texte vorschlagen. Committet wird nur, was die Person selbst gelesen hat und erklären kann. Im Repo liegt eine AGENTS.md mit unseren Regeln für KI-Werkzeuge, zum Beispiel: Beträge in Rappen, Kassenbucheinträge werden nie geändert oder gelöscht, nur Fantasiedaten.

Beim Review stellt die prüfende Person im Pull Request mindestens eine Verständnisfrage zum Code, zum Beispiel wo ein Betrag gerundet wird. Die Autorin oder der Autor antwortet ohne KI. Kann sie oder er es nicht erklären, wird der Pull Request nicht gemergt.

Einmal pro Woche erklärt eine Person dem Team ein Stück Code aus dem Projekt, ohne Internet und ohne KI. So üben wir den 1:1 Check.

## 4 Guardrails

Die AGENTS.md ist nur eine Bitte an die KI und prüft nichts. Verhindert wird fehlerhafter Code auf main durch diese Prüfungen, die wir in Aufgabe 12 einrichten:

- Geschützter main: Änderungen nur per Pull Request, mindestens eine Freigabe einer anderen Person, kein Force-Push. Einrichten kann das nur der Repo-Besitzer, darum macht es Arlind.
- CI mit GitHub Actions bei jedem Push und jedem Pull Request: Linter und alle Tests. Ein Pull Request mit roter CI kann nicht gemergt werden.
- Pre-Commit-Hook auf jedem Rechner: Linter und schnelle Tests laufen vor dem Commit, bei einem Fehler wird der Commit abgelehnt.
- Der Test für den Änderungsschutz (K1) ist Teil der CI. Er versucht, einen Kassenbucheintrag zu ändern und zu löschen, und muss scheitern.

Welche Linter und Testwerkzeuge wir verwenden, legen wir fest, sobald der Technologie-Stack zu Beginn von Aufgabe 12 gewählt ist.
