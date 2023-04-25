Il componente sio menu genera automaticamente un menu basato su una descrizione json

```html
<sio-menu id="..."></sio-menu>
```

id è l'id di un menu precedemente caricato nello stato dell'app tramite la configurazione iniziale.

assets/environment/environment.ts
```typescript
export const environment: SioCoreEnvironmentInterface = {
  ...
  app = {
    ...
    menu: {
      main: {
        id: 'main',
        items: {
          1: { id: 1, icon: 'home', url: 'home' },
          2: { id: 2, icon: 'notifications', url: 'one' },
          ...
        },
      },
      ...
    }
    ...
  }
  ...
}
```