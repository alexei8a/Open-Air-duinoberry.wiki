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
| views | archivos `chart.handlebars`, `view.handlebars`** que son cargados en los archivos disponibles dentro de la carpeta `layouts` : `main.handlebars` y `main2.handlebars`***, que constituyen las plantillas para la realización de las gráficas (en tiempo real e históricas respectivamente) de las mediciones realizadas |
| public | archivo `favicon.ico` y carpetas `css`, `img` y `js`* que sirven para dar estilo a la página _Web_ que se carga del lado del cliente |
| node_modules | variedad de carpetas de instalación de los módulos que se requieren para ejecutar el archivo principal `app.js` que se encuentra en la raíz del módulo |  
| views | archivos `chart.handlebars`, `view.handlebars`** que son cargados en los archivos disponibles dentro de la carpeta `layouts` : `main.handlebars` y `main2.handlebars`***, que constituyen las plantillas para la realización de las gráficas (en tiempo real e históricas respectivamente) de las mediciones realizadas |

[*] El archivo `favicon.ico` es una imágen que carga en la parte superior izquierda del navegador al carga la aplicación. La carppeta `css` contiene una hoja de estilos para la página. Por su parte, la carpeta `img` contiene algunas imágenes que se cargan en las diferentes vistas de la aplicación. Finalmente, la carpeta `js` contiene dos archivos: `AirChart.js` y `AirChart2.js` que se encargan de recuperar los datos de las mediciones de la _URL_ en la que se almacenan en el archivo `app.js`, configurar las gráficas de cada sensor, hacer las peticiones _AJAX_ necesarias y actualizar la página usando `socket.io` para el manejo de _Websockets_.
<br><br>
[**] Archivos que permiten cargar la vista de cada una de las gráficas y una página donde se pueden ver las mediciones recuperadas de la base de datos de _MongoDB_ en formato _JSON_
<br><br>
[\*\*\*] Estas plantillas son las encargadas de renderizar las _URL_ donde se cargan las gráficas de las mediciones de los sensores. Ambos archivos usan el _script_ `moment.js` para la configuración del eje temporal.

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
La estructura del archivo contiene los `require` de los diferentes módulos a utilizar, la configuración básica de algunos de ellos como `mongodb`, `express`, `socket.io`, `handlebars`, y `chart.js`.
<br><br>
También posee 7 funciones de la forma `getDataXXX(responseObject)` que se encargan de recuperar los datos de la base de datos de _MongoDB_ y convertirlos en un archivo `.json`. Es importante aclarar que XXX se reemplaza por el nombre del sensor en cada función. 
<br><br>
Además, se establecen las rutas que seguirá la aplicación para publicar los datos recuperados desde la base de datos y el intervalo de actualización de la página _web_ usando _Websockets_.

## Ejecución y prueba ##

Para ejecutar este módulo se debe abrir una **terminal** y acceder a la carpeta del módulo mediante comandos `cd`. Estando en esta carpeta raíz, se ejecuta la instrucción `node app.js` y en la consola se podrá observar que el servidor se encuentra en línea en `192.168.0.77:3300`.
<br><br>
A continuación se puede acceder desde cualquier dispositivo en la misma red a la dirección _IP_ 192.168.0.77:3300 y allí se podrá acceder al archivo `.json` con las mediciones de cada uno de los sensores, y a las páginas _web_ donde se grafican las mediciones anteriores y las actuales.
<br><br>
