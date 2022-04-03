## `pap` veröffentlichen
* auf [pypi.org](https://pypi.org) als `paptools`
* In allen Funktionen auf robuste Werte-Eingabe achten.

Optional:
* englischsprachig (nicht rückwärtskompatibel)?
* Pint-Kompatibilität?


## Neue Funktionen
* `pap.produkt_fehler()` könnte nur relative fehler erzeugen, bzw. eine neue funktion `pap.gauss_fehler()` könnte nur die quadratische addition übernehmen.
* Eine Wrapper-Funktion `pap.tabelle()` für tabulate könnte die Darstellung von fehlerbehafteten Werten in Tabellenformat mithilfe der Tools aus `pap.vergleichstabelle()` verbessern.


## Bug Fixes/Tweaks
* `pap.summen_fehler()` und `pap.produkt_fehler()` brauchen robustere Werte-Eingabe
  * Am besten mit `np.array()` bedingung und fehlernachricht wenn nicht
* `pap.resultat()` soll gescheiter bei großen Integer zahlen runden und diese auch besser darstellen können (wissenschaftliche notation)
* `pap.resultat()` kann statt "+/-" "±" benutzen
* `pap.resultat()`: automatisches wissenschaftliches Runden wie bei vergleichstabelle()
    * Wie sollen fehlerlose Fälle behandelt werden?
* `pap.vergleichstabelle()`: ex- und theo-Werte umbenennen können (für bspw. Vergleich zwischen zwei Resultaten unterschiedlicher Mess-/Auswertungsmethoden)



## Alte Ideen

### Rundung

#### Rundung nach DIN1333 anpassen
* Wie wichtig/vorteilhaft wäre die Umstellung?
* vA. bei vergleichstabelle()
    * Auch bei anderen?
* Signifikanz-Niveau von "4.0" auf "3.0" ändern.
    * Wie sind genau die Regeln?
* Siehe auch [Rundung DIN1333.pdf](https://github.com/Fjallripa/pap/wiki/Projekt/Rundung_DIN1333.pdf)
* Vielleicht möglichkeit, die Rundungsart per Argument oder sogar einmalige Standardeinstellung zu ändern.
    
#### Nachkommastellen-Berechnung verbessern
* `_nachkommastellen()` bzw. `_erste_ziffer()` verbessern, sodass "4.0"-Randfall nicht mehr vorkommt (siehe Tests von vergleichstabelle()).
* Idee: Zahlen zu Strings umwandeln und erstes Zeichen angucken.
* Übrigens: Unter `## Darstellung der einzelnen Werte` bei vergleichstabelle() kann `wert_gestutzt` in ähnlich angepasster Weise berechnet werden.


### Verbesserungen von `vergleichstabelle()`
* Abwählbare Abweichungen
* Theo-Wert-Rundung anpassen (siehe Tests)
    * `'auto'`  - normal
    * `'exakt'` - so genau wie Eingangswert
    * `'exp'`   - wie ex-Wert gerundet
    * `int`     - Präzision (Anzahl signifikante Stellen)  angeben
    * Motivation: Ist der theo-Wert eine exakte Konstante mit 0 Fehler, dann wird er nach aktuellen Regeln auf nur eine Nachkommastelle gerundet.
* Optional? (Motivation zweifelhaft)
    * `einheit` auch als Liste möglich
        * `einheit` dann Teil von den  Überschriften-Strings: `'Größe [E]'`
    * `faktor` auch als Liste möglich



## Englisch-sprachig
* Paket englisch-sprachig machen und auf pypi veröffentlichen.
* Version 2.0 (nicht rückwärts-kompatibel)


## Bug fixes
* `pap.summen_fehler()` und `pap.produkt_fehler()` brauchen robustere Werte-Eingabe
  * Am besten mit `np.array()` bedingung und fehlernachricht wenn nicht
* `pap.resultat()` soll gescheiter bei großen Integer zahlen runden und diese auch besser darstellen können (wissenschaftliche notation)

 

## Tweaks und neue Funktionen
* `pap.produkt_fehler()` könnte nur relative fehler erzeugen, bzw. eine neue funktion `pap.gauss_fehler()` könnte nur die quadratische addition übernehmen.
* `pap.resultat()` kann statt "+/-" "±" benutzen
* Ein wrapper-funktion `pap.table()` für tabulate könnte die darstellung von fehlerbehafteten Werten in Tabellenformat mithilfe der Tools aus `pap.vergleichstabelle()` verbessern.
