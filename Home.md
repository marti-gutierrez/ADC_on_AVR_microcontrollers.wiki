# Welcome to the ADC_on_AVR_microcontrollers wiki!

## Fundamentos del ADC

Antes de iniciar con la configuración del ADC tenemos que saber que valores estamos obteniendo del ADC.

$V_{min} = \frac{V_{max}}{2^n-1}$

En este caso el $V_{max}=5v$ y *n=10 bits*

$V_{min} = \frac{5v}{2^{10}-1}=\frac{5v}{1023}=4.88 mv$

Esto nos dice que cada bit (1 bit) tendra un incremento de *4.88 mv*, por ejemplo el dato binario 

$0b0100 \rightarrow 4 $ 

valdria ($4.88mv \cdot 4 ) = 19.52mv$ aproximadamente.
Por lo tanto obtendriamos la ecuación

$ADC \times V_{ref} = V_{min}$

Pero para este proyecto se bajara la resolución a $8 bits$ así que obtenemos:

$V_{min} = \frac{5v}{2^8-1}=\frac{5v}{255}=19.60mv$
