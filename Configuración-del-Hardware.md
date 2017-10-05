Inicialmente, se utiliza una tarjeta _Arduino UNO_ para probar cada uno de los sensores que se utilizarán en el proyecto.
<br><br>
Para tal fin, se realizan montajes simples y se utilizan programas sencillos que son cargados en la tarjeta, con el fin de mostrar los valores de las mediciones realizadas por cada sensor.
<br><br>
A continuación se muestra una tabla que resume las principales caracteristicas de los sensores utilizados en el proyecto.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/tabla.png">
</p>

## Configuración ##

  - [Configuración de los sensores individualmente](#configuración-de-los-sensores-individualmente)
  - [Configuración de los dispositivos de medición](#configuración-de-los-dispositivos-de-medición)

## Configuración de los sensores individualmente ##

A continuación se hace una breve explicación de cada uno de los sensores utilizados y su configuración general.

  - [Sensores _DHT11_ y _DHT22_](#sensores-dht11-y-dht22)
  - [Sensores _MQ7_ y _MQ135_](#sensores-mq7-y-mq135)
  - [Sensor _BMP180_](#sensor-bmp180)
  - [Sensor _GP2Y1010AU0F_](#sensor-gp2y1010au0f)
  - [Sensor _GPS Neo-6m_](#sensor-gps-neo-6m)

### Sensores _DHT11_ y _DHT22_ ### 
Estos sensores constan de tres terminales, de las cuales una es la salida digital del sensor y las otras dos son la alimentación del mismo (5V y GND).
<br><br>
El _DHT11_ funciona para mediciones de temperatura entre 0 y 50ºC, ofreciendo una precisión de ±2ºC. En cuanto a la humedad relativa, su rango de funcionamiento es de 20 a 90% de humedad en el aire, con una precisión de ±5%. Sin embargo, estas condiciones pueden variar de acuerdo a la temperatura de operación del sensor. Para mayores especificaciones, se puede revisar su [datasheet](http://www.micropik.com/PDF/dht11.pdf)
<br><br>
Por su parte el _DHT22_ funciona para mediciones de temperatura entre -40 y 80ºC, ofreciendo una precisión de ±0.5ºC. En cuanto a la humedad relativa, su rango de funcionamiento es de 0 a 100% de humedad en el aire, con una precisión de ±2%. Sin embargo, al igual que con el DHT11, estas condiciones pueden variar de acuerdo a la temperatura de operación del sensor. Para mayores especificaciones, se puede revisar su [datasheet]( https://www.sparkfun.com/datasheets/Sensors/Temperature/DHT22.pdf)
<br><br>
Ambos sensores incluyen un componente de medida de humedad que funciona de manera resistiva, y un termistor NTC para la medida de temperatura. Las señales de medición se conectan con un microcontrolador que las digitaliza en 8 bits para dar una medición digital de las variables.
<br><br>
En la librería descargada [**SimpleDHT**](https://github.com/winlinvip/SimpleDHT) se encuentran ejemplos de la utilización de cada uno de los sensores.
<br><br>
Se hará uso de los programas `DHT11Default.ino` y `DHT22Default.ino`
<br><br>
En cuanto a los esquemas de conexión de los sensores se utilizan los que se encuentran referenciados en el siguiente [tutorial](http://www.naylampmechatronics.com/blog/40_Tutorial-sensor-de-temperatura-y-humedad-DHT1.html)

### Sensores _MQ7_ y _MQ135_ ### 
Estos sensores análogos son sensibles a diferentes gases ambientales como: **Monóxido de Carbono** (CO) (_MQ7_) y **Dióxido de carbono** (CO2), **Óxidos de nitrógeno** (NOx) y **Amoniaco** (NH3) (_MQ135_).
<br><br>
Estos sensores, constan de cuatro terminales, una de ellas es una salida análoga, otra es una salida digital y las demás se usan para alimentación del dispositivo (5V y GND).
<br><br>
El _MQ7_ es capaz de medir la concentración de (CO) en el aire en un rango de 10 a 10000 ppm, con una sensibilidad de ±3%. Para mayores especificaciones, se puede revisar su [datasheet](https://www.sparkfun.com/datasheets/Sensors/Biometric/MQ-7.pdf)
<br><br>
Dependiendo de los valores de las resistencias de carga, el _MQ135_ puede medir gases como el dióxido de carbono, el metano, entre otros. Para mayores especificaciones, se puede revisar su [datasheet]( https://www.olimex.com/Products/Components/Sensors/SNS-MQ135/resources/SNS-MQ135.pdf)
<br><br>
Para la correcta utilización de estos sensores, se hace necesario realizar una calibración consistente en conectarlo a una fuente de alimentación durante 24 horas continuas y posteriormente ajustar las resistencias de carga para realizar la medición. El ajuste de las resistencias  de carga y curvas de calibración de los sensores se hizo basado en el siguiente [proyecto](https://github.com/UlisesGascon/Calidad-del-Aire)
<br><br>
Además, se requiere utilizar el conversor Análogo – Digital con que cuenta el microcontrolador de la tarjeta, para obtener una lectura digital de la concentración de los gases en el aire.
<br><br>
En cuanto a los esquemas de conexión de los sensores se utilizan los que se encuentran referenciados en el siguiente [tutorial](http://www.naylampmechatronics.com/blog/42_Tutorial-sensores-de-gas-MQ2-MQ3-MQ7-y-MQ13.html)

### Sensor _BMP180_ ### 
Este sensor digital, funciona con un voltaje de 3.3V y es capaz de medir presión atmosférica con una precisión de 0.12 hPa en condiciones normales. Para estas mediciones usa un principio piezo-resistivo.
<br><br>
En cuanto a la medición de temperatura, el componente sensor se basa en el principio resistivo, llegando a obtener mediciones de una precisión alrededor de los 0.5°C.
<br><br>
La señal de salida del sensor utiliza el bus de comunicación _I2C_ (Interfaz de 2 cables) que se conectan a las entradas análogas _A4_ y _A5_ de la tarjeta _Arduino_ para su funcionamiento. Para mayores detalles, puedes revisar su [datasheet](https://cdn-shop.adafruit.com/datasheets/BST-BMP180-DS000-09.pdf)
<br><br>
Teniendo en cuenta que se ha descargado la librería [**SFE_BMP180**](https://github.com/LowPowerLab/SFE_BMP180) y que en ella se encuentran ejemplos de funcionamiento, se carga el programa `SFE_BMP180_example.ino` con el fin de hacer las pruebas.
<br><br>
Para la conexión del sensor, se usa el siguiente [tutorial](https://hetpro-store.com/TUTORIALES/bmp180-sensor-barometrico/)

### Sensor _GP2Y1010AU0F_ ### 
Este sensor, se basa en el principio óptico para su funcionamiento. Internamente tiene un _LED_ infrarrojo que se conecta a una de las salidas digitales de la _Arduino_ y que por medio de principios ópticos es capaz de medir la densidad de polvo presente en el aire. 
<br><br>
Su estructura básica consta de 6 terminales (2 para la alimentación del sensor 5V y GND, otros 2 para la alimentación del _LED_ y los otros 2 para la conexión de un condensador y la salida del sensor).
<br><br>
La señal proveniente del sensor es análoga, por lo cual debe hacerse un proceso de calibración del sensor para obtener las mediciones.
<br><br>
De acuerdo con su [datasheet](https://www.sparkfun.com/datasheets/Sensors/gp2y1010au_e.pdf), este sensor es capaz de medir concentraciones de hasta 0.1mg/m3.
<br><br>
Para la conexión del sensor y la programación de la _Arduino_ se utilizó el siguiente [tutorial](http://www.instructables.com/id/How-to-Interface-With-Optical-Dust-Sensor/).

### Sensor _GPS Neo-6m_ ### 
Este sensor de ubicación geográfica consta de 4 terminales, 2 de ellos para alimentación (5V y GND) y los otros 2 para comunicación serial (Tx y Rx) utilizada para enviar los datos de posicionamiento provenientes de los satélites.
<br><br>
La señal de salida del sensor es conectada a un puerto serial de la tarjeta _Arduino_ con el fin de recibir la comunicación para que el programa cargado en la tarjeta tenga acceso a las variables de latitud y longitud.
<br><br>
El sistema GPS incorporado en este sensor presenta dificultades para el posicionamiento cuando se prueba en interiores, haciendo necesario que se ubique cerca de las ventanas. Por otra parte, en espacios abiertos el sensor presenta un mejor rendimiento. Para conocer más detalles del módulo sensor puedes visitar su [datasheet](https://www.u-blox.com/sites/default/files/products/documents/NEO-6_DataSheet_(GPS.G6-HW-09005).pdf)
<br><br>
Para la conexión del sensor se utiliza el siguiente [tutorial](http://www.naylampmechatronics.com/blog/18_Tutorial-M%C3%B3dulo-GPS-con-Arduino.html), pero el código cargado a la _Arduino_ se obtiene de los ejemplos de la librería [**TinyGPS++**](http://arduiniana.org/libraries/tinygpsplus/).

## Configuración de los dispositivos de medición ##

En esta sección se presentan las características relevantes de los dispositivos de medición que se implementan con el uso de las tarjetas _Arduino_.

  - [Disposiciones generales](#disposiciones-generales)
  - [_Arduino UNO_](#arduino-uno)
  - [_Arduino UNO Wifi 1 y 2_](#arduino-uno-wifi-1-y-2)

### Disposiciones generales ###

Después de haber probado cada uno de los sensores, se procede a hacer la conexión de cada uno de ellos a los dispositivos correspondientes, de acuerdo a la siguiente distribución:

| Tarjeta _Arduino_ | Sensores conectados | Protocolo de comunicación | Programa cargado en la tarjeta | Esquema de conexión |
| ----- | ---- | ---- | ---- | ---- |
| _UNO Wifi_ | _MQ7_, _BMP180_ y _DHT11_ | MQTT | `CO_DHT11_BMP_MQTT.ino` | `MQ7_DHT11_BMP180.fzz` |
| _UNO Wifi 2_ | _MQ135_, _GP2Y1010AU0F_ y _DHT22_ | MQTT | `CO2_DHT22_Polvo_MQTT.ino` | `MQ135_DHT22_GPY.fzz` |
| _UNO_ | _GPS Neo-6m_ | Comunicación serial | `StandardFirmdata` disponible en la librería `Firmdata` | `GPS.fzz` |

Los programas de _Arduino_ y los esquemas de conexión de _Fritzing_ se encuentran disponibles en las carpetas [**Arduino**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/Arduino) y [**Fritzing**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/Fritzing) del repositorio.

### _Arduino UNO_ ###

Esta tarjeta de desarrollo tiene conectado únicamente el _GPS_ y se comunicará con la _Raspberry Pi 3_ mediante la comunicación serial propia del cable _USB_. 
<br><br>
El esquema de conexión `GPS.fzz` se encuentra disponible en la carpeta **Fritzing** del [repositorio](https://github.com/alexei8a/Open-Air-duinoberry)

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/GPS_bb.png">
</p>

La tarjeta _Arduino_ es programada con el _sketch_ `StandardFirmdata` disponible en la librería `Firmdata` del _Arduino IDE_. Se utiliza este programa para que esta tarjeta se comunique con la _Raspberry_ mediante un código escrito en _NodeJS_ que utiliza _Jhonny-five_ para adquirir los datos y hacer su procesamiento.
<br><br>
Para hacer una prueba inicial se utiliza el siguiente [tutorial](http://johnny-five.io/news/johnny-five-gps-class/) con el fin de adquirir los datos de latitud y longitud del sistema, que serán cargados en el servidor.
<br><br>
Esta tarjeta únicamente envía el dato inicial de posicionamiento del sistema, pues se supone que éste se encuentra fijo.


### _Arduino UNO Wifi 1 y 2_ ###
Estas tarjetas tienen internamente un módulo _ESP8266_ que les permite conectarse a internet. Además, tienen una interfaz de configuración _MQTT_ que permite utilizar máximo 3 tópicos para el envío y recepción de mensajes.
<br><br>
Los tópicos utilizados contienen el nombre del dispositivo central y del sensor en cuestión. Un ejemplo de tópico es: `arduinoUNOWifi/MQ7`.
<br><br>
Los mensajes enviados por los sensores se encuentran en el lenguaje de intercambio [_JSON_](#json), que facilita su entendimiento tanto por los humanos como por las máquinas.
<br><br>
En cada una de estas tarjetas se conectan 3 sensores, con el fin de utilizar un tópico _MQTT_ por cada uno de ellos.
<br><br>
Los diagramas de conexión `MQ7_DHT11_BMP180.fzz` y `MQ135_DHT22_GPY.fzz` se encuentran disponibles en la carpeta [**Fritzing**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/Fritzing) del repositorio. De igual manera, los códigos _Arduino_  correspondientes: `CO_DHT11_BMP_MQTT.ino`  y  `CO2_DHT22_Polvo_MQTT.ino` se pueden encontrar en la carpeta [**Arduino**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/Arduino) del mismo repositorio.
<br><br>
Esquema de conexión para los sensores _MQ7_, _DHT11_ y  _BMP180_.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/MQ7_DHT11_BMP180_bb.png">
</p>

Esquema de conexión para los sensores _MQ135_, _DHT22_ y  _GP2Y1010AU0F_.
<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/MQ135_DHT22_GPY_bb.png">
</p>


Las mediciones de cada uno de los sensores son enviadas por el protocolo _MQTT_ hacia el **broker** cada 30 segundos. Sin embargo, este tiempo puede ser modificado fácilmente al cambiar el valor del _delay_ en los códigos _Arduino_

### JSON ###
Formato de texto bastante ligero que es de fácil lectura y escritura tanto para los humanos como para las máquinas, siendo independiente del lenguaje que lo genere.
<br><br>
De manera general un documento _JSON_ se compone de dos estructuras: una colección de pares nombre/valor y una lista ordenada de valores.
<br><br>
Para mayor información sobre _JavaScript Object Notation (JSON)_ puedes visitar el siguiente [enlace](https://www.w3schools.com/js/js_json_intro.asp)
<br><br>
Un ejemplo de los JSON enviados por los sensores es `"{\"CO\":12}"` donde la clave CO representa la variable de medida, y el valor 12 es el dato medido por el sensor.