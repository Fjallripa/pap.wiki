# `_zahlen_ausrichtung()`

**`pap._zahlen_ausrichtung(zahlen_liste)`**

wandelt eine Liste unterschiedlich langer Zahlenstrings in eine Lister gleichlanger Zahlenstrings um, die nach Komma (`'.'`), Größenordnung (`'e'`) und Einheit (zB. `' %'`) ausgerichtet sind, siehe "Beispiel".


### Argumente
* `zahlen_liste : list  (str)`
    Unterstützte Arten von Strings sind:
    * `int`- und `float`-Strings (auch mit `'e'`)
    * solche Strings mit einem Leerzeichen und Einheit hinten dran (zB. `'1.4e-3 %'`)
    * einzelne Zeichen (zB. `'-'`)
    * leere Strings
    

### Output
* `zahlen_liste : list  (str)`
    

### Beispiel
```python
>>> pap._zahlenausrichtung(['23.3',
...                         '2.940e12',
...                         '-94',
...                         '2030 %'
...                         '-6.19e-3'
...                         '-',
...                         ''])
```
```python
['   23.3       ',
 '    2.940e12  ',
 '  -94         ',
 '-2030        %',
 '   -6.19 e-3  ',
 '      -       ',
 '              ']
```