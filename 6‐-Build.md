### Deploy

Para el deploy de producción vamos a realizar algunos cambios que vamos a detallar a contianuación.

Primeramente vamos a modificar el archivo vite.config.js 

```js
import { defineConfig, loadEnv } from "vite";
import react from "@vitejs/plugin-react";
import federation from "@originjs/vite-plugin-federation";

export default defineConfig(({ mode }) => {
  Object.assign(process.env, loadEnv(mode, process.cwd(), ""));

  return {
    plugins: [
      react(),
      federation({
        filename: "mfe-parcel-entry.js",
        name: "mfe-parcel",
        exposes: {
          "./ParcelTest": "./src/pages/ParcelTest",
        },
        shared: ["react", "react-dom"],
      }),
    ],
    build: {
      modulePreload: false,
      target: "esnext",
      minify: false,
      cssCodeSplit: false,
    },

    base: process.env.VITE_BASENAME,
  };
});

```

Con esta configuración estamos indicando que accederemos al valor de las variables de entorno.
Creamos entonces el archivo .env para deploy local 

`VITE_BASENAME="/mfe-parcel"`

Esto nos serviria en el caso que estuvieramos deployando el distribuible en un servidor apache, 
dentro de una subcarpeta /mfe-parcel.


***

### render.com

Para exponerlo en un entorno real utilizaremos el sevicio gratuito de render.com 
Debemos tener en cuenta para exponer nuestro modulo federado que este debe tener configurado los headers, 
de lo contrario arrojará error de cors. 

![.](https://github.com/pmNiko/mfe-parcel/blob/main/images/vi.png?raw=true)

![.](https://github.com/pmNiko/mfe-parcel/blob/main/images/cors.png?raw=true)

***

[Link de la app](https://mfe-parcel.onrender.com/)


[Link del recurso a consumir](https://mfe-parcel.onrender.com/assets/mfe-parcel-entry.js)

Este último será la url que usaremos como variable de entorno para consumir el módulo federado.



















