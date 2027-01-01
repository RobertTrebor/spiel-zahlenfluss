# Zahlenfluss

Ein schnelles Zahlen-Puzzle für Android (Hochformat, läuft im Browser oder als WebView/PWA).

## Idee

Auf einem 5×5-Feld liegen Zahlen von 1 bis 5. **Ziehe mit dem Finger eine Linie über benachbarte Felder (auch diagonal), bis die Summe genau 10 ergibt**, und lass los.

- Treffer lösen die Felder auf, die Zahlen darüber rutschen nach, oben kommen neue.
- Punkte = Länge der Linie zum Quadrat. Vier Zweien und zwei Einsen (36 Punkte) sind also viel mehr wert als zwei Fünfen (4 Punkte).
- Jede Runde dauert 90 Sekunden; lange Linien schenken Sekunden zurück.
- Die Linie lässt sich nicht über 10 hinaus verlängern, und man kann sie zurückziehen, um einen Schritt zu korrigieren.

Der Reiz liegt im Abwägen: schnell kurze Paare abräumen oder die lange Kette aus kleinen Zahlen suchen?

## Warum gut fürs Handy

- Wischen über ein Raster ist die natürlichste Touch-Geste
- Kurze, abgeschlossene Runden
- Trainiert nebenbei Kopfrechnen – auch für Kinder geeignet
- Ein Canvas, keine Abhängigkeiten, kaum Akkuverbrauch

## Stand

`index.html` ist ein spielbarer Prototyp. Auf dem Handy im Browser öffnen oder lokal ausliefern:

```
npx serve .
```

## Ausbau-Ideen

- Entspannter Modus ohne Uhr, dafür mit begrenzter Zugzahl
- Wechselnde Zielsumme (z. B. 12 oder 15) als Schwierigkeitsstufen
- Sonderfelder: Joker, Verdoppler, Eisblock
- Tagesrätsel mit festem Seed und Bestenliste
- Verpackung als Android-App (Trusted Web Activity oder Capacitor)
