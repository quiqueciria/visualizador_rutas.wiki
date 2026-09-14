Welcome to the visualizador_rutas wiki!

Está pendiente organizar la wiki, pero hay que incluir esto

- 🟢 Para verlo en un servidor web normal hay que crear un archivo .json dentro de la carpeta de rutas que nos devuelve la lista de .gpx ; entonces el código en `index.html` ya no depende del listado HTML de la carpeta del servidor. Ahora la carga pasa a ser:
    1. `fetch('gpx/routes.json')`
    2. leer el array de nombres `.gpx`
    3. `fetch('gpx/' + archivo)` para cada uno
    4. `parseGPX()` para convertirlo en líneas sobre el mapa
    
    Eso elimina la dependencia de que el servidor web exponga la carpeta `gpx` como un “Index of” HTML, que es lo que rompía el despliegue en un hosting normal.
    ➜ IMPORTANTE. Es necesario actualizar el archivo .json cada vez que se añada un ruta nueva en .gpx
