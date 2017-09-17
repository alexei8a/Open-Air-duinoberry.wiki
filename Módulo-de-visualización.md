Este módulo se encuentra disponible en la carpeta [**/nodeJS/api**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/nodeJS/api) del repositorio.
<br><br>

En esta sección se presenta la estructura básica del módulo y las instrucciones para la ejecución y pureba del mismo.

  - [Estructura del módulo](#estructura-del-modulo)
  - [Ejecución y prueba](#ejecución-y-prueba)

## Estructura del módulo ##
La estructura básica de este módulo consta de 3 carpetas y 3 archivos que se explican a continuación:

  - [Carpetas](#carpetas)
  - [Archivos](#archivos)

### Carpetas ###

A continuación se enuncian los nombres de las carpetas existentes en este módulo, enunciando su contenido y su aporte al funcionamiento del módulo.

| Carpeta | Contenido y aporte al módulo | 
| ----- | ---- |
| public | archivo `favicon.ico` y carpetas `css`, `img` y `js`* que sirven para dar estilo a la página _Web_ que se carga del lado del cliente |
| node_modules | variedad de carpetas de instalación de los módulos que se requieren para ejecutar el archivo principal `app.js` que se encuentra en la raíz del módulo |  
| views | archivos `chart.handlebars`, `view.handlebars`** que son cargados en los archivos disponibles dentro de la carpeta `layouts` : `main.handlebars` y `main2.handlebars`***, que constituyen las plantillas para la realización de las gráficas (en tiempo real e históricas respectivamente) de las mediciones realizadas |

[*] El archivo `favicon.ico` es una imágen que carga en la parte superior izquierda del navegador al carga la aplicación. La carppeta `css` contiene una hoja de estilos para la página. Por su parte, la carpeta `img` contiene algunas imágenes que se cargan en las diferentes vistas de la aplicación. Finalmente, la carpeta `js` contiene dos archivos: `AirChart.js` y `AirChart2.js` que se encargan de recuperar los datos de las mediciones de la _URL_ en la que se almacenan en el archivo `app.js`, configurar las gráficas de cada sensor, hacer las peticiones _AJAX_ necesarias y actualizar la página usando `socket.io` para el manejo de _Websockets_.
<br><br>
[**] Archivos que permiten cargar la vista de cada una de las gráficas y una página donde se pueden ver las mediciones recuperadas de la base de datos de _MongoDB_ en formato _JSON_
<br><br>
[\*\*\*] El correo electrónico enviado por la aplicación contiene en su cuerpo una cadena de caracteres con los valores del archivo _.JSON_ recibido de los sensores.

### Archivos ###

Los archivos que se encuentran en la carpeta raíz de este módulo se explican a continuación:

| Archivo | Contenido y aporte al módulo | 
| ----- | ---- |
| `package.json` | archivo que contiene metadatos del módulo, como el nombre del autor, la licencia, palabras clave, y las dependencias de módulos necesarias para la ejecución del archivo principal `app.js`, entre otras cosas |
| `package-lock.json` | archivo complementario del `package.json` que facilita la instalación de las mismas versiones de los módulos utilizados en el proyecto cuando se ejecuta un `npm install` |  
| [`app.js`](#appjs) | archivo principal ejecutable cuando se aplica el comando `node app.js` dentro de la carpeta del módulo |  

#### `app.js` ####

Este archivo usa algunos de los módulos descritos en la sub-sección [**Módulos _NodeJS_**](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-software#módulos-nodejs) de la Configuración del _Software_.
<br><br>
La estructura del archivo contiene los `require` de los diferentes módulos a utilizar, la configuración básica de algunos de ellos como `express-mailer`.
<br><br>
También posee 4 funciones (un par de ellas, `encrypt(text)` y `decrypt(text)` se usan para cifrar y descrifrar la contraseña del correo electrónico que se usa para enviar las alertas, otra función `generateAlert(key,valores)` se encarga de hacer la comparación de los valores medidos por cada sensor con los límites que establece el usuario dentro de la función y hacer el llamado correspondiente a `sendMail(sub,data,key)`, que se encarga de enviar el correo electrónico con la alerta requerida).
<br><br>
Adicionalmente, en la estructura del archivo se realiza la suscripción de la aplicación a los tópicos _MQTT_ definidos en la configuración de las [_Arduino UNO Wifi_](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-hardware#arduino-uno-wifi-1-y-2), lo cual permite recibir los mensajes envíados por ellas. A continuación, realiza la conexión con la base de datos _MongoDB_  y luego de verificar si es necesario o no generar una alerta, se encarga de insertar las nuevas mediciones en la base de datos establecida para cada sensor.

## Ejecución y prueba ##

 Este módulo es bastante sencillo, para ejecutarlo se  hace necesario abrir una **terminal** y acceder a la carpeta del módulo mediante comandos `cd`. Estando en esta carpeta raíz, se ejecuta la instrucción `node app.js` y en la consola se podrá observar un mensaje que anuncia la suscripción a los 6 tópicos.
<br><br>
A continuación se puede simular el envío de datos mediante otra **terminal** en la que se envía el valor de una medición, siguiendo el formato JSON definido en la configuración de las [_Arduino UNO Wifi_](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-hardware#arduino-uno-wifi-1-y-2).
<br><br>
  La estructura básica de esta instrucción es `mosquitto_pub -h IP_Address -t "topic" -m "mensaje"`, donde IP_Address se reemplaza por la _IP_ del broker _MQTT_, topic se reemplaza por el tópico del sensor a simular y mensaje se reemplaza por el contenido del archivo _JSON_ de las mediciones. Un ejemplo concreto podría ser: `mosquitto_pub -h 192.168.0.77 -t "arduinoUNOWifi/MQ7" -m ""{\"CO\":12}""`.
<br><br>
Otra opción para hacer la prueba consiste en conectar una o las dos tarjetas _Arduino UNO Wifi_ para que hagan las mediciones y envíen los valores.
<br><br>
En el momento en que cualquier mensaje (simulado o real) sea recibido por el _broker_, se presentará en consola la impresión de la cadena _Mensaje_. Si los valores de las mediciones se salen de los límites definidos en las alertas, se imprimirá en consola el _JSON_ con estas mediciones y se hará el envío del correo pertinente. Posteriormente se ingresará cada una de las mediciones realizadas en la base de datos propia de cada sensor.
<br><br>
Estas bases de datos pueden ser verificadas fácilmente usando los comandos de _MongoDB_. Para tal fin se abre una **terminal** en la que se escribe `mongo` para abrir el _shell_ de la base de datos. A continuación se especifica el nombre de la base de datos que se usará, para nuestro caso `use sensores` y finalmente se accede a la colección propia para cada sensor mediante el comando `db.nombre_sensor.find().pretty()` donde nombre_sensor se reemplaza por el nombre del sensor en mayúscula. Un ejemplo concreto sería `db.MQ7.find().pretty()`. De esta manera, se pueden observar en consola los valores de las mediciones recibidas vía _MQTT_.