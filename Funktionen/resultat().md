# `resultat()`

**`pap.resultat(titel, werte, einheit = '', faktor = 1, nachkommastellen = None, rel_fehler = False)`**

Printet ein schön formatiertes Ergebnis mit Titel, definierter Präzision, evt. +/- Fehler, Einheit und evt. relativen Fehler.


### Argumente
* `titel : str`

* `werte : number_like, np.ndarray (1D, mit number_like Elementen)`  
    Darf die Formen haben  
    * `ein_wert`, `np.array([ein_wert])`,
    * `np.array([ein_wert, sein_fehler])` oder 
    * `np.array([ein_wert, sys_fehler, stat_fehler])`.

* `einheit : str`

* `faktor : number_like, optional`  
    Ermöglicht Anpassung an Größenordnung und Einheit.

* `nachkommastellen : int, optional`
    Siehe "Rundung des Ergebnisses".

* `rel_fehler : bool, number_like, optional`  
    darf 
    * `False` sein     (aus),  
    * `True` sein      (wenn Fehler vorhanden und `ein_wert != 0`, dann wird dieser als *sein_fehler / ein_wert* bzw. als *(quadratische summe von sys- und stat_fehler) / ein_wert* berechnet.), oder 
    * eine Zahl sein (Einheit Prozent; diese wird dann direkt angegeben).


### Beispiele
1. 
```python
>>> pap.resultat('Abweichung', 0.30304, '%', faktor = 1e2, nachkommastellen = 0)
```
```
Abweichung: 30 %
```

2. 
```python
>>> pap.resultat('Arbeit', np.array([3.35e6, 0.46e6]), 'MJ', faktor = 1e-6)
```
```
Arbeit: 3.4 +/- 0.5 MJ
```

3. 
```python
>>> pap.resultat('Beschleunigung', np.array([9.8493, 0.0424, 0.1235]), 'm/s^2')
```
```
Beschleunigung: 9.85 +/- 0.04(sys) +/- 0.12 (stat) m/s^2
```

#### mit relativem Fehler:
1. 
```python
>>> pap.resultat('Arbeit           ', np.array([3.3423, 0.4679]), 'J', rel_fehler = True 
```
```
Arbeit           : 342 +/- 5 J   (1.6 %)
```

2. 
```python
>>> pap.resultat('Fehler der Arbeit', 0.4679, 'J', rel_fehler = 1.6)
```
```
Fehler der Arbeit: 5 J   (1.6 %)
```                

### Rundung der Ergebnisse
* Gibt man die Zahl der Nachkommastellen manuell an, so wird nach ihr gerundet.
Dabei sind auch negative Werte erlaubt. Bei `-1` z.B. wird `123 -> 120` gerundet.
* Ansonsten wird automatisch nach der ersten signifikanten Stelle des größten
Fehlers gerundet. z.B. `[-123.33, -5.0, 0.02]` wird zu `"-123.3 +/- 5.0 +/- 0.0"`
Ist der Betrag dieser Stelle aber *< 4*, dann wird auf zwei signifikante 
Stellen gerundet, d.h. `0.436 -> "0.4"`, aber `0.0392 -> "0.39"`
* Gibt es kein Fehler, oder sind diese alle 0, dann wird automatisch
`nachkommastellen = 16` gesetzt.
* Der relative Fehler wird stehts auf zwei signifikante Stellen gerundet.