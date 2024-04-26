![](https://github.com/camivvy/LTAW-Practicas/blob/main/P2/tiendaconiniciosesion.jpeg)
# Índice
* [Base de datos en fichero JSON](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#base-de-datos-en-fichero-json)
* [Front-end](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#front-end)
* [Usuarios](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#usuarios)
* [Login](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#login)
* [Autor](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#autor)
* [Licencia](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-2#licencia)


## Base de datos en fichero JSON
En el fichero **tienda.json** podemos encontrar:
* Los usuarios registrados en nuestra tienda (que son cami y root) con todos sus datos (nombre (username), contraseña, nombre real y correo electrónico)
* Los productos disponibles de mi tienda (3 vinilos), cada uno con una breve descripcion, precio y cantidad en stock
* Registro de pedidos realizados


## Front-end
Partiendo de lo realizado en la practica 1 (una tienda con 3 productos, cada uno con su propia página), he añadido en la página principal un botón que nos lleva a una página para iniciar sesión, y arriba a la izquierda un apartado donde indica si hay una sesion iniciada, y de ser así indica el nombre del usuario con el que se inició la sesión.



## Usuarios
Hay dos usuarios previamente registrados:
* Camila ( con username= cami , password = cami123 y correo = camila@gmail.com)
* Root ( con username = root , password = 1234 y correo = root@gmail.com )

## Login 
La primera vez que te conectas a la tienda verás " Usuario : Sesion no iniciada", al darle al boton verde de "Iniciar Sesion" te llevará a una página donde te pedira introducir tus datos (username y también está implementada la mejora de password). Si se inicia sesion con los usuarios previamente registrados, al darle a "Entrar" te llevará de vuelta a la página principal pero ahora con " Usuario : username ", y ya no estará el botón verde de iniciar sesion. En caso de introducir datos incorrectos o un usuario no registrado, te llevará a una página que lo indica .
 

## Autor
Camila Viloria Yzquier
## Licencia
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
