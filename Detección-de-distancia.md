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

_**Figura 2: Diagrama de Bloques del Sensor Infrarrojo Sharp(Imagen)**_
##

![Conexiones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Sharp%20Conexiones.JPG)

_**Figura 3: Imagen del Sensor Infrarrojo Sharp (Imagen)**_
##

Inicialmente, se conoce que el voltaje máximo que proporciona el sensor, puede llegar a 3.3V, por lo que se debe utilizar un circuito de acondicionamiento para verificar que no sobrepase los 3V que soporta el Microcontrolador. Se utilizó la siguiente configuración:

##
![Conexiones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/pines%20Sharp.JPG)

_**Figura 4: Conexiones del sensor.**_
##
Una de las características de este sensor, es que para distancias menores a 10cm los valores de tensión obtenidos tienen altas variaciones y por lo tanto no se suele utilizar este rango de distancias como referencia. Estas variaciones se observan en la Figura 


El proceso a seguir del sensor infrarrojo para detectar un objeto se muestra en la Fig


![Caracterizaciones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20caracteristicas%20sharp.JPG)

_**Tabla 1: Características del sensor Sharp.**_
##
![Grafico caracterizaciones Sharp](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Caracteristicas%20Sharp.JPG)

_**Gráfico 1: Características de salida del sensor Sharp.**_
##
Los valores de tensión obtenidos sobrepasan los 3V, por lo que se debe pasar este sensor por el canal de acondicionamiento y de esta manera tener valores de tensión menores, así proteger el DEMOQE.

![Tabla Sharp luego del canal de acondicionamiento](https://github.com/Lira-Electronica/HardwareL/blob/master/Tabla%20Caracteristicas%20Sharp%20luego%20del%20canal%20de%20acondicionamiento.JPG)

_**Tabla 2: Características del sensor Sharp en la salida del canal de acondicionamiento.**_
##
![Grafico Sharp luego del canal de acondicionamiento](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Caracteristicas%20Sharp%20luego%20del%20canal%20de%20acondicionamiento.JPG)

_**Gráfico 2: Características de salida del sensor Sharp.**_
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
##
![Grafico sonidos sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/Grafico%20Sharp%20Sonidos%20Sostenidos1.JPG)

_**Gráfico 4: Medidas de ADC vs Distancias del Sensor correspondiente a los Sonidos Sostenidos.**_
##
La ecuación exponencial en este caso es ![ecuacion sostenidos](https://github.com/Lira-Electronica/HardwareL/blob/master/ecuacion%20para%20la%20caracterizacion%20sensor%20sharp%20sostenidos.JPG), con esta ecuación se obtiene con mayor precisión las distancias para cada nota.
