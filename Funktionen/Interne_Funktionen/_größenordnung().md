# `_größenordnung()`

**`pap._größenordnung(zahlen, art = int)`**

Bestimmt elementweise die Größenordnungen eines Arrays von Zahlen und gibt sie als `int`- oder `float`-Array zurück.  
0 bekommt die Größenordnung 0.


### Argumente
* `zahlen : np.ndarray (number_like)`
    
* `art : type, optional`  
    Darf nur sein:  
    * `int` - größenordnungen-Array wird aus `np.int64`-Zahlen bestehen, zB. *0.048 -> -2*
    
    * `float` - größenordnungen-Array wird aus `np.float64`-Zahlen bestehen. zB. *0.048 -> -2.0*
    
    
### Output
* `größenordnungen : np.ndarray  (np.int64 oder np.float64)`  
    *np.shape(größenordnungen) = np.shape(zahlen)*