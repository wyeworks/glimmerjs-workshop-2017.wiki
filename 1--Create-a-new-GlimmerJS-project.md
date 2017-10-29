# Create a new GlimmerJS project

Vamos a crear un nuevo componente llamado `world-cup-draw` con el siguiente comando:

```bash
ember new world-cup-draw -b @glimmer/blueprint --web-component
```

Es importante usar la opción `--web-component` porque eso nos agrega soporte para poder utilizar el componente en cualquier página web en la que lo importemos.

> Nota: Va a aparecer un warning diciendo `The option '--web-component' is not registered with the new command. Run `ember new --help` for a list of supported options.`. Simplemente ignoren esta advertencia, su aparición es un issue conocido (https://github.com/glimmerjs/glimmer-blueprint/issues/23)