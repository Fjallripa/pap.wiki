# `_nachkommastelle()`

**`pap._nachkommastelle(zahlen, sig_stellen = 1, sig_grenze = 1.0)`**

Berechnet elementweise die Anzahl der Nachkommastellen, auf die eine Zahl gerundet werden soll, 
abhängig davon wie viele signifikante Stellen zugelassen werden und davon wo die Signifikanz-Grenze liegt.
Mehr Details unter "Berechnung".


### Argumente
* `zahlen : np.ndarray (number_like)`

* `sig_stellen : int, optional`  
    Nur Zahlen >= 1 sinnvoll

* `sig_grenze : int, float, optional`  
    Nur Zahlen >= 1 und < 10 sinnvoll


### Output
* `nachkommastellen : np.ndarray (np.float64)`  
    *np.shape(nachkommastellen) = np.shape(zahlen)*


### Berechnung
Rundet man eine Zahl wissenschaftlich, dann will man sie auf eine bestimmte Anzahl signifikanter Stellen runden, zB. bei Fehlerwerten auf oft nur eine: *1.389342 -> 1*.  
Stur auf eine signifikante Stelle zu runden wird aber bei Zahlen mit kleinen ersten Ziffern problematisch wie in oberem Beispiel. Der gerundete Wert könnte zwischen *0.5* und *1.5* liegen, wodurch man einen unnötig großen Darstellungsfehler introduziert.  
Um dieses Problem zu beheben, wurde eine Signifikanzgrenze eingeführt. Ist die erste Ziffer des zu rundenden Wertes kleiner als diese Grenze, wird der Wert mit einer signifikanten Stelle mehr gerundet.

**Beispiel 1:**  
Sei die Signifikanzgrenze `sig_grenze = 4` (Darstellungsfehler max. *1/8*) und die normale Anzahl signifikanter Stellen `sig_stellen = 1`.  

| Rundung | Nachkommastelle |
| --- | ---: |
*0.002458 -> 0.0025* |  4  
*828.003  -> 800*    | -2  
*4.001    -> 4*      |  0  
*3.999    -> 4.0*    |  1  
*3.949    -> 3.9*    |  1  
*1.034    -> 1.0*    |  1  
*0.928    -> 0.9*    |  1  
*0.434    -> 0.4*    |  1  
*0.394    -> 0.39*   |  2   

  
**Beispiel 2:**  
Will man bei oberen Beispielen vermeiden, dass sowohl `4` als auch `4.0` auftauchen,
kann man `sig_grenze = 3.95 wählen`.  
Dann ergibt sich:  
*4.000 -> 4*  
*3.999 -> 4*  
*3.950 -> 4*  
*3.949 -> 3.9*  