# pfas-targeted-validation
Cuantificación de nueve PFAS por LC-MS con estándar interno marcado y validación tanda a tanda, en R

Una prueba. Nueve PFAS (PFBA, PFHxA, PFHxS, PFOA, PFOS, PFNA, PFDA, PFUdA, PFDoA) en 276 muestras humanas. Columna Hypersil GOLD y un estándar interno marcado para cada compuesto.

Se pincharon en seis días de septiembre de 2026: 8, 10, 16, 23, 24 y 25. Las del 24 y el 25 van con la curva del 23. La curva tiene cinco niveles y los controles son los propios calibradores vueltos a pinchar a mitad y al final de cada tanda.

Para cada tanda saco un PDF con el pico de cada compuesto y el de su IS en todas las inyecciones, con área y S/N, y los reviso uno por uno. Luego una tabla decide si cada curva se acepta, según el R², el acierto de los controles y cuántos entran en tolerancia. Y cada resultado sale con un aviso si le pasa algo: tanda no validada, fuera del rango calibrado, por debajo del fondo, no detectado, sin IS.

Cómo ha ido:
- las tres primeras tandas validan a medias, 15 curvas de 27, algunas con R² de 0,9999
- las tres últimas no validan nada. Los controles se quedan en un 30-60% de acierto en los nueve compuestos a la vez. Si fuera el equipo o un compuesto concreto no fallarían todos igual, así que es la preparación
- PFBA y PFOS no pasan en ninguna tanda. En el PFOS el calibrador cero ya parte con PFOS (la ordenada en el origen es unas 15 veces mayor que en los demás), así que habría que hacer la curva a niveles más altos. El PFBA tiene un pico muy ruidoso en los calibradores bajos
