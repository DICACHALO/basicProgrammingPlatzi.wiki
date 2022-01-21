_**Veamos cómo utilizar el DOM**_

 
Los objetos contienen: 

Métodos: funciones dentro de un objeto.

Atributo o propiedad: variables internas que almacenan valores.

💻 console.log() nos permite imprimir un mensaje en el navegador, permite ejecutar un proceso de depuración mucho más fácil.

Usar inspeccionar elemento/consola para ver los diferentes atributos:

`<script type="text/javascript">`

    `var ruta = window.location;`

    `console.log(ruta);`

    `console.log(window);`

    `console.log(console);`

    `console.log(navigator);`

    `console.log(document);`

    `document.write("Estás en: " + ruta);`

 `</script>`


> Recuerda:

* Los paréntesis siempre aparecen cuando necesito invocar una función y por dentro coloco el parámetro. Por ejemplo, `write` es una función del objeto `document`. (_Escribe este mensaje en el documento_).

* Window es un objeto que hace referencia a toda la pestaña del navegador, podemos acceder a la ruta del archivo con: `window.location;` 

* `location` es una variable interna del objeto `window`. Cuando una variable es parte de un objeto se le denomina **atributo** (o propiedad).

* Cuando las funciones son parte de un objeto se llaman **métodos**.

* Las únicas etiquetas que deben ir a la misma altura de la etiqueta html es head y body
 
* `window.location ` devuelve la ruta de la página
 
* Cuándo quieres depurar un programa puedes usar console.log para ver mensajes en la consola.

* `console.log(ruta);` podemos ver información más detallada que hay dentro de `ruta`. Por ejemplo podemos acceder a otra información con `console.log(ruta.origin);`
***

Más información en:

https://developer.mozilla.org/en-US/docs/Web/API/Console