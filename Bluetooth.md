En principio, la comunicación entre las cámaras aérea y frontal con el microcontrolador será vía cable serial para recibir los datos enviados por las cámaras o en sentido contrario, para así tener un mejor manejo de los datos.
 
Se requiere que el vehículo llegue a estar desconectado completamente de cualquier tipo de conexión, es por esto que se cuenta con un adaptador serial eb501-SER OEM Bluetooth a bordo del vehículo con una antena WCR2400, para que este pueda recibir información de la PC de manera inalámbrica.

Algunas de las características del Bluetooth:

* Potencia de transmisión +6dBm (máx.).
* Sensibilidad del receptor -85dBm.
* Temperatura de funcionamiento -15° a 70°C.
* Alimentación de fuente 3.3VDC, 5VDC, o 5.5 a 14VDC.
* Consumo de corriente: 
   * 115.2kbps transferencia de datos (RS232): 46 mA.
   * 115.2kbps de transferencia de datos (5V): 34 mA.
   * 115.2kbps de transferencia de datos (3.3V): 25 mA.
   * Sin conexión: 3mA.

Algunas de las características de la Antena:
* Frecuencia de 2.4 - 2.5GHz.
* Polarización vertical.
* Impedancia nominal 50 Ohms.
* Temperatura de funcionamiento -40° a 80°C.
* Manejo de potencia RF 50 Watts.
* ½ dipolo coaxial de onda.
* El embrague permite una rotación de 360.
* Elemento flexible

![Bluetooth](https://github.com/AGV-G1USB/Instrumentacion/blob/master/Imagen%20Bluetooth.PNG)

Para configurar el Bluetooth se presiona el boton de _RESET_, se enciende y se le coloca el nombre y la clave. Luego, se procedió a mandar datos por serial, por lo que se utilizó la libreria _Serial_ de Python.


##
[Regresar a la página anterior](https://github.com/AGV-G1USB/Instrumentacion/wiki)
