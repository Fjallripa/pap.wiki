# `chi_quadrat_odr()`

**`pap.chi_quadrat_odr(chi_quadrat, anzahl_messwerte, anzahl_parameter)`**

Printet den χ^2_reduziert-Wert und die Fitwahrscheinlichkeit für einen ODR-Fit (siehe `pap.odr_fit()`).  
Die drei Input-Argumente kann man sich von der `pap.odr_fit`-Funktion mithilfe der Angabe `output_chi_test = True` als drittes Output-Argument geben lassen.


### Argumente
* `chi_quadrat : float (> 0)`

* `anzahl_messwerte : int (> 0)`

* `anzahl_parameter : int (> 0)`


### Beispiel
```python
>>> parameter, parameter_fehler, chi_test_liste = pap.odr_fit(... Argumente ..., output_chi_liste = True)

#... Geprintetes Ergebnis vom ODR-Fit ...


>>> pap.chi_quadrat_odr(*chi_test_liste)
```
```
Ergebnisse des χ^2-Tests:

χ^2_reduziert         = 0.82
Fitwahrscheinlichkeit = 44.0%
```