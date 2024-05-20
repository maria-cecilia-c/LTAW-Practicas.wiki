## INTRODUCCIÓN

En esta práctica, se desarrolla un chat general accesible desde la web utilizando un servidor backend como intermediario mediante la tecnología WebSocket. Este servidor permite la comunicación en tiempo real entre los usuarios conectados al chat. Además, esta práctica servirá como base para la siguiente etapa, donde se agregará una interfaz de usuario al servidor en la Práctica 4.



### ESPECIFICACIONES

* Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida ✔
* Aunciará al resto de participantes que se ha conectado alguien nuevo ✔
* /help: Mostrará una lista con todos los comandos soportados  ✔
* /list: Devolverá el número de usuarios conectados ✔
* /hello: El servidor nos devolverá el saludo ✔
* /date: Nos devolverá la fecha ✔


## MEJORAS
* FRON-END y BACK-END:
1. los usuarios pueden elegir su nick.
2. los usuarios pueden elegir el color que se les asignará.
3. Cada vez que llega un mensaje se escucha la notificación.






## MANUAL DE USUARRIO 
Para poder probar la práctica serán necesarias una serie de instalaciones.

* Instalación de Node.js en tu ordenador,se puede hacer a través del siguiente [enlace](https://nodejs.org/es)

* Descarga la carpeta P3 del repositorio en local e instala la aplicación junto a **todas sus dependencias**. Para ello, abre una terminal en el directorio de la carpeta y escribe "**npm i**".

* Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start".

* Por último, puedes acceder a la aplicación introduciendo en cualquier navegador la URL: http://localhost:9090/



Cuando ya se haya descargado todo, al iniciar la práctica se verá la siguiente pantalla.
En esta pantalla el usuario podrá elegir el nick con el que aparecerá en el chat y su color.
Además se puede ver como aparece el mensaje de bienvenida cuando se conecta el usuario.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/P3-inicioNICK.gif)



Una vez que tenemos 2 clientes, podemos ver la interacion entre estos dos, ademas aparece el mensaje de nueva conexion cada vez que aparece un usuario nuevo. Este mensaje se envia a todos los usuarios conectados.
También se podrá ver el funcionamiento de los comando /help /hello /list /date

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/P3-pruebaComandos.gif)



## DOCUMENTACION TECNICA


### FRON-END:
En la siguiente imagen se puede ver todos los archivos usados para la elaboración de esta práctica, donde se crearon únicamente dos archivos css. Uno de ellos corresponde al login, que es la pantalla principal y el otro es para el chat, donde se realizan los mensajes.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/P3-archivos.gif)

### BACK-END:
En cuanto al BACK se usaron dos archivos JS, el server.js y el cliente.js.



SERVER.JS

### Importaciones 
Como se puede ver en la primera parte del codigo se importan los módulos necesarios para el funcionamiento del servidor, como socket.io, http, express y colors. 
```
/*
===============================================
               importaciones
===============================================
*/
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const colors = require('colors');
const app = express();

/*
===============================================
               constantes y variables
===============================================
*/
const PUERTO = 9090;
let UsuariosConectados = 0;
let SOUND =  new Audio('happy-pop-2-185287.mp3');

//-- Crear un servidor, asosiaco a la App de express
const server = http.Server(app);

//-- Crear el servidor de websockets, asociado al servidor http
const io = socket(server);

```
### Gestión de Sockets IO
Cuando un cliente se conecta al servidor WebSocket, se muestra un mensaje de conexión en la consola del servidor. Se obtiene el nombre de usuario y el color seleccionado del URL. Además, se emite un mensaje de bienvenida al usuario conectado. También se manejan eventos de desconexión y mensajes entrantes.

```

/*
===============================================
    PUNTOS DE ENTRADA DE LA APLICACION WEB
===============================================
*/

app.use('/', express.static(__dirname +'/'));
app.use(express.static('public'));

//---------------------------------------------
//------------------- GESTION SOCKETS IO-------
//---------------------------------------------
io.on('connect', (socket) => {
  
  console.log('** NUEVA CONEXIÓN **'.yellow);
  io.send('Nueva conexión');
  UsuariosConectados = UsuariosConectados + 1;
  // Obtener la URL actual del socket
  const url = socket.handshake.headers.referer;
  console.log('URL actual:', url);

  // Parsear la URL para obtener el valor del parámetro username
  const urlParams = new URLSearchParams(new URL(url).search);
  const username = urlParams.get('username');
  console.log('Nombre de usuario:', username);

  //aqui teno el color seleccionado por el usuario
  const color = urlParams.get('color');
  console.log('Color seleccionado:', color);


  //-- Evento de desconexión
  socket.on('disconnect', function(){
    UsuariosConectados = UsuariosConectados - 1;
    console.log('** CONEXIÓN TERMINADA **'.yellow);
  });  

  //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
  socket.on("message", (msg)=> {
   //el msg es solo mensaje, en la terminal
    console.log("Mensaje Recibido!"+ username.green +': ' + msg.blue);
    comandosEspeciales(msg,socket,UsuariosConectados, username, color)
    SOUND.play();
  });

});

//-- Lanzar el servidor HTTP
//-- ¡Que empiecen los juegos de los WebSockets!
server.listen(PUERTO);
console.log("Escuchando en puerto: " + PUERTO);


```
### Funciones
En cuanto a las funciones:
comandosEspeciales:Esta función maneja los comandos especiales recibidos a través del chat, como /help, /list, /hello, y /date. Depende del comando recibido, se realizan diferentes acciones, como enviar mensajes específicos al usuario, mostrar el número de usuarios conectados, o mostrar la fecha y hora actual.
getDate: Esta función devuelve la fecha y hora actual en un formato específico.


```
/*
===============================================
               funciones
===============================================
*/
function comandosEspeciales(comand, socket, UsuariosConectados, username, color){ 

  switch(comand){

      case "/help":
          socket.emit("message" ,("Los comandos soportados son /help /list /hello /date"))
          return;

      case "/list":
          socket.emit("message", ("Número de usuarios conectados: " + UsuariosConectados));
          return;
          
      case "/hello":
          socket.emit("message" , ("Recuerda: Vida antes que muerte, fuerza antes que debeilidad y viaje antes que destino"));
          return;

      case "/date":
          socket.emit("message" , (getDate()))
          break;

      default:
        
        io.send('<span style="color:' + color + '">' + username + '</span>: ' + comand);

        return;
}
}


function getDate(){
  const fechaActual = new Date();
  const dia = fechaActual.getDate().toString().padStart(2, '0');
  const mes = (fechaActual.getMonth() + 1).toString().padStart(2, '0');
  const anio = fechaActual.getFullYear();
  const hora = fechaActual.getHours().toString().padStart(2, '0');
  const minutos = fechaActual.getMinutes().toString().padStart(2, '0');
  const segundos = fechaActual.getSeconds().toString().padStart(2, '0');

  const fechaHora = `Es el dia: ${dia}/${mes}/${anio} , a las ${hora}:${minutos} y ${segundos} segundos`;
  return fechaHora
}


```

CLIENTE.JS
Este código es parte de un cliente de chat web y realiza las siguientes acciones: 
* Obtiene referencias a los elementos HTML del interfaz del usuario, como el área de visualización de mensajes (display) y la entrada de mensaje (msg_entry). 
* Se crea un websocket y se establece la conexión con el servidor utilizando Socket.IO (io()). Además, se instancia un objeto de audio (Audio) para reproducir un sonido cuando se recibe un mensaje. 
* Cuando se recibe un mensaje del servidor, este código lo captura y lo agrega al área de visualización de mensajes. También reproduce un sonido para notificar al usuario sobre la llegada de un nuevo mensaje. 
* Cuando el usuario escribe un mensaje y presiona Enter, se envía el mensaje al servidor a través del websocket. Luego, se borra el contenido del área de entrada de mensaje para permitir al usuario escribir un nuevo mensaje. 

```
//-- Elementos del interfaz
const display = document.getElementById("display");
const msg_entry = document.getElementById("msg_entry");

//-- Crear un websocket. Se establece la conexión con el servidor
const socket = io();


socket.on("message", (msg)=>{ // msg = nick:mensaje
  display.innerHTML += '<p style="color:black">' + msg + '</p>';
});

//-- Al apretar el botón se envía un mensaje al servidor
msg_entry.onchange = () => {
  if (msg_entry.value)
    socket.send(msg_entry.value);
  
  //-- Borrar el mensaje actual
  msg_entry.value = "";
}

```