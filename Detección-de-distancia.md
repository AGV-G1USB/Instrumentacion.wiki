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

La ecuación exponencial obtenida es ![ecuacion color blanco](https://github.com/AGV-G1USB/Instrumentacion/blob/master/ecuacion%20para%20el%20color%20blanco.png), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

![](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Tabla%20de%20valores%20caracter%C3%ADsticos%20del%20Sharp%20objeto%20blanco.JPG)

![](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Grafico%20Caracter%C3%ADstica%20del%20Sharp%20objeto%20blanco.jpg)

_**Figura 5: Curva característica del sensor para una superficie blanca.**_

##
Luego, se realizaron las medidas correspondientes para una pelota de anime pintada de rojo chavista, y se consideró el circuito de acondicionamiento mostrado en la Figura 3. Así, se obtuvieron los valores mostrados en la Tabla 2, y se obtuvo que la curva descrita en la Figura 6, es similar a la propuesta por el fabricante, pero presenta una caída de voltaje aportada por el divisor de tensión. Sin embargo, el voltaje arrojado por las mediciones del sensor presenta una disminución respecto al obtenido para la hoja blanca, esto se debe a que  como el objeto es de forma esférica, la detección se realiza aproximadamente un centímetro por detras de la parte frontal, debido a que el sensor detecta un amplio rango de la luz reflejada y no basta con la cantidad reflejada por el punto más externo de la vista frontal. Además, influye la forma en que el anime absorbe la pintura, ya que el color no es parejo alrededor de la pelota.

La ecuación exponencial obtenida es ![ecuacion color rojo chavista](https://github.com/AGV-G1USB/Instrumentacion/blob/master/ecuacion%20para%20el%20color%20rojo.png), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.

![Tabla Sharp rojo](https://github.com/AGV-G1USB/Instrumentaci-n/blob/master/Tabla%20de%20valores%20caracter%C3%ADsticos%20del%20Sharp%20objeto%20rojo.JPG)

![Grafico Sharp color rojo](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Grafico%20Caracter%C3%ADstica%20del%20Sharp%20objeto%20rojo.jpg)

_**Figura 6: Curva característica del sensor para una superficie roja chavista.**_

##

En la Figura 7, se muestra el algoritmo que permite la detección de objetos con el sensor Sharp, una vez que está dispuesto en el AGV.

![](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Diagrama%20de%20Flujo%20del%20sensor%20de%20proximidad.png)

##
[Regresar a la página anterior](https://github.com/AGV-G1USB/Instrumentacion/wiki)
