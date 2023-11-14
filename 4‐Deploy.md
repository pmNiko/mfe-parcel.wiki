### Puesta en marcha


***
#### Development 
  - Instale los modulos de node: $ yarn install
  - Despliegue la app en modo dev: $ yarn dev
  - Despliegue el proyecto: $ yarn deploy
  - Ahora para comprobar que se esta sirviendo el chunck ingrese a:
    - http://localhost:5001/assets/remoteEntry.js
    - el puerto esta expuesto de manera estricta.

***

#### Deploy
  - Deploy del parcel: $ yarn deploy
  - Esto genera un build de la app y lo sirve en el puerto 5001 de manera estricta.
  - Para consumir este parcel se puede lograr mediante la url: "http://localhost:5001/assets/remoteEntry.js"
  - Ejemplo de config en vite.config.js
    - remotes: { mfConceptRemoteAppTest: "http://localhost:5001/assets/remoteEntry.js" }

***

#### Producción
  - Deploy del parcel: $ yarn build
  - Esto genera un build de la app en la carpeta dist
  - Supongamos que este contenido lo servimos en un directorio de apache
    - public_html/parcelTest/ <---- .... ---->
  - Para consumir este parcel se puede lograr mediante la url: "<[domain]><[parcelTest]>/assets/remoteEntry.js"


***
#### Primeras configuraciones de vite.config.js

```
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import federation from "@originjs/vite-plugin-federation";

export default defineConfig({
  base: "./",    <---- Soluciona el error de busquedas de assets para el index.html
  plugins: [
    react(),
    federation({
      name: "mfConceptRemoteAppTest",
      filename: "remoteEntry.js",
      exposes: {
        "./ParcelTest": "./src/pages/ParcelTest",
      },
      shared: ["react", "react-dom"],
    }),
  ],

  build: {
    modulePreload: false,
    target: "esnext",     <---- Soluciona el error de build 
    minify: false,
    cssCodeSplit: false,
  },
});
```


***

### Declare modulo

Por último se debe declarar el módulo en el archivo de configuración de vite-env.d.ts
```
/// <reference types="vite/client" />

declare module "mfConceptRemoteAppTest/*";
```
De lo contrario TS nos acusará un error al consumir el parcel.

















