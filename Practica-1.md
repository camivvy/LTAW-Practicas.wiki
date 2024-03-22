![](https://github.com/camivvy/LTAW-Practicas/blob/main/P1/fototienda.jpeg)
# Índice
* [Servidor Web](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-1#servidor-web)
* [Front-end](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-1#front-end)
* [Funcionamiento](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-1#funcionamiento)
* [Autor](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-1#autor)
* [Licencia](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-1#licencia)

## Servidor Web 
He implementado un servidor que trabaja con **nodejs**. Se utilizan los módulos: **http** y **fs**. 
Este servidor es capaz de pasar archivos html, javascript, css e imágenes. Si se solicita un recurso no disponible, devuelve una página de error. El servidor escucha en el puerto 9090.


## Front-end
Hice una tienda de vinilos, donde se ofrecen tres discos que salieron antes del 2010. Desde la página principal, pulsando en el botón de comprar, se puede acceder a una página más detallada de cada uno donde se encuentran las especificaciones de cada disco.



## Funcionamiento
Para poder acceder a la tienda, debe tener **Visual Studio Code** y **Nodejs**, para poder iniciar el servidor.
* Teniendo instalado lo anterior, descargamos la carpeta P1 de mi repositorio para tener todos los archivos necesarios para la tienda.
* En el terminal integrado del Visual Studio Code ejecutamos lo siguiente:
`node tienda.js`

Con esto nos deberia aparecer el siguiente mensaje en la consola: 

![](https://github.com/camivvy/LTAW-Practicas/blob/main/P1/fotoservidor.jpeg)
* Como nos indica el mensaje, vamos a tener que acceder mediante el puerto 9090 ya que es donde esta escuchando nuestro servidor.
En un navegador, como por ejemplo Mozilla Firefox escribimos la siguiente url: 
`localhost:9090`

* Con esto ya se nos carga la página principal de la tienda!!!

## Autor
Camila Viloria Yzquier
## Licencia
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)