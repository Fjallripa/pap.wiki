# `_erste_ziffer()`

**`pap._erste_ziffer(zahlen, art = float)`**

Bestimmt elementweise die erste Ziffer eines Arrays von Zahlen wenn `art = int`, aber
wenn `art = float`, wird die Zahl nur auf Größenordnung null gebracht.


### Argumente
* `zahlen : np.ndarray (number_like)`

* `art : type, optional`  
    Darf nur sein:  
    * `int`   - ziffern-Array wird aus `np.int64`-Zahlen bestehen, zB. *239.78 -> 2*
    
    * `float` - ziffern-Array wird aus `np.float64`-Zahlen bestehen, zB. *239.78 -> 2.3978*
    

### Output
* `ziffern : np.ndarray  (np.int64 oder np.float64)`  
    *np.shape(ziffern) = np.shape(zahlen)*