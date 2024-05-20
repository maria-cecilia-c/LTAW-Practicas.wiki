## Práctica 4 (ESPECIFICACIONES)


* Versión de node ✔
* Versión de Electron ✔
* Versión de Chrome ✔
* URL a la que se deben conectar los clientes para chatear ✔
* Mostrar los mensajes que llegan al servidor, del resto de usuarios ✔
* Botón de pruebas para enviar un mensaje a todos los clientes conectados ✔


## Mejoras

* Se añadio una lista donde aparecen los usuarios de los clientes conectados
* Se añadio la funcion de palabras betadas


## MANUAL DE USUARIO

Para poder probar la práctica serán necesarias una serie de instalaciones.

* Instalación de Node.js en tu ordenador,se puede hacer a través del siguiente [enlace](https://nodejs.org/es)

* Descarga la carpeta P3 del repositorio en local e instala la aplicación junto a **todas sus dependencias**. Para ello, abre una terminal en el directorio de la carpeta y escribe "**npm i**".

* Abre el servidor, esto lo puedes hacer escribiendo en la terminal "npm start".

* Por último, puedes acceder a la aplicación introduciendo en cualquier navegador la URL: http://localhost:9090/


Una vez descargado e instalada todas las dependencias se usará el comando 'ppm start' para poder iniciar la pagina, como se enseña en la siguiente imagen.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P4/fotitos/npmstart.png)

Una vez iniciado aparecera la siguente ventana, que es el Home chat del server, donde veremos información de las versiones, el numero de usuarios conectados y sus nombres, además contará con la dirección IP para poder acceder al chat y los último 3 mensajes enviados. 

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P4/fotitos/Captura%20desde%202024-05-15%2016-23-58.png)


En cuanto al chat deberemos poner la URL en cualquier navegador, y veremos la siguiente pantalla, que es la misma de la práctica 3.
El usuario podrá elegir su nick y un color.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P4/fotitos/login.png)


En esta imagen vemos una pequeña interacción entre dos clientes (aunque se pueden conectar más).

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P4/fotitos/chat.png)

En esta otra se puede ver el HOMECHAT, donde aparecen los 3 ultimo mensajes.

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P4/fotitos/homserver.png)






En esta otra imagen se muestra como funcionan las palabras vetadas:

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/P4-EJEMPLO.gif)




En esta imagen se puede ver el funcionamiento del botón de para poder enviar un mensaje a los clientes:

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/imagenesWIKI/P4-HOMECHAT.gif)


### ESPESIFICACIONES TECNCIAS 

FRONT-END




BACK-END
INDEX.JS

En esta parte del código se crea la importación de Módulos, ip y electron, además de la obtención de Elementos de la Interfaz de Usuario
```
const electron = require('electron');
const ip = require('ip');

console.log("Hola desde el proceso de la web...");

//-- Obtener elementos de la interfaz
const btn_test = document.getElementById("btn_test");
const display = document.getElementById("display");
const info1 = document.getElementById("info1");
const info2 = document.getElementById("info2");
const info3 = document.getElementById("info3");
const info4 = document.getElementById("info4");
const print = document.getElementById("print");
```

En esta parte del código nos centramos en la interacción entre el proceso de la interfaz de usuario (renderer process) y el proceso principal (main process) 
Accede a la API de Node.js para mostrar versiones, envía y recibe mensajes entre procesos, y actualiza la interfaz de usuario con información recibida del proceso principal, como mensajes de clientes, URL de servidor, y lista de usuarios conectados.
```
//-- Acceder a la API de node para obtener la info
//-- Sólo es posible si nos han dado permisos desde
//-- el proceso princpal
info1.textContent = process.version;
info2.textContent = process.versions.chrome;
info3.textContent = process.versions.electron;

let msgservidor = false;
const lastMessages = [];

btn_test.onclick = () => {
    //display.innerHTML += "mensaje enviado a los clientes! ";
    //-- Enviar mensaje al proceso principal, le pones el nombre de test 
    electron.ipcRenderer.invoke('test', "HOLIS desde el servidor");
    msgservidor = true
    console.log(msgservidor)
}

if (msgservidor = true) {
    display.innerHTML += "mensaje enviado a los clientes! ";
} 

//-- Mensaje recibido del proceso MAIN
 electron.ipcRenderer.on('mensajeClientes', (event, message) => {
    const msgclientes = document.getElementById("msgClient") ;
    lastMessages.push(message);
    if (lastMessages.length > 3) {
        lastMessages.shift(); 
    }
    msgclientes.innerHTML = "";
    lastMessages.forEach(msg => {
        msgclientes.innerHTML += msg + "<br>";
    });
  

 });
 electron.ipcRenderer.on('infoUrl' , (event,message) => {
    const url = "http://" + ip.address() + ":" + message;
    info4.textContent = url;
    
})

//lista de usuarios conectados
electron.ipcRenderer.on('UsuariosConect' , (event,message) => {
    const listaUsers = document.getElementById("usersConNum") ;
    listaUsers.textContent = message.length

    const users = document.getElementById("user1") ;
    users.textContent = message[0]
    const users2 = document.getElementById("user2") ;
    users2.textContent = message[1]
    const users3 = document.getElementById("user3") ;
    users3.textContent = message[2]
    const users4 = document.getElementById("user4") ;
    users4.textContent = message[3]
    
})
```






MAIN.JS

El código carga los módulos de electron, socket.io, http, express y fs. Luego, lee un archivo JSON llamado palabrasVetadas.json y convierte su contenido en un objeto JavaScript, almacenando una lista de palabras prohibidas en la variable palabrasVetadas.
```


//-- Cargar el módulo de electron
const electron = require('electron');
const socket = require('socket.io');
const http = require('http');
const express = require('express');
const fs = require('fs');

const data = fs.readFileSync('palabrasVetadas.json', 'utf8');
const palabrasVetadas = JSON.parse(data).palabrasVetadas;
```
En esta parte una vez que Electron está listo, crea una ventana principal de la aplicación y un servidor HTTP que escucha en el puerto 9090. También gestiona la conexión y desconexión de usuarios, envía mensajes entre clientes y procesa comandos especiales como /help, /list, /hello y /date, verificando además la presencia de palabras prohibidas en los mensajes. Además, sincroniza la información de usuarios conectados y URL del servidor con la interfaz de usuario.

```

console.log("Arrancando electron...");

//-- Variable para acceder a la ventana principal
//-- Se pone aquí para que sea global al módulo principal
let win = null;
let clients = []
//-- Punto de entrada. En cuanto electron está listo,
//-- ejecuta esta función
electron.app.on('ready', () => {
    console.log("Evento Ready!");

   
    //--------------CHAT
    const PUERTO = 9090;


    let UsuariosConectados = 0;   

    const app = express();

    const server = http.Server(app);
    const io = socket(server);
    //-- biblioteca socket.io para el cliente
    app.use('/', express.static(__dirname +'/'));   

    //-- El directorio publico contiene ficheros estáticos
    app.use(express.static('public'));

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
      clients.push(username)
      win.webContents.send('UsuariosConect' ,clients)
     
      
      //aqui teno el color seleccionado por el usuario
      const color = urlParams.get('color');
      console.log('Color seleccionado:', color);
    
    
      //-- Evento de desconexión
      socket.on('disconnect', function(){
        UsuariosConectados = UsuariosConectados - 1;
        console.log('** CONEXIÓN TERMINADA **'.yellow);
        io.send('CONEXIÓN TERMINADA ');
        clients = clients.filter(item => item != username)
        clients.push(username)
        win.webContents.send('UsuariosConect' ,clients)

      });  
    
      //-- Mensaje recibido: Reenviarlo a todos los clientes conectados
      socket.on("message", (msg)=> {
       //el msg es solo mensaje, en la terminal
        console.log("Mensaje Recibido!"+ username.green +': ' + msg.blue);
        win.webContents.send('mensajeClientes' ,msg)
        comandosEspeciales(msg,socket,UsuariosConectados, username, color)
      });

      //'usersCon' es el nombre del evento o mensaje que se está enviando y el clients es la info
    });
    //-- Lanzar el servidor HTTP
    //-- ¡Que empiecen los juegos de los WebSockets!
    server.listen(PUERTO);
    console.log("Escuchando en puerto: " + PUERTO);
    //------------------------------


    //-- Crear la ventana principal de nuestra aplicación
    win = new electron.BrowserWindow({
        width: 600,   //-- Anchura 
        height: 600,  //-- Altura

        //-- Permitir que la ventana tenga ACCESO AL SISTEMA
        webPreferences: {
          nodeIntegration: true,
          contextIsolation: false
        }
    });

     win.on('ready-to-show', () => { //Esta parte del código se activa cuando la ventana de la aplicación está lista para mostrarse.
       win.webContents.send('UsuariosConect' ,clients) //Envía un mensaje llamado 'usersCon' junto con la información contenida en la variable clients al proceso de renderizado de la ventana. 
       win.webContents.send('infoUrl' , PUERTO)
     })

   

  win.loadFile("main.html");

  win.on('ready-to-show', () => {
    win.webContents.send('print', "MENSAJE ENVIADO DESDE PROCESO MAIN");
  });

 
  win.webContents.send('print', "MENSAJE ENVIADO DESDE PROCESO MAIN");



//funciones 

function comandosEspeciales(comand, socket, UsuariosConectados, username, color){ 

  switch(comand){

      case "/help":
          socket.emit("message" ,("Los comandos soportados son /help /list /hello /date"))
          return;

      case "/list":
          socket.emit("message", ("Número de usuarios conectados: " + UsuariosConectados));
          return;
          
      case "/hello":
          socket.emit("message" , ("Recuerda: Vida antes que muerte, fuerza antes que debilidad y viaje antes que destino"));
          return;

      case "/date":
          socket.emit("message" , (getDate()))
          break;

          default:
            // Verificar si el comando contiene palabras betadas
            for (let palabra of palabrasBetadas) {
                if (comand.includes(palabra)) {
                    socket.emit("message", "Eso no está permitido");
                    return;
                }
            }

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


//-- Esperar a recibir los mensajes de botón apretado (Test) del proceso de 
//-- renderizado. Al recibirlos se escribe una cadena en la consola
electron.ipcMain.handle('test', (event, msg) => {
  console.log("-> Mensaje: " + msg);
  io.emit('message', msg)
});

});


```



