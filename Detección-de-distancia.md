## **Sensor de proximidad**
***

Se utilizará un sensor infrarrojo para identificar la distancia a la que se encuentra un objeto del carro. Este sensor trabaja por reflexión, cuando un objeto interrumpa la luz transmitida por el sensor, se detecta que está en el área delimitada por el sensor y en ese instante comienza el tiempo de medición. De esta manera, identificar si el objeto está cerca o lejos del vehículo.


El modelo a usar es el GP2Y0A21YK y sus características son:
##
![Datasheet Sharp 1](https://github.com/Lira-Electronica/HardwareL/blob/master/Datasheet%20Sharp%201.JPG)

_**Datasheet 1: Valores Máximos del Sensor infrarrojo Sharp**_
##

![Datasheet Sharp 2](https://github.com/Lira-Electronica/HardwareL/blob/master/Datasheet%20Sharp%202.JPG)

_**Datasheet 2: Características del Sensor infrarrojo Sharp**_
##

![Diagrama Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Diagrama%20de%20Bloques%20de%20Sharp.JPG)

_**Figura 1: Diagrama de Bloques del Sensor Infrarrojo Sharp**_
##

![Conexiones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Sharp%20Conexiones.JPG)

_**Figura 2: Imagen del Sensor Infrarrojo Sharp**_
##

Inicialmente, se conoce que el voltaje máximo que proporciona el sensor, puede llegar a 3.3V, por lo que se debe utilizar un circuito de acondicionamiento para verificar que no sobrepase los 3V que soporta el Microcontrolador. Se utilizó la siguiente configuración:

##
![Conexiones Sharp](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Conexiones%20del%20sensor%20Sharp%20%2B%20Circuito%20de%20Acondicionamiento.PNG)

_**Figura 3: Conexiones del sensor.**_

##
La curva característica del sensor propuesta por el fabricante para papel blanco y papel gris, decribe que para distancias menores a 10cm los valores de tensión obtenidos tienen altas variaciones y por lo tanto no se suele utilizar este rango de distancias como referencia para la detección del objeto. Estas variaciones se observan en la Figura 4.

![](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Curva%20caracter%C3%ADstica%20del%20sensor%20de%20proximidad.png)

_**Figura 4: Curva característica del sensor.**_

##
En este caso, se realizó la caracterización del sensor para dos objetos distintos a fin de comparar el comportamiento del sensor ante distintas estimulaciones ópticas dependientes de las características de forma, color y tipo de material. 

Primero, se realizaron las medidas correspondientes para una hoja de papel, considerando el circuito de acondicionamiento mostrado en la Figura 3. Así, se obtuvieron los valores mostrados en la Tabla 1, y se obtuvo que la curva descrita en la Figura 5, es similar a la propuesta por el fabricante, pero presenta una caída de voltaje aportada por el divisor de tensión. 

![](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Tabla%20de%20valores%20caracter%C3%ADsticos%20del%20Sharp%20objeto%20blanco.JPG)

![](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Grafico%20Caracter%C3%ADstica%20del%20Sharp%20objeto%20blanco.JPG)

_**Figura 5: Curva característica del sensor para una superficie blanca.**_

##
Luego, se realizaron las medidas correspondientes para una pelota de anime pintada de rojo chavista, y se consideró el circuito de acondicionamiento mostrado en la Figura 3. Así, se obtuvieron los valores mostrados en la Tabla 2, y se obtuvo que la curva descrita en la Figura 6, es similar a la propuesta por el fabricante, pero presenta una caída de voltaje aportada por el divisor de tensión. Sin embargo, el voltaje arrojado por las mediciones del sensor presenta una disminución respecto al obtenido para la hoja blanca, esto se debe a que  como el objeto es de forma esférica, la detección se realiza aproximadamente un centímetro por detras de la parte frontal, debido a que el sensor detecta un amplio rango de la luz reflejada y no basta con la cantidad reflejada por el punto más externo de la vista frontal. Además, influye la forma en que el anime absorbe la pintura, ya que el color no es parejo alrededor de la pelota.


![Tabla Sharp rojo](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Tabla%20de%20valores%20caracter%C3%ADsticos%20del%20Sharp%20objeto%20rojo.JPG)

![Grafico Sharp luego del canal de acondicionamiento](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Grafico%20Caracter%C3%ADstica%20del%20Sharp%20objeto%20rojo.JPG)

_**Figura 6: Curva característica del sensor para una superficie roja chavista.**_

##
Luego de verificar que el voltaje no sobrepasara los 3V, se procedió a conectar el sensor con la etapa del canal de adquisición al DEMOQE, así obtener valores ADC para cada medida. Con el voltaje correspondiente a distintas distancias elegidas como referencia, se tomó el valor de ADC obtenido para cada uno. Así, se realizó una tabla para graficar los valores de distancia vs. ADC y se halló la ecuación de la tendencia exponencial de esta curva.

En primer lugar, para la columna derecha correspondiente a los sonidos naturales:

![Tabla sonidos naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Sharp%20Sonidos%20Naturales1.JPG)

_**Tabla 3: Valores para el sensor de sonidos naturales.**_
##
![Grafico sonidos naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Sharp%20Sonidos%20Naturales1.JPG)

_**Gráfico 3: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Naturales.**_
##
La ecuación exponencial obtenida es![ecuacion naturales](https://github.com/Lira-Electronica/HardwareL/blob/master/ecuacion%20para%20la%20caracterizacion%20sensor%20sharp%20naturales.JPG), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

Luego, para la columna izquierda de los sonidos sostenidos, se hicieron las mismas mediciones hechas para la columna derecha:

![Tabla sonidos sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Sharp%20Sonidos%20Sostenidos1.JPG)

_**Tabla 4: Valores para el sensor de sonidos sostenidos.**_


![Grafico sonidos sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Sharp%20Sonidos%20Sostenidos1.JPG)

_**Gráfico 4: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Sostenidos.**_
##
La ecuación exponencial en este caso es ![ecuacion sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/ecuacion%20para%20la%20caracterizacion%20sensor%20sharp%20sostenidos.JPG), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.
