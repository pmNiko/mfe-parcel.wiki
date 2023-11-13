### Configuración 


***

Para federar los módulos vamos a usar el plugin de vite js:
"@originjs/vite-plugin-federation": "^1.2.2"`
`
[Plugin](https://www.npmjs.com/package/@originjs/vite-plugin-federation)


***

Configuremos el archivo vite.config.ts

```
// vite.config.js
import { defineConfig } from "vite";
import react from "@vitejs/plugin-react";
import federation from "@originjs/vite-plugin-federation";

export default defineConfig({
  plugins: [
    react(),
    federation({
      name: "mfConceptRemoteAppTest",
      filename: "remoteEntry.js",
      exposes: {
        "./Todos": "./src/components/Todos",
        "./CustomButton": "./src/components/CustomButton",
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
});


```