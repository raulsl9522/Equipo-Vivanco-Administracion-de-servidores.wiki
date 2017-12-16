
Una vez que se ha instalado Windows Server, a continuación se abre el Administrador del Servidor, y se selecciona la opción **2) Agregar roles y Características**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/001.png)

Aquí solo se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/002.png)

Al igual aquí se deja seleccionada la primera opcióm y se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/003.png)

Aquí se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/004.png)

Aquí en **Roles de Servidor** se selecciona la opción _Servidor web(ISS)_ y se da click en 
**Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/005.png)

Aquí en **Servicios de Rol** se selecciona la opción _Servidor FTP_, y se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/006.png)

Y aquí solo se da click en **Instalar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/007.png)

Y se comenzará a instalar, ya solo es cuestión de esperar a que termine la instalación.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/008.png)

Y se vuelve al **Administrador del Servidor**, pero ahora en la opción de _Todos los servidores_, seleccionamos lo que es nuestro servidor y se da click derecho y se selecciona la opción **Administrador de Internet Information Services (IIS)**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/009.png)

Se abrirá la siguiente ventana, se dirige a la opción de _Sitios_ y se da click derecho y se selecciona la opción: **Agregar sitio FTP**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/011.png)

Se dirige al **Disco local C:**, y se da click derecho y se selecciona la opción **Nuevo>Carpeta**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/012.png)

Y se le pone el nombre que desee (en este caso se nombró FTP)
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/013.png)

Se ingresa a la carpeta que se creó, y ahí se crea otra carpeta, con el nombre que desee (en este caso se nombró PRUEBA)
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/014.png)

Aquí se ingresa el _Nombre del Sitio FTP _(en este caso se llamó FTP) y en la opción de _Ruta de Acceso Física_, se va a seleccionar la carpeta que se creó en el Disco local C:
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/015.png)

En esta ventana en la opción _Dirección IP:_ se selecciona la que nos genera, y el _Puerto_se deja tal y como está, en la opción de _SSL_, se marca opción **sin SSL**, y se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/016.png)

Aquí en **Autenticación **se marca la opción _Básica_ , en **Autorización** se selecciona _Todos los usuarios_ , y en **Permisos** se marcan las opciones _Leer_ y _Escribir_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/017.png)

Y como se puede ver se ha creado el sitio FTP
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/018.png)

























