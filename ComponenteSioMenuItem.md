Il componente menu item è un componente privo di stato, usato per la renderizzazione di una singola voce di menu

```html
<sio-menu-item url="..." icon="..." caption="..." type="..." disabled badge="..." fab></sio-menu-item>
```

### url

Questo parametro indica la pagina da caricare alla selezione del menu da parte dell'utente. Se non indicato verrà usato il valore di default /. l'url può essere interno all'applicazione (dichiarato nelle route di angular) o esterno, in questo caso verrà aperta una nuova finestra del browser.

### caption

Questo parametro indica la label da visualizzare nella voce di menu. La label viene sempre tradotta e se non indicata viene autogenerata una stringa del tipo M_URL nel caso dell'esempio se il parametro caption non fosse indicato il suo valore sarebbe **M_PROFILE_LOGIN**.
Se nessuna caption viene fornita per un url esterno la caption creata sarà del tipo M_LINK_DOMINIO.

### 

### icon

Questo parametro contiene il nome dell'icona da utilizzare presa da ion-icons. Inserire solamente il nome senza suffissi -outline o -shade, questi suffissi verranno inseriti automaticamente e selezionati in base all'ambiente d'esecuzione (ios o android).

### badge

Questo parametro di tipo numerico mostra un contatore. Questa opzione è utile per mostrare il numero di notifiche relative ad una certa funionalità richiamabile dal menu.

## Eventi

* **sioCoreMenuItemClick()** : evento utilizzabile per personalizzare la risposta al click

## Personalizzazione

### SLOT

* **start** : area a sinistra del menu se inserito sovrascrive l'icona del menu
* **end** : area a destra del menu, se inserito sovrascrive il badge del menu

