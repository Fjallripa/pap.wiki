# `produkt_fehler()`


**`pap.produkt_fehler(produkt, rel_fehler_array)`**  

Quadratische Addition der relativen Fehler eines Produktes (optional inkl. Potenzen)

Die Form dieses Produktes soll sein `wert1**n1 * wert2**n2 * ... * wertn**nn`.
`fehler_array` soll eine Form haben wie  `[relativer_fehler_wert1, ..., relativer_fehler_wertn]`
mit  `relativer_fehler_wert1 = n1 * fehler_wert1 / wert1`,  wobei `n1` dessen Potenz ist.

Wenn `produkt = 1` gewählt wird, erhält man den relativen Fehler.