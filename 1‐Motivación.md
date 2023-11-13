### Inicio del desarrollo

***

Iniciaremos nuestro desarrollo como lo hacemos normalmente en una app de React JS.
En el App.tsx nos encontramos con el body de la app, el cual contiene:
* Encabezado de logos
* Título
* Componente de tareas
* Botones 

En el directorio /components tenemos las carpetas que contienen:
* Loading
* CustomButton
* Todos

***

Todos los componentes deben ser functional components exportados por default. 
En el componente Todo tenemos dos botones uno que genera un error no manejado, esto es a proposito 
para que sea el shell quien lo maneje en caso de producirse un error de render.
Y un boton que solicita datos a una api pública.

***

Esto es suficiente para tener una app funcional. 
Ahora solo nos resta configurar vite para exponer nuestro parcel.