# P-2020v1 wiki!
## Especificación para el P-2020v1
* Cantidad de salidas: Dos

Una para la parte Real y otra para la parte Imaginaria.
* Tasa de muestras: Al menos 44.100 muestras por segundo

Las muestras desde la PC son complejas de 64 bits en total. Así están definidas en GNU Radio las muestras complejas, son 32 bits para la parte real y otros 32 para la parte imaginaria.
* Resolución de las muestras de salida: 16 bits
* Impedancia de salida: 50 ohms

La impedancia de salida debe ser de 50 ohms para compatibilidad con el generador de RF, tal el caso del [Generador de RF Alilent N9310A](https://www.keysight.com/us/en/assets/7018-02994/data-sheets/5990-8116.pdf) en su entrada I/Q.

Si bien los moduladores de I/Q poseen impedancias mayores, tal el caso del LTC 5589 cuya impedancia de entrada es 1 Kohms. Para el P-2020 se prevé utilizarlo para alimentar a un Generador de RF mas que para ser parte de un circuito más amplio.

* Amplitud de las señales de salida:
