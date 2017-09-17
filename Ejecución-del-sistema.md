Para que el sistema funcione es importante activar simultáneamente los 3 módulos descritos en la [_Wiki_](https://github.com/alexei8a/Open-Air-duinoberry/wiki) del proyecto. 
<br><br>
Es importante aclarar que cada módulo se iniciará desde una **terminal** diferente mediante el uso de comandos `cd` (para acceder a la carpeta de cada uno) y la ejecución de la línea de código `node app.js`.
<br><br>
En este momento, puede dirigirse a la _IP_ **192.168.0.77:9090** desde cualquier navegador de cualquier dispositivo conectado a la red local.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/home.png">
  <br><br>
</p>

A continuación se muestran algunas maneras de interactuar con la página _web_

  - [Usuarios](#usuarios)
  - [Dispositivos](#dispositivos)
  - [Sensores](#sensores)
  - [Mediciones](#mediciones)


### Usuarios ###

La pantalla inicial de la página _web_ presenta las opciones: Iniciar sesión o Registro de usuarrio nuevo. 
<br><br>
Inicialmente, se creará un nuevo usuario dando click a la opción **Registro de usuarrio nuevo**

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/signup.png">
  <br><br>
</p>

En esta _URL_ se hacen verificaciones con el fin de asegurar que no existan duplicados de usuario ni correo electrónico en la base de datos. También, con el uso de una expresión regular se asegua que el correo electrónico ingresado tenga la estructura básica de un _e-mail_. Además, se verifica que la contraseña y su confirmación coincidan. En el caso en que no se cumpla con alguna de las condiciones necesarias para la creación de un nuevo usuario, un mensaje _flash_ aparecerá en pantalla indicando al usuario el problema ocurrido. Po otra parte, cuando se crea el usuario correctamente se accede a la página de _login_.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/login.png">
  <br><br>
</p>

Esta página da acceso a los usuarios a tres opciones: 
- **Ingresar** 
- **Deseo registrarme**
- **Recordar contraseña**

<br><br>
En esta página se puede acceder a la opción **recordar contraseña**

### Dispositivos ###


### Sensores ###


### Mediciones ###