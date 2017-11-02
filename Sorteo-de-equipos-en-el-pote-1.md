## Agregar un botón para hacer el sorteo

Agregamos un botón en el template del componente `DrawPot`. Agregamos la siguiente línea al final del archivo `src/ui/components/DrawPot/template.hbs`:

```hbs
...

<button onclick={{action draw}}>Draw!</button>
```

Ese botón invocará la función `draw` cuando se haga click, entonces agregemos esa función en el archivo `src/ui/components/DrawPot/component.ts` para ver que funciona bien:

```ts
import Component from '@glimmer/component';

export default class DrawPot extends Component {

  // Agregamos esta función
  draw() {
    alert("Draw a team!");
  }
};
```