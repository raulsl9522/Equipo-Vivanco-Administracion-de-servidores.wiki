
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

Se ingresa a la carpeta que se creó, y ahí se crea un archivo comprimido, con el nombre que desee (en este caso se nombró PRUEBA)
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/014.png)

Aquí se ingresa el _Nombre del Sitio FTP_ (en este caso se llamó FTPPRUEBA) y en la opción de _Ruta de Acceso Física_ , se va a seleccionar la carpeta que se creó en el Disco local C:
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/015.png)

En esta ventana en la opción _Dirección IP:_ se selecciona la que nos genera, y el _Puerto_se deja tal y como está, en la opción de **SSL** , se marca opción _Sin SSL_ , y se da click en **Siguiente**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/016.png)

Aquí en **Autenticación** se marca la opción _Básica_ , en **Autorización** se selecciona _Todos los usuarios_ , y en **Permisos** se marcan las opciones _Leer_ y _Escribir_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/017.png)

Y como se puede ver se ha creado el sitio FTP
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/018.png)

Se minimiza todas las ventanas y se pulsa la tecla **Windows + X**, y aparecerá un menú se selecciona la opción **Administración de Equipos**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/019.png)

Se abre la siguiente ventana, se ubica la opción:  **Usuarios y Grupos locales**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/020.png)

Se despliega esa opción y en la opción de **Usuarios**, se da click derecho y se selecciona la opción: _Usuario Nuevo_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/021.png)

Se abre la siguiente Ventana, aquí se ingresan los datos del usuario que se agregará, se ingresan los datos, y se da click en: _La contraseña  nunca expira_, y se da click en **Crear**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/022.png)

Y se agregan los usuarios que uno desee.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/023.png)

En el sitio que se creó en pasos anteriores se da click derecho y se selecciona: **Editar Permisos**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/024.png)

Se abrirán las opciones de la carpeta FTP (que se creó en Disco local C:), se da click en la pestaña **Compartir** y se da click en la opción: _Compartir_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/025.png)

Se despliega la lista y ahí debe de aparecer todos los Usuarios que se agregaron en pasos Anteriores
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/026.png)

Se selecciona cualquier usuario y se click en: **Agregar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/027.png)

Se agregan todos los usuarios que se desee
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/028.png)

Como se puede ver, se puede elegir los permisos que tendrá cada usuario, en este caso se le asignarán permisos de **Lectura y Escritura** al Usuario _CLIENTEPC_ , y se da click en **Compartir**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/029.png)

Y como se puede ver, la carpeta se ha compartido y los cambios se realizaron con éxito, se da click en **Listo**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/030.png)

Y aquí se da click en **Cerrar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/031.png)

Se abre el **Símbolo del Sistema**, y se escribe el comando _ipconfig_ , para así saber la IP del servidor, para que el cliente pueda ingresar desde su ordenador.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/032.png)

El Usuario _CLIENTEPC_ , abre **Ejecutar** y escribe la IP del servidor para poder ingresar
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/033.png)

Como se puede ver, pide que ingrese sus credenciales (datos) para poder ingresar, estos datos son los que el servidor le asignó.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/034.png)

El Usuario ingresa sus datos
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/035.png)

Y como se puede ver, el Cliente ya ingresó con sus credenciales (datos), y como se puede ver, aparece la carpeta _FTP_ que se creó en el Servidor.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/036.png)

Y contiene el archivo comprimido llamado _PRUEBA_.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/037.png)

El usuario crea una carpeta llamada _PRUEBAFTPCEBALLOS_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/038.png)

Se revisa en el Servidor, y se puede ver que efectivamente aparece la carpeta _PRUEBAFTPCEBALLOS_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/039.png)

En el Servidor, en: **Administrador del servidor>Servidor Local** , se puede ver que la opción: **Escritorio Remoto** está _Deshabilitado_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/040.png)

Se da click sobre _Deshabilitado_ y abre la siguiente ventana
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/041.png)

Se marca la segunda opción: **Permitir las conexiones remotas a este equipo** , muestra una advertencia, solo se da click en **Aceptar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/042.png)

Se da click en la opción **Seleccionar Usuarios..**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/043.png)

Se da click en **Agregar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/044.png)

Se da click en **Opciones Avanzadas**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/045.png)

Se da click en **Buscar Ahora**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/046.png)

Aquí se buscan los usuarios que podrán tener acceso remoto, en este caso solo se selecciona el Usuario: _CLIENTE_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/047.png)

Se puede ver que se agregó en el espació en blanco, se da click en Aceptar
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/048.png)

Y como se puede ver, ya aparace el Usuario que tendrá acceso remoto
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/049.png)

Se da click en **Aceptar**
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/050.png)

Aquí se da click en Aplicar, para aplicar todos los cambios 
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/051.png)

El usuario abre la herramienta **Conexión a Escritorio Remoto** que ya trae el Sistema Operativo
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/052.png)

Aquí debe de ingresar la IP del servidor, y las credenciales con las que iniciará sesión
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/053.png)

Se puede ver que a ingresado 
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/054.png)

Aquí ya ha cargado el entorno del Servidor al Cliente.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/055.png)

Por medio del Acceso Remoto el Usuario Crea un Archivo de texto (.txt) llamado: _PRUEBA ACCESO REMOTO_
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/056.png)

El Usuario vuelve a su entorno normal, y se puede ver que efectivamente se ha creado correctamente el archivo de texto (.txt)
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/057.png)

Y ahora el Servidor Verifica en su entorno que efectivamente ahí está el archivo que creó el Usuario.
![](https://github.com/FerVivanco/Equipo-Vivanco-Administracion-de-servidores/blob/master/058.png)

 












































































