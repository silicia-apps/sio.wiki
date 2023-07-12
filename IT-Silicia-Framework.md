Silicia Ionic Framework (SIO) è una libreria per lo sviluppo di applicazioni ibride opensource rilasciata con licenza MIT. Questa libreria nasce con lo scopo di eliminare tutto il codice ridondante necessario per lo sviluppo in ionic o angular e con il proposito di velocizzare lo sviluppo di app ibride. 

Ecco di seguito le caratteristiche della libreria:

* integrazione stato con librerie ngxs e angular-ru/ngxs
* integrazione supporto multilingua tramite libreria transloco
* supporto plugin per vari tipi di backend (al momento appwrite)
* wrapping componenti principali di Ionic in nuovi componenti dotati di stato e altre funzionalità (come form e menu dinamici)

La libreria è ad uno stato pre-alpha. Se si desidera testare per partecipare allo sviluppo, anche solo come tester o per inviare suggerimenti 

### Installazione ###

per installare la libreria aggiungerla al proprio progetto 👍 

```
$ npm install @sio/core
```

avviare un nuovo progetto ionic con

```
$ ionic start --type=angular sio-demo blank
```

### app.modules.ts ###

aprite il file app.module.ts ed aggiungere la libreria

```typescript
...
import { environment } from '../assets/environments/environment';
import {} from '@sio/core';
...
@NgModule({
  ...
  imports: [
    ...
    SioCoreModule.forRoot(environment),
    SioCommonModule,
    ...
  ],
  ...
});
...
```

il modulo SioCoreModule va importato solamente nel modulo principale della propria applicazione, mentre SioCommonModule va importato in ogni LazyModule (tipicamente le pagine dell'app) in cui si voglia avere accesso ai componenti della libreria.

### app.component.html ###

Fatto questo occorre modificare il file app.component.html inserendo il componente principale di SIO ovvero il componente sio-app

```html
<sio-app></sio-app>
```