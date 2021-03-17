# `mittel_fehler()`

**`pap.mittel_fehler(*args, **kwargs)`**

Experimenteller Fehler des Mittelwertes

Die Funktion berechnet *std(X) / sqrt(N)* von einer Werteverteilung *X* mit *N* Werten.
Dabei ist *std() =* `pap.std()` also der Experimentelle Fehler des Einzelwertes.
Somit lassen sich genau die gleichen Argumente wie in np.std() einsetzen.