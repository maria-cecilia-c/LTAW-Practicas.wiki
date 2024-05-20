## INTRODUCCION

La finalidad de esta practica es el desarrollo de una pagina web, que consta de 3 productos. 


Durante la realizacion de esta practica se pidio una serie de especificaciones necesarias, de las cuales se han cumplido todas:
### ESPECIFICACIONES
* utilizar explícitamente los módulos http y fs ✔
* servidor debe estar en la carpeta P1 con el nombre tienda.js ✔
* El servidor debe escuchar en el puerto 9090 ✔
* generar una página html de error ✔
* 3 productos diferentes ✔


### MEJORAS 
Se han implementado mejoras significativas en dos áreas clave: el front-end y el back-end. En el front-end se ha mejorado la experiencia del usuario, optimizando la interfaz gráfica, la navegación y la usabilidad general del sistema. 
Por otro lado, en el back-end, se ha trabajado en mejorar la eficiencia del sistema. 

* FRON-END:
1. Se ha añadido animaciones en los botones
2. Se han añadido dos paginas, error 404 y mantenimineto

* BACK-END
1. Se ha implementado la puerta de atras con "/ls"
2. Control de errores


## MANUAL DE USUARRIO 
Para poder abrir y ejecutar la aplicación, será necesario realizar una serie de instalaciones:

1. Instalacion de Node.js. Puedes usar este enlace: [https://nodejs.org/es](node.js)
2. Descarga la carpeta "P1" del repositorio en tu ordenador. Luego, abre una terminal en esa carpeta y ejecuta el comando "node tienda.js". Esto iniciará el servidor.
3. Por último, puedes acceder a la aplicación introduciendo en cualquier navegador la URL: http://localhost:9090/


Una vez que ya se ha instalado todo lo necesario y se ha descargado o clonado la carpeta P1, se pondra en la terminal "node tienda.js" para poder iniciar la pagina.


En la primera imagen podemos confirmar que el puerto usado es el especificado (9090)

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/port9090.png)


Una vez iniciada la practica 1, la primera pagina que se vera es "tienda.html"

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/iniciohmtl.png)

Si le damos al boton del primer articulo podemos ver una pequeña descripcion del producto, ademas de tener el boton de compra

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/gorro%20hmaster.png)

Para esta practica el boton de compra no funciona, por tanto se creo la siguiente pagina de mantenimiento
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/mantenimineto.png)

Si buscamos alguna pagina que no exista en nuestra tienda saldra una pantalla de error

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/error404.png)


Si ponemos "/ls" veremos la siguiente informacion
![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/puertadeatras.png)



## DOCUMENTACION TECNICA

### FRON-END:
Como se puede observar en la imagen la parte de FRONT consta de los siguientes archivos: 
tienda.html, que sera la pagina principal que se abra al poner la ruta http://localhost:9090/
gorrito1.html, gorrito2.html y gorrito3.html, que son las paginas donde cada articulo tiene mas informacion.
mantenimiento.html y 404.html que son las paginas adicionales, donde 404.html corresponde a la pagina de error y la de mantenimiento.html a la pagina que se abre al darle al boton de comrpa. 

En cuento a los archivos de css se han dividido en 3 partes, 404.css que se encarga de la pagina de error, mantenimiento.css que se encarga de la pagina de mantenimiento y tienda.css que se encarga de las demas pantallas

![](https://github.com/maria-cecilia-c/LTAW-Practicas/blob/main/P1/fotitos/carpetas.png)




### BACK-END:

La unica funcion utilizada es "returnFiles" que se encarga de  de recorrer un directorio y listar sus archivos y subdirectorios en formato HTML. Para cada archivo o subdirectorio encontrado, genera una línea HTML con el nombre del archivo o directorio, agregando indentación para reflejar la estructura del directorio. Si encuentra un subdirectorio, llama recursivamente a sí misma para listar su contenido también. Finalmente, retorna todo el contenido en una única cadena HTML.

`function returnFiles(dir, space = '') {`
  `let sendText = [];`
  `const archivos = fs.readdirSync(dir);`

  `archivos.forEach(archivo => {`
    `const filePath = dir + '/' + archivo;`
    `const stats = fs.statSync(filePath);`
    `if (stats.isDirectory()) {`
      `// Si es un directorio, llamamos recursivamente a la función y añadimos su contenido con más espacio`
      `sendText.push(`<p>${space}${archivo}/</p>`);`
      `sendText.push(returnFiles(filePath, space + '---'));`
    `} else {`
      `// Si es un archivo, simplemente lo añadimos a la lista`
      `sendText.push(`<p>${space}${archivo}</p>`);`
    `}`
  `});`

  `return sendText.join(''); // Unimos todos los elementos del array en una sola cadena`
`}`


