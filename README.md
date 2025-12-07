# Trabajo 34: Comparar URLs
En este trabajo tuvimos que crear un programa que compare las dos páginas web que introduzcamos. Para llevar esta tarea a cabo, tendremos que utilizar las herramientas que se consiguen con `java.net.http`.

## La clase "Resultado":
Dentro de esta clase, primero tendremos que hacer los siguientes imports:
- `import java.net.URI`: Permite introducir una URL.
- `import java.net.http.HttpClient`: Clase que nos deja enviar peticiones HTTP.
- `import java.net.http.HttpRequest`: Se trata de la solicitud que enviaremos.
- `import java.net.http.HttpResponse`: Es la respuesta que obtendremos de la solicitud.
- `import java.time.Duration`: Permite definir los tiempos.

Una vez hechos los imports, podremos crear nuestra clase Resultado, la cual constará de una url, el tiempo que tarda en responder, y su contenido.

Después, tendremos que crear el método estático "IntroducirURLs" para poder obtener todos los resultados ya comentados antes.

<img width="929" height="943" alt="Captura de pantalla 2025-12-08 003408" src="https://github.com/user-attachments/assets/6cc206c4-4838-4baa-b671-7bb00b75762e" />


## URLs
Esta será nuestra clase principal ya que es donde se encuentra el programa.

Dentro de nuestro main, tenemos que utilizar la clase creada anteriormente para que nuestro programa funcione correctamente.

Lo primero que haremos es un Scanner para que podamos introducir desde consola las páginas web que queramos y declarar HttpCliente para que la petición sea posible.

Después, tenemos que, con "Resultado", crear dos variables las cuales se encargarán de que la URL que introduzcamos pueda ser accesible por el programa.

Por último, crearemos dos if-else que nos dirán cual página respondió más rápido y cual es la que más contenido tiene.

<img width="1115" height="702" alt="Captura de pantalla 2025-12-08 003731" src="https://github.com/user-attachments/assets/c5854dcb-9462-466a-959a-69a021383946" />
