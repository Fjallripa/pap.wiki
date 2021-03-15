# `odr_fit()`

**`pap.odr_fit(funktion, messpunkte, messfehler, parameter0, 
            print_resultate = True, output_chi_test = False, funktionstyp = 'x, *p')`**

Orthogonal Distance Regression - Fittet eine 1D-Funktion an fehlerbehaftete Messdaten an. Im Gegensatz 
zu `curve_fit()` aus `scipy.stats` werden hier auch Fehler in der x-Achse berücksichtigt. Eigentlich wird 
hier nur das `scipy.odr`-Paket in einer einfach zu bedienenden aber optionsärmeren Funktion verpackt.

Optional werden die Fit-Resultate angezeigt und returned, ebenso ein optionaler χ^2-Test.


### Argumente
* `funktion : function`  
    Erlaubt sind mathematische |R -> |R Funktionen. Folgende Argumente-Reihenfolgen sind unterstützt:
    * `funktion(x, *parameter)`  also bspw. `pap.func.quad(x, a, b, c)`
    * `funktion(x, parameter)   parameter : array_like`
    * `funktion(parameter, x)   parameter : array_like`  
    Der verwendete Typ muss unter `funktionstyp` angegeben werden.

* `messpunkte : np.array (2D, mit number_like Elementen)`  
    Form: `np.array([x_werte_liste, y_werte_liste])`

* `messfehler : np.array (2D, mit number_like Elementen > 0)`  
    Form: `np.array([x_fehler_liste, y_fehler_liste])`

Natürlich müssen alle vier Listen gleich lang sein.

* `parameter0 : array_like (1D, mit number_like Elementen)`  
    Erste Schätzung, für was die gefitteten Parameter sein sollen.  
    *!Achtung!* Eine schlechte Schätzung kann dazu führen, dass der Fit schief läuft.

* `print_resultate : bool, optional`
    * Bei  `True`  wird eine Zusammenfassung der Fitergebnisse geprintet (`pprint()` aus `scipy.odr`),
    siehe  *Beispiele*  und  *Bedeutung des Fit-Resultates.*
    * Bei  *False*  wird nichts geprintet.

* `output_chi_test : bool, string, optional`
    * Bei  `False`  wird der χ^2-Wert des Fits nicht zurückgegeben, 
    * bei  `True`  schon.
    * Bei  `'print'`  wird ein χ^2-Test direkt ausgeführt und geprintet (`pap.chi_quadrat_odr()`),
    siehe  *Beispiele*  und Dokumentation von  `pap.chi_quadrat_odr()`

* `funktionstyp : string, optional`  
    Ist standardmäßig auf  'x, *p',  also die Form  `funktion(x, *parameter)`  eingestellt. Wähle  
    * '`x, p_list'`  für Form  `funktion(x, parameter)` oder 
    * `'p_list, x'`  für Form  `funktion(parameter, x)`.


### Output
* `parameter : np.array (1D, float Elemente)`  
    Liste der Parameter der gefitteten Funktion

* `paramter_fehler : np.array (1D, float Elemente)`  
    Liste von deren 1σ-Fehlern (Standardabweichungen)

* `chi_quadrat_liste : list, optional`  
    Besteht aus 
    * `chi_quadrat : float`, 
    * `anzahl_messwerte : int`,
    * `anzahl_parameter : int`  
    Kann man direkt in  `pap.chi_quadrat_odr()`  einfügen, siehe  *Beispiele*.
    

### Beispiele
Hier werden sowohl Fit-Resultate als auch χ^2-Wert angezeigt:
```python
>>> messpunkte = np.array([[0.9, 2.3, 4.5], [-2.0, -4.3, -8.6]])
>>> messfehler = np.array([[0.1, 0.05, 0.08], [0.1, 0.4, 0.3]])
>>> parameter_schätz  = [-2]
>>> parameter, parameter_fehler = pap.odr_fit(pap.func.prop, messpunkte, messfehler, 
                                             parameter_schätz,output_chi_test = 'print')
```
```
Ergebnisse des ODR-Fits:

Beta: [-1.93158386]
Beta Std Error: [0.05977981]
Beta Covariance: [[0.00435563]]
Residual Variance: 0.8204606240877614
Inverse Condition #: 1.0
Reason(s) for Halting:
Sum of squares convergence


Ergebnisse des χ^2-Tests:

χ^2_reduziert         = 0.82
Fitwahrscheinlichkeit = 44.0%
```

Hier ohne Prints aber mit χ^2-Output:
```python
>>> output = pap.odr_fit(pap.func.poly, messpunkte, messfehler, parameter_schätz, 
                         print_resultate = False, output_chi_test = True, funktionstyp = 'x, p_list')
>>> parameter, parameter_fehler, chi_quadrat_liste = output
```

Damit kann man dann den χ^2-Test separat ausführen:
```python
>>> pap.chi_quadrat_odr(*chi_quadrat_liste)
```
```
Ergebnisse des χ^2-Tests:

χ^2_reduziert         = 0.82
Fitwahrscheinlichkeit = 44.0%
```

### Bedeutung des Fit-Resultates
* "`Beta`" und "`Beta Std Error`" sind jeweils die Parameter und deren 1σ-Fehler der gefitteten 
Funktion. Sie heißen im Output  `parameter`  und  `parameter_fehler`.
* "`Beta Covariance`" ist die Kovarianz-Matrix der Parameter.
* "`Residual Variance`" ist der reduzierte χ^2-Wert des Fits. Er taucht auch im Ergebnis des χ^2-Testes
auf.
* "`Reason(s) for Halting`" kann Gründe angeben, warum ein Fit schiefgelaufen ist. 
"`Sum of squares convergence`" bedeutet, dass die Optimierfunktion auf einen bestimmten Wert 
konvergiert ist. Bedeutet aber nicht notwendigerweise, dass die die gefunden Parameter sinnvoll 
sind, dies sieht man besser mit einem Plot.