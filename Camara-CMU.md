Se contará con una cámara CMU-CAM v1, que consta de un microcontrolador SX28 conectado a una cámara OV6620 Omnivision CMOS, y en conjunto permiten extraer datos de la cámara y ser enviados a otro dispositivo vía puerto serial. Entre las características de esta cámara, se tienen:

* Resolución 80x143.
* 17 fotogramas por segundo.
* 115.200 / 38.400 / 19.200 / 9600 baudios de comunicación serial.
* Detecta objetos y suministra las coordenadas en las que se ubica el centroide de este.
* Detecta automáticamente un color.
* Recopila datos de color medio y varianza.
* Transfiere un mapa de bits binarios en tiempo real de los píxeles rastreados en una imagen.

Esta cámara es usada en la parte delantera del vehículo AGV, conectada vía puerto serial con el microcontrolador MCF51QE128, que envía un comando a la cámara para recibir de ella los parámetros requeridos de la imagen que se está percibiendo. En este caso, la cámara se usará para detectar una pelota que esté frente a ella para enviar las dimensiones y las coordenadas del centroide al microcontrolador, y así decidir en qué sentido mover las ruedas del vehículo para centrar el carrito frente a la pelota y poder atraparla para proceder a llevarla al lugar requerido. 
El proceso a seguir de la cámara frontal para la detección de la pelota, en conjunto con el microcontrolador se ilustra en la _Figura 1_.

![Algoritmo CMU](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Algoritmo%20camara%20CMU.png)

Inicialmente, se ajustó el foco de la cámara usando la interfaz hecha en Java suministrada por esta para su configuración. A su vez, se obtuvieron los valores de R, G y B mínimos y máximos más óptimos para que la cámara detecte correctamente la pelota que se le coloque delante.

![Track color](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Tabla%20del%20rango%20utilizado%20para%20realizar%20el%20track%20color.png)

Se hicieron los ajustes correspondientes a la cámara para que esta trabaje a 9600 baud y por medio del puerto serial TTL, para esto, los dos jumpers deben estar colocados en su posición, y debe ser retirado el encapsulado RS232.

Para que la cámara devuelva los parámetros necesarios, a esta deben enviarse ciertos comandos, estos se envían vía el microcontrolador MCF51QE128, se envía inicialmente el comando RS/r, este comando se usa para resetear la visión de la cámara, lo usamos cada vez que se quiere obtener un nuevo valor de esta.

Posteriormente, se envía el comando TC, con los parámetros de color mínimos y máximos establecidos anteriormente, este comando es usado para que la cámara detecte el objeto del color establecido y nos envía de vuelta los siguientes parámetros:

* mx: valor del centro de masa en X.
* my: valor del centro de masa en Y.
* x1: el valor X de la esquina izquierda. 
* y1: el valor Y de la esquina izquierda. 
* x2: el valor X de la esquina derecha. 
* y2: el valor X de la esquina derecha.
* pixels: cantidad de pixeles detectados.


##
[Regresar a la página anterior](https://github.com/AGV-G1USB/Instrumentacion/wiki)
