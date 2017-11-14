## Build del web component

Correr el siguiente comando para generar los archivos para usar el web component en otro proyecto

```bash
ember build
```

Esto nos deja una serie de archivos css y js en la carpeta `dist`

## Usar el widget con el sorteo del mundial en una página web externa

Para probar el widget vamos a crear una página web en una nueva carpeta, corriendo los siguientes comandos:

```bash
mkdir website
cd website
cp -R ../dist .
touch index.html
```

Abrimos el archivo `index.html` y ponemos este contenido:

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>Page using our web component</title>
    <script src="dist/app.js" defer></script>
    <link rel="stylesheet" href="dist/app.css">
  </head>
  <body>
    <h1>My web</h1>
    <div>The widget: <world-cup-draw></world-cup-draw></div>
  </body>
</html>
``` 

Para probarlo levantamos un web server cualquiera en la carpeta en que creamos este archivo `index.html`. Si tenemos instalado Python, una forma sencilla de levantar un server es la siguiente:

```bash
python -m SimpleHTTPServer
```

Finalmente, probamos nuestra página de ejemplo que contiene el web component ingresando a http://localhost:8000.
