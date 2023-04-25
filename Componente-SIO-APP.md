### Descrizione 

sio-app è il componente principale di un'applicazione sio, ogni applicazione SIO deve avere nel proprio app.component.ts il seguente codice

```html
<sio-app></sio-app>
```

Questo è il codice minimo per avere un'app simile al template blank di ionic framework.

## Parametri

### title

il parametro title assegna un titolo all'applicazione e va utilizzato nel seguente modo

```
<sio-app title="Demo App"></sio-app>
````

Il Framework prima di visualizzare il parametro tenta di tradurlo tramite la libreria ngtransloco, se nessuna traduzione viene trovata allora viene utilizzato il testo inserito per tutte le lingue (in questo caso **Demo App**).

Se nessun titolo viene inserito il framework utilizzerà il titolo **APP_TITLE** è una buona pratica lasciare questo titolo e usare le traduzioni per visualizzare il corretto nome dell'app all'utente.

assets/i18n/it.json
````json
{
  "APP_TITLE": "Applicazione Demo"
}

````
````json
{
  "APP_TITLE": "Demo Application"
}
````

### sidemenu

Il parametro sidemenu serve per indicare il tipo di sidemenu utilizzato nell'applicazione

````html
<sio-app sidemenu="..."></sio-app>
````
il valore di sidemenu può essere 

* **none** nessun sidemenu (default)
* **overlay**
* **reveal** 
* **push**
* **toogle** nessuna swipe gesture

### menu

````html
<sio-app menu="..."></sio-app>
````
Il valore di menu è l'id del menu da visualizzare nella sidebar per vedere come dichiarare un menu visualizzare il [Componente sio-menu](https://github.com/silicia-apps/sio/wiki/Componente-SIO-MENU)
