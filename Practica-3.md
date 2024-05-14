![](https://github.com/camivvy/LTAW-Practicas/blob/main/P3/chatconiniciosesion.jpeg)
# Índice
* [Practica 3](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-3#practica-3)
* [Ejemplo de Funcionamiento](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-3#ejemplo-de-funcionamiento)
* [Autor](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-3#autor)
* [Licencia](https://github.com/camivvy/LTAW-Practicas/wiki/Practica-3#licencia)
# Practica 3
En esta práctica vamos a crear una aplicación web de chat, donde se pueden comunicar varios usuarios a través del navegador. 
La aplicación consiste en un servidor hecho en node.js, que encontramos en el fichero **servidor.js**.

Cada vez que se conecte un nuevo usuario (escribiendo `localhost:9090` en el navegador) le pedirá un nombre de usuario para utilizar en el chat. Esto es una mejora ya que permite a los clientes tener nicknames. Al iniciar sesión se le muestra a ese usuario el siguiente mensaje de bienvenida: _¡Bienvenido al chat, escribe para comenzar!_. 

Para el intercambio de datos entre los clientes y el servidor se utiliza la biblioteca socket.io y el paquete express de Node.

El chat incluye cuatro comandos "extra":
* "/help" para mostrar una lista de todos los comandos que incluye
* "/list" para mostrar el numero de usuarios que estan conectados
* "/hello" que vuelve a darle la bienvenida al cliente
* "/date" nos dice que fecha es

Cuando el servidor detecta "/" espera a que se envie correctamente un comando, es decir no envia nada a los otros clientes del chat.

# Ejemplo de Funcionamiento
A continuación hay un ejemplo del funcionamiento del chat con los usuarios "Miranda123" y "Juanito27":
* Si eres Miranda se ve lo siguiente:
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P3/mirandanavegador.jpeg)
* Si eres Juanito se ve lo siguiente:
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P3/juanitonavegador.jpeg)
* Desde el terminal se ve lo siguiente:
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P3/terminal.jpeg)


## Autor
Camila Viloria Yzquier
## Licencia
![](https://github.com/camivvy/LTAW-Practicas/blob/main/P0/attribution-share-alike-creative-commons-license.png?raw=true)
