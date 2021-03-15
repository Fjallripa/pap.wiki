# `std()`

**`pap.std(*args, **kwargs)`**

Experimenteller Fehler des Einzelwertes

Die Funktion ist identisch zu `np.std()` inkl. aller Argumente, 
außer dass `ddof = 1` gesetzt wird wenn nicht spezifisch angegeben.
Wenn *σ* die Varianz einer Werteverteilung *X* mit *N* Werten ist, dann wird also im Normalfall berechnet  
*std = sqrt(σ(X) / (N - 1))*.
