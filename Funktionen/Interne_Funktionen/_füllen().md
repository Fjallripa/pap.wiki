# `_füllen()`

**`pap._füllen(string, index = 0,  menge = 1, füllzeichen = ' ')`**

fügt eine bestimmte Menge an Füllzeichen an eine bestimmte Position eines Strings.  
Ähnlich zu Pythons `.format()`-Methode, wo der String eine festgelegte Breite haben soll und mit entsprechend vielen Füllzeichen aufgefüllt wird. Hier kann man stattdessen die Anzahl der Füllzeichen festlegen und auch die genaue Einsetz-Position.


### Argumente
* `string : str`

* `index : int, str, optional`  
    Position im `string`, wo die `füllzeichen` eingefügt werden sollen.  
    Wenn `type(index) == str`, dann darf `index` nur sein:
    * `index = 'links'`    (*= 0*) -> `füllzeichen` ganz links einfügen
    
    * `index = 'rechts'`   (*= len(string)*) -> `füllzeichen` ganz rechts einfügen

* `menge : int, optional`  
    Anzahl gewünschter füllzeichen

* `füllzeichen : str, optional`


### Output
* `string_neu : str`
