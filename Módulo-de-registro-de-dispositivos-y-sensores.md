Este módulo se encuentra disponible en la carpeta [**/nodeJS/sensores**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/nodeJS/sensores) del repositorio.
<br><br>

En esta sección se presenta la estructura básica del módulo y las instrucciones para la ejecución y pureba del mismo.

  - [Estructura del módulo](#estructura-del-modulo)
  - [Ejecución y prueba](#ejecución-y-prueba)

## Estructura del módulo ##
La estructura básica de este módulo consta de 6 carpetas y 4 archivos que se explican a continuación:

  - [Carpetas](#carpetas)
  - [Archivos](#archivos)

### Carpetas ###

A continuación se enuncian los nombres de las carpetas existentes en este módulo, enunciando su contenido y su aporte al funcionamiento del módulo.

| Carpeta | Contenido y aporte al módulo | 
| ----- | ---- |
| public | archivo `favicon.ico` y carpetas `css`, `img` y `js`* que sirven para dar estilo a la página _Web_ que se carga del lado del cliente |
| node_modules | variedad de carpetas de instalación de los módulos que se requieren para ejecutar el archivo principal `app.js` que se encuentra en la raíz del módulo |  
| views | archivos `.jade`** que se distribuyen en diferentes carpetas y son los encargados de la renderización de la página en sus diferentes rutas |
| models | archivos `user.js`, `devices.js` y `sensors.js`\*\*\* que modelan la base de datos de _MongoDB_ donde se almacenarán los valores de las mediciones realizadas por los sensores |
| app | contiene los archivos `gps.js`, `metadata.js`,`properties.js`, `datastream.js`, `featureOfInterest.js`, `observation.js`, `observedProperties.js`  `routes_app.js` y `routes_sensor.js`\*\*\*\* que se encargan de la configuración de variables y rutas que se cargan en el archivo `app.js` |  
| middlewares | en su interior se encuentran los archivos `session.js`, `find_device.js`, `find_sensor.js`, `device_permission.js` y `sensor_permission.js`\*\*\*\*\* que permiten controlan el acceso a la aplicación y habilitan las operaciones de acceso y modificación de dispositivos y sensores |

[*]: El archivo `favicon.ico` es una imágen que carga en la parte superior izquierda del navegador al carga la aplicación. La carppeta `css` contiene una hoja de estilos para la página. Por su parte, la carpeta `img` contiene algunas imágenes que se cargan en las diferentes vistas de la aplicación. Finalmente, la carpeta `js` contiene el archivo `client.js`que se encarga de manejar el tiempo real de la aplicación en cuanto a la conexión de usuarios y actualización de dispositivos y sensores.
<br><br>
[**]: Estas plantillas son las encargadas de renderizar las diferentes _URL_ que se cargan en las rutas de la aplicación.
<br><br>
[\*\*\*]: Estos archivos son los mismos del módulo de [**mediciones, envío de datos por _MQTT_ y generación de alertas**](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Módulo-de-mediciones,-envío-de-datos-por-MQTT-y-generación-de-alertas)
<br><br>
[\*\*\*\*]: El archivo `gps.js` se encarga de obtener los datos de latitud y longitud del sistema mediante el uso de `johnny-five` y crear una colección en la base de datos para la posición geográfica de los dispositivos. Los metadatos de los sensores son asignados mediante el archivo `metadata.js`. De igual manera, las propiedades de los dispositivos son asignadas mediante el archivo `properties.js`. Por su parte, los archivos `routes_app.js` y `routes_sensor.js` se encargan de las rutas y los algoritmos para hacer operaciones _CRUD_ con los dispositivos y sensores respectivamente. Adicionalmente, los archivos `datastream.js`, `featureOfInterest.js`, `observation.js` y `observedProperties.js` se encargan de modelar la base de datos de acuerdo a la especificación del estándar [**Sensorthing**](http://docs.opengeospatial.org/is/15-078r6/15-078r6.html) del [_OGC_](http://www.opengeospatial.org/).
<br><br>
[\*\*\*\*\* ]: Estos archivos se encargan de gestionar las sesiones, las búsquedas de dispositivos y sensores y los permisos para edición de los mismos.

### Archivos ###

Los archivos que se encuentran en la carpeta raíz de este módulo se explican a continuación:

| Archivo | Contenido y aporte al módulo | 
| ----- | ---- |
| `package.json` | archivo que contiene metadatos del módulo, como el nombre del autor, la licencia, palabras clave, y las dependencias de módulos necesarias para la ejecución del archivo principal `app.js`, entre otras cosas |
| `package-lock.json` | archivo complementario del `package.json` que facilita la instalación de las mismas versiones de los módulos utilizados en el proyecto cuando se ejecuta un `npm install` |  
| `realtime.json` | archivo que configura el uso de `socket.io` para la conexión y actuialización de la base de datos en tiempo real|  
| [`app.js`](#appjs) | archivo principal ejecutable cuando se aplica el comando `node app.js` dentro de la carpeta del módulo |  

#### `app.js` ####

Este archivo usa algunos de los módulos descritos en la sub-sección [**Módulos _NodeJS_**](https://github.com/alexei8a/Open-Air-duinoberry/wiki/Configuración-del-software#módulos-nodejs) de la Configuración del _Software_. 
<br><br>
La estructura del archivo contiene los `require` de los diferentes módulos a utilizar, la configuración básica de algunos de ellos como `mongoose`, `express`, `socket.io`, `jade`, `express-flash`, `crypto`, `express-mailer`, entre otros. Adicionalmente se hace `require` de otros archivos `.js` que se encuentran en la estructura del proyecto.
<br><br>
También posee funciones como `encrypt(text)` y `decrypt(text)` que se usan para cifrar y descrifrar la contraseña del correo electrónico, tanto del usuario como del administrador del sistema. 
<br><br>
Además, se establecen las rutas que seguirá la aplicación para la creación, lectura, edición y eliminación de usuarios, dispositivos y sensores.

## Ejecución y prueba ##

Para ejecutar este módulo se debe abrir una **terminal** y acceder a la carpeta del módulo mediante comandos `cd`. Estando en esta carpeta raíz, se ejecuta la instrucción `node app.js` y en la consola se podrá observar que el servidor se encuentra en línea en `192.168.0.77:9090`.


<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/sensores-terminal.png">
  <br><br>
</p>

A continuación se puede acceder desde cualquier dispositivo en la misma red a la dirección _IP_ 192.168.0.77:9090 y allí se podrá interactuar con la página _web_.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/home.png">
  <br><br>
</p>

