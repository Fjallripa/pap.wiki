# `_rundung()`

**`pap._rundung(werte, präzisionen)`**

Rundet  `werte`  auf ihre jeweilige Anzahl Nachkommastellen  (`präzisionen`).
Im Gegensatz zu  `np.round()`  kann diese Funktion  `werte`  mit ganzen Arrays von Nachkommastellen runden.
Für Details zum Rundungsprozess siehe  `pap._rundung_einzel()`.


### Argumente
* `werte : np.ndarray (number_like), number_like`  
    Kann beliebige Form haben und auch Einzelwert sein.

* `präzisionen : np.ndarray (int), int`  
    Muss gleiche Form wie  `werte`  haben oder `int` sein.


### Output
* `"wert_gerundet" : np.ndarray (number_like), number_like`  
    Mit Pythons  `round()`  auf nächste gerade Ziffer gerundet (symmetrisches Runden).
    Form und Elemente sonst gleich wie  `werte`.