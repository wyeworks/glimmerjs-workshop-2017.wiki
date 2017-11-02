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

Comprobemos que ese código funciona bien, para luego implementar nuestra primera versión del sorteo. Para acceder a la lista de equipos en el componente se utiliza `this.args.teams`. Entonces podemos tener esta implementación (de nuevo, en `src/ui/components/DrawPot/component.ts`)

```ts
import Component from '@glimmer/component';

export default class DrawPot extends Component {
  draw() {
    alert(`The selected team is: ${this._drawTeam()}`);
  }

  // this.args.teams tiene la lista de equipos que el componente recibe
  // como argumento

  _drawTeam(): string {
    const teams: string[] = this.args.teams;
    const randomIndex = Math.floor(Math.random() * teams.length);

    return teams[randomIndex];
  }
};
```

## Mostrar el equipo que se sortea en la página

Queremos que el usuario vea en la página el equipo seleccionado, para eso vamos al template del componente y agregamos la siguiente línea (en `src/ui/components/DrawPot/template.hbs`):

```hbs
...

<p>The selected team is <strong>{{selectedTeam}}</strong></p>
```

Ahroa, vamos a agregar una propiedad con el nombre `selectedTeam` en el componente, editamos el archivo `src/ui/components/DrawPot/component.ts` declarando esta propiedad y modificando la función `draw()`:

```ts
...

export default class DrawPot extends Component {
  // Agregamos esta línea
  selectedTeam: string

  draw() {
    // Cambiamos esta línea
    this.selectedTeam = this._drawTeam();
  }

  ...
};
```

Cuando probamos estos cambios, en realidad vemos que al cliquear en el botón no se despliega el nombre del equipo sorteado. Si abrimos la consola de desarrollo vemos una excepción `UntrackedPropertyError`:

![](https://i.imgur.com/pbsWJlu.png)

La solución a este problema es marcar la propiedad `selectedTeam` como _tracked_. De esta forma, Glimmer sabe que debe actualizar el DOM cada vez que el valor de `selectedTeam` es modificado.

El archivo `src/ui/components/DrawPot/component.ts` debe quedar así:

```ts
import Component, { tracked } from '@glimmer/component';

export default class DrawPot extends Component {
  @tracked selectedTeam: string

  draw() {
    this.selectedTeam = this._drawTeam();
  }

  _drawTeam(): string {
    const teams: string[] = this.args.teams;
    const randomIndex = Math.floor(Math.random() * teams.length);

    return teams[randomIndex];
  }
};
```

## Permitir sortear una sola vez

Una vez que se haya sorteado un equipo vamos a deshabilitar el botón. Editamos la línea donde tenemos definido el botón en el archivo `src/ui/components/DrawPot/template.hbs`, agregando el atributo `disabled`:

```hbs
...

<button onclick={{action draw}} disabled={{drawDone}}>Draw!</button>

...
```

Ahora necesitamos que el componente tenga una propiedad `drawDone` cuyo valor inicial sea `false` y pase a ser `true` cuando se sortea el equipo. Como es un valor que se puede deducir a partir de la propiedad `selectedTeam` vamos a implementar una función que devuelva ese valor y usar el `get` de ES5 para que se exponga como una propiedad de la clase del componente.

En el archivo `src/ui/components/DrawPot/component.ts` agregamos las siguientes líneas de código:

```ts
    draw() {
      ...
    }
  
    // Se agregan estas líneas
    @tracked('selectedTeam')
    get drawDone(): boolean {
      return !!this.selectedTeam;
    }
 
    _drawTeam(): string {
      ...
    }
```  

Aquí estamos indicando que el valor de la propiedad `drawDone` se actualice cuando `selectedTeam` cambia, y de esa forma la interfaz se actualizará mostrando el nombre del país sorteado.

Finalmente, vamos a mostrar el párrafo que dice "The selected team is ..." una vez que se haya sorteado el equipo. Editamos la última línea del archivo `src/ui/components/DrawPot/template.hbs` de la siguiente forma:

```diff
-<p>The selected team is <strong>{{selectedTeam}}</strong></p>
 +{{#if drawDone}}
 +  <p>The selected team is <strong>{{selectedTeam}}</strong></p>
 +{{/if}} 
```


