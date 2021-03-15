# `_rundung_einzel()`

**`pap._rundung_einzel(wert, präzision)`**

Die Rundung mit einem Array von Nachkommastellen  (`präzisionen`)  funktioniert deshalb, da in rekursiven for-Loops die Arrays in einzelne Elemente aufgebrochen werden, welche dann gerundet werden.


### Argumente 
(sollten schon durch ` pap._rundung()`  passend gemacht worden sein.)

* `werte : np.ndarray (number_like), number_like`

* `präzisionen : np.ndarray (int), int`


### Output
* `wert_gerundet : np.ndarray (number_like), number_like`  
    Mit Pythons  `round()`  auf nächste gerade Ziffer gerundet (symmetrisches Runden).
    Form und Elemente sonst gleich wie  `werte`.
