# Visualisierung von Reddit Daten

## Darstellung

* Zentrum: Eine Submission / Ein Beitrag
* darum liegende Schichten: Kommentare

### Schichtenmodell

0. Schicht: Beitragsknoten
1. Schicht: Kommentaren die direkt auf  den Beitrag verfasst wurden
2. Schicht: Kommentare, die auf Kommentare der Schicht 1 verfasst wurden
3. Schicht: analog zur zweiten Ebene in Bezug auf Schicht 2
...

### Eigenschaften

* Schichten haben gleiche Abstände (ggf. Begrenzung auf maximal angezeigte Kommentare pro Schicht).
* Zusammengehörige Kommentare werden mit Kanten verbunden.
* Beitrag und Kommentare werden jeweils durch einen Knoten repräsentiert.
* Dieser hat den Avatar des jeweiligen Autors als Textur. (Oder alle Knoten einer Schicht haben die selbe Farbe.)
* Knoten sind unterschiedlich groß abhängig von den Upvotes.
* Im Knoten sind alle dazugehörigen Daten gespeichert. Ansicht in weiterem Fenster erst verfügbar durch Klick.
* Durch Anvisieren eines Knotens, werden alle anderen Knoten (Kommentare) des selben Autors in einer Farbe (der Außenkante?) hervorgehoben.
* Es können mehrere Autoren als Marke gesetzt und deren Knoten hervorgehoben werden.

#### KAMERA:
* Zoom-Funktion bei Anvisieren eines Knotens.
* Freie Kamerafahrt durch das Modell möglich.