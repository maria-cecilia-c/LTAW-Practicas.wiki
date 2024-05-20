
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

Para el funcionamiento del buscador se implementaron las siguientes lineas de código:
Se encarga de leer los nombres de los productos del JSON y añadirlos a un array.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/JSONP2.png)




Esta parte del código se centra en crear un servidor HTTP que maneja las solicitudes entrantes y envía archivos estáticos en respuesta. 
En cuanto al switch se utiliza para determinar el tipo de contenido (MIME type) del archivo solicitado basado en su extensión. Esto es crucial para que el navegador pueda interpretar y manejar correctamente el archivo que recibe del servidor.
server.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/SERVER.png)



En esta parte se maneja las solicitudes POST a la ruta /procesar, que ocurren cuando un usuario intenta iniciar sesión en el sistema.
El servidor escucha los datos de la solicitud, que generalmente incluyen el nombre de usuario y la contraseña enviados desde el formulario de inicio de sesión.
Si las credenciales son válidas se establece una cookie para el nombre de usuario, para despues redirige al usuario a la página de la tienda (/tienda.html).

post

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/post.png)


Este fragmento de código maneja las solicitudes GET, procesa la solicitud de productos si corresponde, y sirve archivos estáticos al cliente. También gestiona la personalización de la página de tienda según el usuario conectado.

get

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/codigoGET.gif)



En cuanto a las funciones usadas se tiene:
* procesarArchivoHTML: Esta función se encarga de procesar un archivo HTML específico, reemplazando ciertos marcadores de posición con información dinámica de un producto específico almacenado en un objeto JSON.
* convert2Dic:Esta función convierte una lista de parámetros en un diccionario (objeto JavaScript), dividiendo cada parámetro por un separador específico.
* checkUser:Esta función verifica si un usuario y contraseña proporcionados coinciden con los almacenados en un objeto JSON de usuarios.
* getCookies:Esta función extrae y convierte las cookies de una solicitud HTTP en un objeto JavaScript.
```

/*
===============================================
               FUNCIONES
===============================================
*/


function procesarArchivoHTML(nombreArchivo, posicionProducto, DATAJSON) {
    // Lee el archivo HTML correspondiente
    fs.readFile(nombreArchivo, 'utf8', (err, data) => {
        if (err) {
            return console.error('Error al leer el archivo HTML:', err);
        }
        
        // Verifica que la posición del producto sea válida
        if (posicionProducto < DATAJSON.productos.length) {
            // Obtiene el nombre y la descripción del producto en la posición especificada
            const producto = DATAJSON.productos[posicionProducto];
            const nombreProducto = producto.nombre;
            const descripcionProducto = producto.descripcion;
            const precioProducto = producto.precio;


            // Realiza el reemplazo del nombre y la descripción del producto en el HTML
            let nuevoContenido = data.replace("Nombre_Gorro", nombreProducto);
            nuevoContenido = nuevoContenido.replace("HTML_descrip", descripcionProducto);
            nuevoContenido = nuevoContenido.replace("HTML_precio", precioProducto);


            // Guarda los cambios en el archivo HTML
            fs.writeFile(nombreArchivo, nuevoContenido, 'utf8', (err) => {
                if (err) {
                    return console.error('Error al escribir el archivo HTML:', err);
                }
                console.log(`El reemplazo en ${nombreArchivo} se ha realizado con éxito.`);
            });
        } else {
            console.error(`La posición ${posicionProducto} está fuera del rango de productos.`);
        }

        //
        if (posicionProducto < DATAJSON.nombres.length) {
            // Obtiene el nombre y la descripción del producto en la posición especificada
            const nombres = DATAJSON.nombres[posicionProducto];
            const nombreUser = nombres.nombre;
        
            // Realiza el reemplazo del nombre y la descripción del producto en el HTML
            let nuevoContenido = data.replace("nick", nombreUser);

            // Guarda los cambios en el archivo HTML
            fs.writeFile(nombreArchivo, nuevoContenido, 'utf8', (err) => {
                if (err) {
                    return console.error('Error al escribir el archivo HTML:', err);
                }
                console.log(`El reemplazo en ${nombreArchivo} se ha realizado con éxito.`);
            });
        } else {
            console.error(`La posición ${posicionProducto} está fuera del rango de productos.`);
        }
    });
}





function convert2Dic(params , split){

    const dict = {};
    for (let i = 0; i < params.length; i++){
      param = params[i].split(split)
      dict[param[0]] = param[1];
    }
    return dict
}
  

//metemos en la función el usuario, contraseña, y el Json donte tenemos los usuarios
function checkUser(usuario,password,DATAJSON){
  found = false
  for (let i = 0; i <  DATAJSON.nombres.length; i++){

    if(DATAJSON.nombres[i].usuario == usuario && DATAJSON.nombres[i].password == password ){
      found = true;
      break;
    }
  }
  return [found]
}

  
  
function getCookies(req){
    let cookie = req.headers.cookie
    if (cookie) {
      cookie = cookie.replace(/\s/g, "");
      cookie = cookie.split(";")
      cookie = convert2Dic(cookie,"=")
      return cookie
    }else{
      return {}
    }
  }

```

CLIENTE.JS
Se opto por usar el código proporcionado por el profesor, que permite al usuario buscar productos dinámicamente mientras escribe en una caja de búsqueda, utilizando peticiones AJAX para obtener y mostrar los resultados en tiempo real sin necesidad de recargar la página.


```
console.log("Ejecutando Javascript...");

//-- Elementos HTML para mostrar informacion
const display1 = document.getElementById("display1");

//-- Caja de busqueda
const caja = document.getElementById("caja");
//-- Retrollamda del boton de Ver productos
caja.oninput = () => {

    //-- Crear objeto para hacer peticiones AJAX
    const m = new XMLHttpRequest();

    //-- Función de callback que se invoca cuando
    //-- hay cambios de estado en la petición
    m.onreadystatechange = () => {
     
        //-- Petición enviada y recibida. Todo OK!
        if (m.readyState==4) {
          
            //-- Solo la procesamos si la respuesta es correcta
            if (m.status==200) {
             
                //-- La respuesta es un objeto JSON
                let productos = JSON.parse(m.responseText)
                console.log(m.responseText)
                console.log(productos);

                //-- Borrar el resultado anterior
                display1.innerHTML = "";

                //--Recorrer los productos del objeto JSON
                for (let i=0; i < productos.length; i++) {

                    //-- Añadir cada producto al párrafo de visualización
                    display1.innerHTML += productos[i];

                    //-- Separamos los productos por ',''
                    if (i < productos.length-1) {
                    display1.innerHTML += ', ';
                    }
                }

            } else {
                //-- Hay un error en la petición
                //-- Lo notificamos en la consola y en la propia web
                console.log("Error en la petición: " + m.status + " " + m.statusText);
                display1.innerHTML += '<p>ERROR</p>'
            }
        }
    }

    console.log(caja.value.length);

    //-- La peticion se realia solo si hay al menos 1 carácter
    if (caja.value.length >= 1) {

      //-- Configurar la petición
      m.open("GET","/productos?param1=" + caja.value, true); //ruta que el cliente está solicitando al servidor.

      //-- Enviar la petición!
      m.send();
      
    } else {
        display1.innerHTML="";
    }
}


```