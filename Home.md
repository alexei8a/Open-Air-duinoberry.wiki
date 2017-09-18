<h1 align="center">
  ¡Bienvenido a la wiki de Open-Air-duinoberry!
</h1>

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/nodeJS/sensores/public/img/airduinoberry.png">
  <br><br>
</p>

 Esta es una iniciativa, basada en el _software_  y el _hardware_ libre, que hace interoperables los datos de sensores heterogéneos en el marco de Internet de las Cosas
  <br><br>
   Aquí se presenta un sistema de medición y monitoreo de algunas de las variables ambientales relacionadas con la **_calidad del aire_**, a saber: **temperatura**, **humedad**, **presión atmosférica**, **densidad de polvo** y **concentraciones de monóxido y dióxido de carbono, metano y óxidos de nitrógeno**. 
   <br><br>
Los datos capturados por los sensores son integrados mediante el microcontrolador central de una tarjeta _Arduino_ la cual establece comunicación _Wifi_ con un servidor _Web_, embebido en una _Raspberry Pi 3_, que mediante el uso del protocolo _MQTT_ y el entorno de ejecución para _JavaScript_, _NodeJS_, facilita la inserción de los datos en una base de datos de _MongoDB_, con la cual se interactúa desde el servidor utilizando el lenguaje de intercambio _JSON_ para hacer interopreables los datos. 
   <br><br>
Además, el servidor implementa métodos para el tratamiento y visualización de datos por medio de un cliente basado en un navegador _Web_, lo cual hace que sean visibles desde diversidad de dispositivos.


Si necesitas ayuda con la configuración y puesta en marcha del proyecto, visita el siguiente [enlace](https://github.com/alexei8a/Open-Air-duinoberry), allí encontrarás los pasos a seguir para comenzar a utilizar tu sistema.

En cada una de las secciones de esta _Wiki_ se describe de manera detallada cada uno de los módulos que componen el sistema.


1. [Configuración del _hardware_](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-hardware)
1. [Configuración del _software_](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-software)
1. [Módulo de registro de dispositivos y sensores](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Módulo-de-registro-de-dispositivos-y-sensores)
1. [Módulo de mediciones, envío de datos por _MQTT_ y generación de alertas](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Módulo-de-mediciones,-envío-de-datos-por-MQTT-y-generación-de-alertas)
1. [Módulo de visualización](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Módulo-de-visualización)
1. [Ejecución del sistema](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Ejecución-del-sistema)

Básicamente, el sistema se integra mediante la utilización de estos módulos, herramientas y dispositivos como se observa en la siguiente figura.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/Integraci%C3%B3n%20Airduino.png">
  <br><br>
</p>


