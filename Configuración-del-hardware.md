Inicialmente, se utiliza una tarjeta _Arduino UNO_ para probar cada uno de los sensores que se utilizarán en el proyecto.
<br><br>
Para tal fin, se realizan montajes simples y se utilizan programas sencillos que son cargados en la tarjeta, con el fin de mostrar los valores de las mediciones realizadas por cada sensor.
<br><br>

## Configuración del sistema ##
  - [Sensores _DHT11_ y _DHT22_](#sensores-dht11-y-dht22)
  - [Sensores _MQ7_ y _MQ135_](#sensores-mq7-y-mq135)
  - [Requerimientos para los sensores](#requerimientos-para-los-sensores)
  - [Configuración de las tarjetas _Arduino UNO Wifi_](#configuración-de-las-tarjetas-arduino-uno-wifi)
  - [Configuración _Raspberry Pi 3_](#configuración-de-la-raspberry-pi-3)
  - [Descarga del respositorio y manos a la obra](#descarga-del-repositorio-y-manos-a-la-obra)
  - [_Wiki_](#wiki)

### Sensores _DHT11_ y _DHT22_ ### 
En la librería descargada [**SimpleDHT**](https://github.com/winlinvip/SimpleDHT) se encuentran ejemplos de la utilización de cada uno de los sensores.
<br><br>
Se hará uso de los programas `DHT11Default.ino` y `DHT22Default.ino`
<br><br>
En cuanto a los esquemas de conexión de los sensores se utilizan los que se encuentran referenciados en el siguiente [tutorial](http://www.naylampmechatronics.com/blog/40_Tutorial-sensor-de-temperatura-y-humedad-DHT1.html)
### Sensores _MQ7_ y _MQ135_ ### 
Estos sensores análogos son sensibles a diferentes gases ambientales
