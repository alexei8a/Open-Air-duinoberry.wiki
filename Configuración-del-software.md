La tarjeta _Raspberry Pi 3_ ha sido configurada inicialmente con la instalación de algunas herramientas útiles para la implementación del servidor _back-end_ y el cliente _front-end_ de la aplicación _web_ que se implementa en el sistema.
<br><br>
A continuación se hace una breve explicación de las herramientas ya instaladas y otras que se deben instalar.

## Herramientas ##
  - [Herramientas ya instaladas en la configuración básica](#herramientas-ya-instaladas-en-la-configuración-básica)
  - [Herramientas y módulos a instalar](#herramientas-y-módulos-a-instalar)
  - [_API's_ y lenguajes utilizados para el _front-end_](#apis-y-lenguajes-utilizados-para-el-front-end)

## Herramientas ya instaladas en la configuración básica ##

En esta sección se hace explican algunos detalles relevantes de las herramientas que se han instalado en la configuración inicial del sistema.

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
El comando del suscriptor será: `mosquitto_sub -t "topic"`
<br><br>
Por otra parte el comando para quien publica es: `mosquitto_pub -h IP_Address -t "topic" -m "mensaje"`
<br><br>
El valor de IP_Address debe ser reemplazado por la dirección del _host_ al cual se comunicará _Mosquitto_
<br><br>
Si todo funciona correctamente, verás como tu **mensaje** será visible en la terminal del suscriptor.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/raspi2raspi.png">
</p>


### _MongoDB_ ### 
En este punto, los datos provenientes de los sensores, han llegado a la _Raspberry_ vía _MQTT_, y se hace necesario almacenarlos en una base de datos que  pueda ser accedida por las aplicaciones que integran los datos.
Para la selección de esta base de datos, se usa el criterio de tecnología libre que se ha aplicado en todo el proyecto. De esta manera, se elige una base de datos NoSQL (_Not Only SQL_)  que permite un enfoque hacia la gestión de datos y el diseño de base de datos de utilidad para conjuntos de datos distribuidos, como los provenientes de los sensores.
<br><br>
Por tal motivo, se selecciona la herramienta _MongoDB_, que en lugar de guardar los datos en tablas como se hace en las base de datos relacionales, MongoDB guarda estructuras de datos en documentos similares a _JSON_, facilitando la integración de los datos en aplicaciones de manera rápida.
<br><br>
_MongoDB_ organiza sus bases de datos en colecciones, y dentro de ellas se insertan documentos en los que se tiene un identificador y un valor asignado para esta variable, soportando así consultas dinámicas más eficientes que en otros sistemas de bases de datos. Además, la estructura de los documentos no es estática, lo cual permite mayor flexibilidad en el proceso de modelado de los datos, haciendo que la escalabilidad del sistema se facilite,  lo cual permite hacer actualizaciones más rápidamente.
<br><br>
Para conocer más sobre _MongoDB_ puedes ver los videotutoriales disponibles en el siguiente [enlace](https://codigofacilito.com/cursos/mongodb)

### _NodeJS_ ### 
Este entorno de ejecución de _Javascript_ utiliza como gestor de paquetes _npm_ que consiste en un amplio repositorio de _API's_ e interfaces que son importadas fácilmente en los programas desarrollados en _NodeJS_.
<br><br>
_NodeJS_ utiliza entradas y salidas asíncronas que pueden ejecutarse concurrentemente en gran cantidad en un único hilo de ejecución. De esta manera, este entorno de ejecución, responde a aplciaciones que hacen muchas solicitudes en un pequeño lapso de tiempo, mediante la utilización de funciones _callback_.
<br><br>
De esta manera, _NodeJS_ se convierte en una herramienta útil para el procesamiento de las mediciones provenientes de los sensores que se efectuarán constantemente durante la ejecución del código.
<br><br>
_NodeJS_ cuenta con algunos "módulos básicos" compilados en el momento de la instalación. También es posible descargar nuevos módulos mediante el uso de _npm_ o mediante la carga de archivos _JavaScript_.
<br><br>
Para la creación de un proyecto en _NodeJS_ se crea una carpeta raíz para el proyecto, y después de ingresar a ella en una **terminal** se hace la incialización del proyecto con el comando `npm init` que pregunta los datos iniciales del proyecto y creará un archivo llamado `package.json` con las respuestas a las preguntas realizadas al ejecutar el comando.
<br><br>
Este archivo `package.json` contiene todas las dependencias y módulos instalados para la ejecución del proyecto.
<br><br>
Para instalar un módulo se ejecuta `npm install nombre_mod --save` reemplazando nombre_mod por el nombre del módulo en cuestión. El uso del parámetro --save hace que se guarde la dependencia del módulo instalado en el archivo `package.json`
<br><br>
Cuando se importa un proyecto ya realizado, se deben verificar las depencias, entrando a la carpeta principal del proyecto y ejecutando `npm install`, de esta manera los módulos que están referenciados en el `package.json` son instalados para la ejecución del código.
<br><br>
Para más información sobre _NodeJS_ puedes revisar su [documentación](https://nodejs.org/es/docs/)

## Herramientas y módulos a instalar ##

En esta sección se hace explican algunos detalles relevantes de las herramientas y módulos de _NodeJS_ de los que hace uso el proyecto.

  - [_Redis_](#redis)
  - [Módulos _NodeJS_](#módulos-nodejs)

### _Redis_ ### 
Es un motor de base de datos en memoria que se basa en el almacenamiento de tablas _hash_ (clave/valor) que puede ser utilizado para la implementación de bases de datos persistentes.
<br><br>
Esta base de datos, compĺementa el servicio ofrecido por _MongoDB_ en el módulo de registro de dispositivos y sensores.
<br><br>
Se hace necesario realizar la instalación de este gestor como un programa aparte. En el siguiente [link](http://mjavery.blogspot.com.co/2016/05/setting-up-redis-on-raspberry-pi.html) se encuentra el proceso de instalación y puesta a punto de _redis_. Es importante aclarar que la línea `sudo update-rc.d redis defaults` debe ser modificada por `sudo update-rc.d redis_6379 defaults` para que la aplicación se ejecute cada vez que se inicia el sistema operativo correctamente.
<br><br>
Cuando ya se encuentra instalado este gestor de bases de datos, puede ser probado mediante el comando `redis-cli` a lo cual debe responder `127.0.0.1:6379>`

### Módulos _NodeJS_ ### 
A lo largo del desarrollo de los módulos componentes del _software_ embebido en la _raspberry_ se utiliza una serie de módulos que se resumen en la siguiente tabla.

 
| Módulo | Aporte al sistema |
| ----- | ----- |
| _Express_ | Infraestructura de aplicaciones _web_ _NodeJS_ que proporciona un conjunto sólido de características para las aplicaciones _web_ y móviles. Cuenta con gran variedad de métodos _HTTP_ y un _middleware_  que facilita la creación de aplicaciones |
| _Socket.io_ |Librería de _NodeJS_ que permite crear aplicaciones en tiempo real para casi todos los navegadores y dispositivos móviles, utilizando diferentes mecanismos y protocolos de transporte |
| _Jhonny-five_  | _Framework: de programación de código abierto utilizado para aplicaciones de robótica e _IoT_, que permite escribir programas para _Arduino_ y _Raspberry_ |
| _JADE_ |   Motor de plantillas de alto rendimiento, implementado con JavaScript para _NodeJS_ y navegadores. Permite realizar documentos _HTML_ para optimizar las rutas en las aplicaciones _web_  |
| _Handlebars_  | Motor de plantillas, parecido a _JADE_, que es utilizado para la creación de plantillas de tablas y gráficas. |
| _Chart.js_ | Generador de  gráficos, basado en JavaScript que simplifica la labor de elaborar diagramas y figuras basadas en datos |
| _Redis_ | Módulo _NodeJS_ que permite conectar las aplicaciones con las bases de datos de _redis_ |
| _Express-flash_ | Módulo que habilita la utilización de mensajes emergentes en el navegador, que pueden ser configurados como error, información o éxito |
| _Crypto_ | Librería que cuenta con diversidad de algoritmos para el cifrado de los datos. Se utiliza para cifrar las contraseñas antes de ser guardadas en la base de datos. También, es usada para descifrar los datos cuando es requerido |
| _Mongoose_ | Módulo que habilita la conexión de la aplicación con _MongoDB_ y que además permite la creación de modelos para la base de datos|
| _Express-session_ | Se encarga de gestionar las sesiones abiertas al crear usuarios y hacer _login_ |
| _Serve-favicon_ | Habilita la utilización de un archivo `.ico` que se usará como icono en el navegador donde se carga la aplicacipón |
| _Morgan_ | Habilita que se muestren en consola cada una de las solicitudes _GET_ y _POST_ de la _API REST_ |
| _Body-parser_ | Permite que la aplicación tome datos desde formularios y cuadros que interactúan con el usuario |
| _Cookie-parser_ | Gestiona las _cookies_ que se crean en cada sesión de usuario |
| _Path_ | Habilita que la aplicación pueda utilizar rutas de archivos |
| _Method-override_ | Permite la sobreescritura de métodos. Es útil para la implemenatción de los métodos _PUT_ de la _API REST_ |
| _Connect-redis_ | Habilita la conexión con las bases de datos _redis_ |
| _Express-mailer_ | Al ser configurado, permite que la aplicación envíe correos electrónicos |
| _MQTT_ | Gestiona la comunicación vía _MQTT_ de la aplicación, habilita la conexión con _Mosquitto_ |
| _Mongodb_ | Habilita la comunicación de la aplicación con las bases de datos de _MongoDB_. La principal diferencia con _Mongoose_ es que _MongoDB_ no permite la creación de modelos de datos |
| _Moment_ | Facilita el uso y maniṕulación de datos propios de la variable tiempo |

Todos estos módulos de _NodeJS_ son instalados en la carpeta requerida mediante el comando `npm install nombre_modulo --save` donde cada nombre de módulo se escribe en minúsculas.

### _API's_ y lenguajes utilizados para el _front-end_ ###

Las aplicaciones realizadas con _NodeJS_ pueden ser accedidas mediante un navegador _Web_, mediante la conexión con la dirección _IP_ donde se encuentra alojado el servicio, esto sin importar si se trata de un PC, un portátil, una _Tablet_, un _Smartphone_ u otra clase de dispositivo.
<br><br>
El diseño _front-end_ del cliente se basa en la interactividad y la respuesta de las aplicaciones a las solicitudes del usuario final. Para esto, se utilizan algunas técnicas, lenguajes y _API's_ que se describen en la siguiente tabla.

| Nombre | Aporte al sistema |
| ----- | ----- |
| _AJAX_ | Técnica de desarrollo web que es utilizada para la creación de aplicaciones interactivas que son ejecutadas por el cliente. mientras se mantiene una comunicación asíncrona con el servidor |
| _JQery_ |Librería amplia y versátil de JavaScript que funciona en gran variedad de navegadores y hace que las peticiones _AJAX_ y la manipulación de documentos _HTML_ se haga de manera más sencilla |
| _HTML_ | Lenguaje estándar a cargo del [**_W3C_**](https://www.w3.org/) que define la estructura básica y el código necesario para definir el contenido de un sitio _Web_ |
| _CSS_ | Lenguaje que se utiliza para describir el estilo de un documento _HTML_. Con este lenguaje se diseña el estilo de los diferentes componentes de una página web. |
| _Bootstrap_ | _Framework_ para _HTML, CSS y JavaScript_ muy popular para el desarrollo de sitios _web_ interactivos y móviles |

Las  _API's_ y _Frameworks_ utilizados no se descargan localmente, sino que son cargados mediante los _CDN_ (redes de entrega de contenidos, que básicamente son redes de computadores que tienen copias de datos en varios puntos de la red, permitiendo que los usuarios accedan rápidamente a los datos) directamente en la capa _front-end_ del cliente.
