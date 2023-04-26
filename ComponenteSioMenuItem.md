Il componente menu item è un componente privo di stato, usato per la renderizzazione di una singola voce di menu

```html
<sio-menu-item url="/profile/login" icon="person" caption="Login" type="navigate" disabled="false" badge="3" fab="false"></sio-menu-item>
```

### url

Questo parametro indica la pagina da caricare alla selezione del menu da parte dell'utente. Se non indicato verrà usato il valore di default home #

### caption

Questo parametro indica la label da visualizzare nella voce di menu. La label viene sempre tradotta e se non indicata viene autogenerata una stringa del tipo M_URL nel caso dell'esempio se il parametro caption non fosse indicato il suo valore sarebbe **M_PROFILE_LOGIN** 


