# proyecto_pwa

Proyecto Angular 14 (marzo-abril de 2023) para probar cómo se convierte una aplicación Angular en una PWA. Es muy básico: el contenido de la página sigue siendo el de la plantilla de Angular CLI.

## Qué hay

- Módulo `ServiceWorkerModule` registrado (`ngsw-worker.js`) y configuración en `ngsw-config.json`.
- `src/manifest.webmanifest` con los iconos de 72 a 512 px.
- `ng build` compila sin errores. No he comprobado desde aquí que se pueda instalar como aplicación ni que el service worker funcione.

## Cómo probarlo

El service worker solo se activa en la compilación de producción, y hay que servirla con un servidor estático, por ejemplo:

```
npm ci
npx ng build
npx http-server -p 8080 dist/proyecto_pwa
```

## Licencia

MIT, ver [LICENSE](LICENSE).

---

# proyecto_pwa (English)

An Angular 14 project (March-April 2023) to try out turning an Angular app into a PWA. It is very basic: the page content is still the Angular CLI template.

## What's inside

- `ServiceWorkerModule` registered (`ngsw-worker.js`) with its configuration in `ngsw-config.json`.
- `src/manifest.webmanifest` with icons from 72 to 512 px.
- `ng build` compiles without errors. I have not checked from here that it can be installed as an app or that the service worker works.

## Trying it

The service worker only runs in the production build, which has to be served by a static server, for example:

```
npm ci
npx ng build
npx http-server -p 8080 dist/proyecto_pwa
```

## License

MIT, see [LICENSE](LICENSE).
