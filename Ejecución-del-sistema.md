Para que el sistema funcione es importante activar simultáneamente los 3 módulos descritos en la [_Wiki_](https://github.com/alexei8a/Open-Air-duinoberry/wiki) del proyecto. 
<br><br>
Es importante aclarar que cada módulo se iniciará desde una **terminal** diferente mediante la ejecución del _script_ de _shell_ `Open-Air-duinoberry.sh` que se encuentra en la carpeta `nodeJS` del repositorio. Dicho archivo es un ejecutable que se puede correr al hacer doble _click_. Cuando se ejecuta este _script_ se abrirán 3 **terminales** _(Nota importante: **NO** cierres ninguna de ellas o los módulos **NO** se ejecutarán)_.
<br><br>
En este momento, puede dirigirse a la _IP_ **192.168.0.77:9090** desde cualquier navegador de cualquier dispositivo conectado a la red local.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/home.png">
  <br><br>
</p>

A continuación se muestran algunas rutas de interacción con la página _web_

  - [Usuarios](#usuarios)
  - [Dispositivos](#dispositivos)
  - [Sensores](#sensores)
  - [Mediciones](#mediciones)


## Usuarios ##

La pantalla inicial de la página _web_ presenta las opciones: Iniciar sesión o Registro de usuario nuevo. 
<br><br>
Inicialmente, se creará un nuevo usuario dando click a la opción **Registro de usuario nuevo**

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/signup.png">
</p>

En esta _URL_ se hacen verificaciones con el fin de asegurar que no existan duplicados de usuario ni correo electrónico en la base de datos. También, con el uso de una expresión regular se asegura que el correo electrónico ingresado tenga la estructura básica de un _e-mail_. Además, se verifica que la contraseña y su confirmación coincidan. En el caso en que no se cumpla con alguna de las condiciones necesarias para la creación de un nuevo usuario, un mensaje _flash_ aparecerá en pantalla indicando al usuario el problema ocurrido. Por otra parte, cuando se crea el usuario correctamente se accede a la página de _login_. Adicionalmente, la aplicación envía un correo electrónico de bienvenida al usuario nuevo.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/login.png">
</p>

Esta página da acceso a los usuarios a tres opciones: 
- **Ingresar**: En caso de llenar el formulario requerido con una combinación de usuario y contraseña que se encuentre guardada en la base de datos, se accederá a la siguiente página. En caso contrario, se avisará al usuario del error mediante la aparición de mensajes _flash_ en el navegador.
- **Deseo registrarme**: Se hace un retorno a la página de _login_
- **Recordar contraseña**: Esta opción permite al usuario, mediante el ingreso de su _email_, la recuperación de sus datos de inicio de sesión.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/password.png">
</p>

Si el usuario ingresa correctamente su _email_ se enviará un correo con los datos de acceso de la cuenta.


Cuando el usuario ingresa correctamente sus credenciales en la pantalla de _login_, se accede a la _URL_ principal para el registro de sensores y dispositivos. De igual manera, se cuenta con las opciones de modificación de contraseña y visualización de las mediciones.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/app.png">
</p>

En esta _URL_ se puede modificar la contraseña al hacer click en **Cambiar contraseña**

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/new_pass.png">
</p>

Si la nueva contraseña y su confirmación son iguales, esta modificación del _password_ es almacenada en la base de datos y se muestra un mensaje _flash_ al usuario donde dice que el proceso se hizo con éxito.

## Dispositivos ##

Esta sección presenta las opciones disponibles para la creación, modificación, lectura y eliminación de dispositivos en la base de datos.
<br><br>
En la _URL_ que da la bienvenida después de hacer _login_ se puede acceder a la creación de sensores y se cargará la siguiente página.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/new_device.png">
</p>

Allí, se llena el formulario con el nombre y el tipo de comunicación del dispositivo.
<br><br>
A continuación, se accede a la lista de dispositivos existentes en la base de datos.


<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/device_list.png">
</p>

En esta página se puede eliminar un dispositivo haciendo click en **Eliminar**. 
<br><br>

Al hacer click en **Info** se cargará una nueva página con la información del dispositivo.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/show_device.png">
</p>

En caso de elegir la opción **Editar** se carga un nuevo formulario que se debe llenar con la nueva información del dispositivo.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/edit_device.png">
</p>

Después de hacer los ajustes y dar click en el botón **Guardar** se carga nuevamente la información del dispositivo con el fin de poder verificar los valores de los campos que han sido editados.
<br><br>

La lista de dispositivos puede ser accedida nuevamente haciendo click en **Mis dispositivos** en la parte superior derecha de la página _web_.

## Sensores ##

Desde la lista de dispositivos, es posible acceder a la creación, eliminación, lectura y edición de sensores. Al hacer click en el **Sensores** se cargará la página principal de este procedimiento.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/sensors_home.png">
</p>

Esta página es exclusiva para cada dispositivo, debido a que cada uno de ellos contará con diferentes sensores.
<br><br>
Allí se puede acceder a la creación de sensores al hacer click en **Crear sensor**

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/new_sensor.png">
</p>

Esta _URL_ presenta un formulario con los datos principales de cada sensor. Los metadatos asociados a cada uno de los sensores, son cargados automáticamente de acuerdo al nombre seleccionado.
<br><br>
Después de llenar el formulario y dar click en **Aceptar** se accederá a lista de sensores para el dispositivo en el que se encuentra el usuario.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/sensor_list.png">
</p>

En esta página se puede eliminar un sensor haciendo click en **Eliminar**. 
<br><br>

Al hacer click en **Info** se cargará una nueva página con la información del sensor.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/show_sensor.png">
</p>

Para regresar a la lista de sensores, puedes dar click en **Ver mis sensores**.
<br><br>
En caso de elegir la opción **Editar** se carga un nuevo formulario que se debe llenar con la nueva información del dispositivo.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/edit_sensor.png">
</p>

Después de hacer los ajustes y dar click en el botón **Guardar** se carga nuevamente la información del sensor con el fin de poder verificar los valores de los campos que han sido editados.
<br><br>
Es importante aclarar que la lista de sensores solo puede ser accedida desde la opción **Sensores** que se encuentra disponible en la lista de dispositivos (**Mis dispositivos**).

## Mediciones ##

En la página de inicio después de hacer autenticación en la aplicación, existe la posibilidad de ver las mediciones de los sensores.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/app.png">
</p>
A esta _URL_ se accede en cualquier momento al seleccionar la opción **Inicio** en la parte superior de la página.
<br><br>
Allí seleccionamos la opción **Ver mediciones** y cargará la siguiente página.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/measures.png">
</p>

En esta sección puedes elegir 3 opciones que son: ver los archivos `.json` con los datos medidos, las gráficas históricas de las mediciones y las gráficas de las mediciones actuales.
<br><br>
Al seleccionar la opción de ver los `.json` cargará la siguiente página.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/visualiza_home.png">
</p>
En esta _URL_ se puede acceder a los datos de cada sensor en formato `.json` haciendo click sobre el nombre del sensor que se desea ver.
<br><br>
Esta página también permite el acceso a las mediciones históricas y las mediciones actuales al hacer click en las opciones correspondientes.
<br><br>
Si se selecciona la opción **Mediciones anteriores** en la página de los archivos `.json` o la opción **Ver mediciones anteriores** en el menú inicial de las mediciones, se obtendrá la siguiente respuesta.
<br><br>

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/before_measures.png">
</p>

En esta página se observa un mapa con la ubicación del sistema de medición y 7 gráficas con los datos provenientes de los sensores. Dichas gráficas muestran los valores de cada uno de los puntos medidos al ubicar el _mouse_ sobre ellos. También, se permite dejar de ver algunas de las mediciones al hacer click sobre el nombre de la serie graficada.
<br><br>
Esta _URL_ cuenta también con un botón para refrescarla y una opción para regresar al menú anterior.
<br><br>
En caso de seleccionar la opción **Mediciones actuales** en la página de los archivos `.json` o la opción **Ver mediciones actuales** en el menú inicial de las mediciones, se obtendrá la siguiente respuesta.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/new_measures.png">
</p>

Esta página se cargará automáticamente cada 30 segundos y realizará las gráficas de las mediciones recibidas desde el momento en que se abrió. En caso de dar click en el botón **Refresh** de la parte central inferior se reiniciará el proceso de realización de las gráficas de las mediciones.
<br><br>
Para observar cambios en esta página, es necesario tener conectados los dispositivos y sensores con el fin de éstos hagan el envío de los datos vía _MQTT_.
<br><br>
A continuación se aprecia una animación `.gif` con la actualización de las mediciones.

<p align="center">
  <img src="https://github.com/alexei8a/Open-Air-duinoberry/blob/master/Screenshots/open-air.gif">
</p>

