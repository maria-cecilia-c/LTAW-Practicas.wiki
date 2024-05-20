## INTRODUCCIÓN

En esta práctica, se desarrolla un chat general accesible desde la web utilizando un servidor backend como intermediario mediante la tecnología WebSocket. Este servidor permite la comunicación en tiempo real entre los usuarios conectados al chat. Además, esta práctica servirá como base para la siguiente etapa, donde se agregará una interfaz de usuario al servidor en la Práctica 4.



### ESPECIFICACIONES

* /help: Mostrará una lista con todos los comandos soportados  ✔
* /list: Devolverá el número de usuarios conectados ✔
* /hello: El servidor nos devolverá el saludo ✔
* /date: Nos devolverá la fecha ✔


## MEJORAS
* FRON-END:los usuarios puden elegir el nick a usar y el color que se les asignara
* BACK-END:




## MANUAL DE USUARRIO 
Una vez iniciada la practica se vera la siguiente pagina, donde podran poner su nick y elegir un color:
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P3/fotitos/inicio.png)

Una vez que tenemos 2 clientes, podemos ver la interacion entre estos dos, ademas aparece el mensaje de nueva conexion cada vez que aparece un usuario nuevo. Este mensaje se envia a todos los usuarios conectados.
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P3/fotitos/nombres.png)

Si emplezamos a poner los comandos, solo le aperecen al cliente que lo ha solicitado:

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P3/fotitos/comandos.png)

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P3/fotitos/consola.png)

## DOCUMENTACION TECNICA


### FRON-END:



### BACK-END:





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
