# `_zentrieren_rechts()`

**`pap._zentrieren_rechts(string, länge_gewünscht, füllzeichen = ' ')`**

arbeitet so wie `'{:^{width}'.format(string, width = länge_gewünscht)`, mit dem Unterschied dass `.format` bei einer ungeraden Anzahl Füllzeichen, den `string` ein bisschen nach links anordnet: `'Hi' -> ' Hi '`  
Diese Funktion ordnet in einem solchen Fall den string ein bisschen nach rechts an: `'Hi' -> ' Hi'`  
Ist die Anzahl Füllzeichen gerade, benehmen sich beide Funktionen gleich:           `'Hi' -> ' Hi '`

### Argumente
* `string : str`

* `länge_gewunscht : int`

* `füllzeichen : str, optional`


### Output
* `string_zentriert : str`