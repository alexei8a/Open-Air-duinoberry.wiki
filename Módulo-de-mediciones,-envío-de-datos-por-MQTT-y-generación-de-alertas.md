Este módulo se encuentra disponible en la carpeta [**nodeJS/mqtt**](https://github.com/alexei8a/Open-Air-duinoberry/tree/master/nodeJS/mqtt) del repositorio.
<br><br>

## Estructura del módulo ##
La estructura básica de este módulo consta de 3 carpetas y 3 archivos `.js` que se explican a continuación:

  - [Carpetas](#carpetas)
  - [Archivos](#archivos)

### Carpetas ###

A continuación se enuncian los nombres de las carpetas existentes en este módulo, enunciando su contenido y su aporte al funcionamiento del módulo.

| Carpeta | Contenido y aporte al módulo | 
| ----- | ---- |
| models | archivos `_user.js_`*, `_devices.js_`* y `_sensors.js_`* que modelan la base de datos de _MongoDB_ donde se almacenarán los valores de las mediciones realizadas por los sensores |
| node_modules | variedad de carpetas de instalación de los módulos que se requieren para ejecutar el archivo principal `_app.js_` que se encuentra en la raíz del módulo |  
| views | archivo `_enail.jade_`** que constituye la plantilla de los correos electrónicos envíados como alertas cuando las mediciones salen de los límites establecidos por el usuario |

(*) Estos archivos son los mismos del módulo de [**registro de dispositivos y sensores**](https://github.com/alexei8a/Open-Air-duinoberry/wiki/M%C3%B3dulo-de-registro-de-dispositivos-y-sensores)
<br><br>
(**) El correo electrónico enviado por la aplicación contiene en su cuerpo una cadena de caracteres con los valores del archivo _.JSON_ recibido de los sensores.

### Archivos ###

Los archivos que se encuentran en la carpeta raíz de este módulo se explican a continuación:

| Archivo | Contenido y aporte al módulo | 
| ----- | ---- |
| `package.json` | archivo que contiene metadatos del módulo, como el nombre del autor, la licencia, palabras clave, y las dependencias de módulos necesarias para la ejecución del archivo principal `app.js`, entre otras cosas |
| `package-lock.json` | archivo complementario del `package.json` que facilita la instalación de las mismas versiones de los módulos utilizados en el proyecto cuando se ejecuta un `npm install` |  
| [`app.js`](#app.js) | archivo principal ejecutable cuando se aplica el comando `node app.js` dentro de la carpeta del módulo |  

#### `app.js` ####


 