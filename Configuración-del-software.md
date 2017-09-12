La tarjeta _Raspberry Pi 3_ ha sido configurada inicialmente con la instalación de algunas herramientas útiles para la implementación del servidor _back-end_ y el cliente _front-end_ de la aplicación _web_ que se implementa en el sistema.
<br><br>
A continuación se hace una breve explicación de las herramientas ya instaladas.

## Herramientas ya instaladas ##

  - [_Mosquitto MQTT_](#mosquitto-mqtt)
  - [_MongoDB_](#mongodb)
  - [_NodeJS_](#nodejs)

### _Mosquitto MQTT_ ### 

Uno de los protocolos utilizados para el envío y recepción de datos provenientes de sensores en el marco de _IoT_ es el _MQTT_ (_Message Queue Telemetry Transport_) que consiste en un protocolo de mensajería de publicación/suscripción extremadamente ligero, que permite la comunicación _Machine to machine_ (M2M). En este protocolo existe un controlador central, llamado broker, que envía, filtra y prioriza las solicitudes que llegan de los nodos subscriptores. 
<br><br>
Los mensajes enviados por los sensores o sistemas embebidos mediante este protocolo deben definir dos elementos que incluyen mensaje y topic para el _MQTT broker_. El mensaje, es una cadena de caracteres que contiene los datos a compartir con los subscriptores al topic, mientras que este último es otra cadena que permite filtrar y decidir quiénes pueden recibir el mensaje, mediante subscripción.
<br><br>
De esta manera, se pueden integrar datos provenientes de diversas fuentes, que envían sus mensajes a los topics correctos, ayudando así a la solución de los problemas causados por la heterogeneidad de las fuentes de datos.
<br><br>
Teniendo en cuenta el hardware a utilizar, así como las características de tecnologías basadas en filosofía libre, se necesita un _broker MQTT_ que permita realizar los procesos de publicación / suscripción en la _Raspberry_.
<br><br>
Para este fin se decide utilizar _Mosquitto_, un bróker MQTT  de código abierto, desarrollado por _Eclipse Foundation_. Este broker se puede integrar con sensores de baja potencia o dispositivos móviles como teléfonos, mini computadores como la _Raspberry_ o microcontroladores como _Arduino_.
<br><br>
En el siguiente [enlace](https://mosquitto.org/man/mosquitto-8.html) se encuentra la documentación correspondiente a _Mosquitto_
<br><br>
Este broker, cuenta principalmente con dos métodos `mosqutto_sub`, que se utiliza para suscribirse a los tópicos  y `mosqutto_pub` que sirve para publicar mensajes en los tópicos.
<br><br>
Con el fin de probar la conexión de la _Raspberry_ con _Mosquitto_ se hace una prueba abriendo dos terminales, uno de ellos será el suscriptor a un tópico específico y el otro publicará un mensaje en el tópico en cuestión.
<br><br>
El comando del suscriptor será: `mosquitto_sub -t topic`
<br><br>
Por otra parte el comando para quien publica es: `mosquitto_pub -h IP_Address -t topic -m "mensaje"`
<br><br>
El valor de IP_Address debe ser reemplazado por la dirección del _host_ al cual se comunicará _Mosquitto_
<br><br>
Si todo funciona correctamente, verás como la palabra **mensaje** será visible en la terminal del suscriptor.

### _MongoDB_ ### 


### _NodeJS_ ### 

