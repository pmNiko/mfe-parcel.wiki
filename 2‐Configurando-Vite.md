### Configuración 


***

Para federar los módulos vamos a usar el plugin de vite js:
"@originjs/vite-plugin-federation": "^1.2.2"`
`
[Plugin](https://www.npmjs.com/package/@originjs/vite-plugin-federation)


***

Configuremos el archivo vite.config.ts

```
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import federation from "@originjs/vite-plugin-federation";

export default defineConfig({
  plugins: [
    react(),
    federation({
      name: "mfe-parcel",
      filename: "mfe-parcel-entry.js",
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
  base: "/mfe-parcel/",
});


```

***

Algunas menciones:
* name: representa el nombre con el cual llamaremos a nuesto módulo federado.
* filename: representa el endpoint final para encontrar el chunck en la url.
* exposes: es el objeto de exposición de módulos 
<br/>
 nombre del módulo | ubicación dentro del proyecto 

"./ParcelTest"           | "./src/pages/ParcelTest" 











