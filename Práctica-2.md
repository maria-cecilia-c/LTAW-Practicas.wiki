
## INTRODUCCION

En esta práctica, se solicita una extensión de la Práctica 1. Se debe incorporar una base de datos que registre los productos de la tienda, implementar un sistema de gestión de sesiones de usuarios que les permita realizar pedidos y añadir una barra de búsqueda de productos que ofrezca sugerencias.

Durante la realizacion de esta practica se pidio una serie de especificaciones necesarias, de las cuales se han cumplido casi todas:

## ESPECIFICACIONES

* Base de datos en fichero JSON ✔
* Usuarios ✔
* Login ✔
* Carrito de la compra ✖
* Procesamiento de la compra ✖
* Búsqueda con autocompletado ✔


## Mejoras
Todas las mejoras realizadas en la practica 1 se han mantenido, en cuanto a nuevas mejoras son las siguientes:

* FRON-END:
1. Se ha creado una pagina de Login.
2. Se ha creado una pagina de error al ingresar mal el usuario o contraseña.

* BACK-END
1. Para iniciar sesion se pide contraseña



## MANUAL DE USUARRIO 
Para poder abrir y ejecutar la aplicación, será necesario realizar una serie de instalaciones:

1. Instalacion de Node.js. Puedes usar este enlace: [https://nodejs.org/es](node.js)
2. Descarga la carpeta "P2" del repositorio en tu ordenador. Luego, abre una terminal en esa carpeta y ejecuta el comando "node tienda.js". Esto iniciará el servidor.
3. Por último, puedes acceder a la aplicación introduciendo en cualquier navegador la URL: http://localhost:9090/


Una vez que ya se ha instalado todo lo necesario y se ha descargado o clonado la carpeta P2, se pondra en la terminal "node tienda.js" para poder iniciar la pagina.

La siguiente imagen muestra la pagina de inicio, como se puede ver al lado del botón login aparece una palabra "nick". Esta palabra será sustituida al iniciar sesión por el nombre del usuario.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/inicioNICK.png)


Esta otra iamagen muestra la pagina del Login, donde será necesario poner el nombre de usuario y contraseña. 
Los usuarios asignados para esta prueba son: root y JK, los dos tienen la misma contraseña, que es 1234.
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/LOGIN.png)

Si se ingresa mal el usuario o contraseña saldrá la siguiente pagina de error, que nos dará la opción de volver a intentar iniciar sesión o volver a la pagina de inicio
ERROR LOGIN 
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/errorlogin.png)


Si se ha iniciado la sesión correctamente podremos ver como el "nick" ha cambiando, apareciendo ahora el nombre del usuario.
Además se ha abierto el apartado de inspección para poder ver la cookie creada.
COOKIES
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/cookies.png)

En el siguiente GIF se podrá ver el funcionamiento del buscador.
BUSCADOR
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/buscador.gif)



### DOCUMENTACIÓN TECNICA

