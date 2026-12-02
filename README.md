# Zusatzauftrag Python – Programmiere einen Bancomaten

**Arbeitszeit:** ca. 60–90 Minuten · **Arbeitsform:** Einzelarbeit  
**Lernziel:** Du steuerst ein Menü mit einer `while`-Schleife, prüfst Eingaben mit `if`, `elif` und `else` und aktualisierst Variablen nach einer erfolgreichen Auszahlung.

## Dein Auftrag

Du möchtest CHF 80 abheben. Der Bancomat hat nur 50er- und 20er-Noten. Nimmt er zuerst eine 50er-Note, bleiben CHF 30 übrig. Wie schafft er es trotzdem, dir genau CHF 80 auszuzahlen?

Erstelle die Datei `bancomat.py`. Baue das Programm in drei Etappen auf und teste jede Etappe einzeln. Verwende für Wiederholungen `while`.

## Etappe 1 – PIN prüfen

Die PIN lautet `0426`. Die Person am Bancomaten hat drei Versuche.

- Frage die PIN ab. Stimmt sie, öffnet sich sofort das Menü.
- Zeige nach jeder falschen Eingabe an, wie viele Versuche übrig sind.
- Nach drei falschen Eingaben erscheint «Karte gesperrt» und das Programm endet.

**Tipp:** Vergleiche die PIN als Text. So bleibt die Null am Anfang erhalten.

## Etappe 2 – Kontomenü bauen

Das Konto startet mit CHF 500. Zeige nach der Anmeldung dieses Menü an:

```text
1  Kontostand anzeigen
2  Geld abheben
3  Karte auswerfen
```

Bei Auswahl 1 erscheint der aktuelle Kontostand. Bei Auswahl 2 fragst du nach dem gewünschten Betrag. Akzeptiere nur positive ganze Frankenbeträge, die durch das Guthaben gedeckt sind. Ziehe eine erfolgreiche Auszahlung vom Kontostand ab. Bei Auswahl 3 verabschiedet sich der Bancomat und beendet das Programm.

Nach jeder anderen Aktion erscheint das Menü erneut, auch bei einer unbekannten Auswahl oder einem ungültigen Betrag. Eingaben wie `abc`, eine leere Zeile oder `-20` sollen eine verständliche Meldung auslösen.

**Tipp:** Mit `eingabe.isdecimal()` prüfst du, ob der eingegebene Text nur aus Dezimalziffern besteht. Erst danach wandelst du ihn mit `int()` in eine Zahl um. Prüfe anschliessend auch, ob der Betrag grösser als null ist.

## Etappe 3 – Passende Noten finden

Beim Programmstart enthält der Bancomat **vier 50er-Noten und sechs 20er-Noten**. Erweitere die Auszahlung aus Etappe 2. Der Bancomat muss den Betrag mit den vorhandenen Noten exakt auszahlen können. Gibt es mehrere Möglichkeiten, soll er möglichst wenige Noten ausgeben.

Bei einer erfolgreichen Auszahlung zeigst du die Anzahl der ausgegebenen Noten pro Sorte und den neuen Kontostand an. Ziehe die ausgegebenen Noten vom Bestand ab. Scheitert die Auszahlung, erkläre den Grund. Guthaben und Notenbestand bleiben in diesem Fall gleich.

### Denkanstoss für die Suche mit while

1. Beginne mit so vielen 50er-Noten, wie der Betrag und der Vorrat zulassen.
2. Berechne den Restbetrag. Ist er durch 20 teilbar? Falls ja, reichen die vorhandenen 20er-Noten?
3. Passt die Kombination, ist die Suche beendet. Andernfalls probierst du es mit einer 50er-Note weniger. Prüfe auch den Fall mit **null 50er-Noten**.
4. Führe die Auszahlung erst aus, wenn du eine passende Kombination gefunden hast.

**Zum Ausprobieren:** Spiele die Suche für CHF 80 auf Papier durch. Welcher Rest bleibt bei einer 50er-Note? Welcher bei null? In Python liefert `rest % 20` den Divisionsrest und `rest // 20` die ganzzahlige Anzahl 20er-Noten.

## Testfälle

Starte das Programm für jede Tabellenzeile neu. Führe die Schritte innerhalb einer Zeile in derselben Sitzung aus.

| Eingabe oder Aktion | Erwartetes Ergebnis |
|---|---|
| Zweimal falsche PIN, danach `0426` | Erst bleiben zwei Versuche, dann einer. Beim dritten Versuch öffnet sich das Menü. |
| Dreimal falsche PIN | «Karte gesperrt». Das Programm endet. |
| Im Menü `9`, danach `1` wählen | Nach der Fehlermeldung kannst du den Kontostand von CHF 500 abrufen. |
| CHF 100 abheben | Du erhältst zwei 50er-Noten. Auf dem Konto bleiben CHF 400. |
| CHF 80 abheben, danach nochmals CHF 80 verlangen | Zuerst erhältst du vier 20er-Noten. Beim zweiten Mal reichen die beiden übrigen 20er-Noten nicht aus. Der Kontostand bleibt bei CHF 420. |
| Als Betrag nacheinander `abc`, eine leere Eingabe, `-20`, `0` und `600` testen | Jede Eingabe wird abgelehnt. Der Kontostand bleibt bei CHF 500. |
| Karte auswerfen | Das Programm verabschiedet sich und endet. |

## Bonus – Bezugslimit pro Sitzung

Pro Anmeldung dürfen insgesamt höchstens CHF 300 abgehoben werden. Zähle nur erfolgreiche Auszahlungen. Teste die Grenze, indem du zuerst CHF 200 und danach CHF 100 abhebst. Beide Bezüge gelingen. Ein weiterer Bezug von CHF 20 wird wegen des Limits abgelehnt, obwohl das Konto gedeckt und noch eine passende Note vorhanden ist.

## Abgabe

Lade `bancomat.py` in LearningView hoch. Ergänze am Ende der Datei als Kommentar einen eigenen Testfall mit Eingabe und erwartetem Ergebnis.
