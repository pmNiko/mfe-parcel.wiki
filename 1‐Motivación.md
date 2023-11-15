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
En el componente Todo tenemos dos botones uno que genera un error que debe ser manejado en el App Shell.
Y un boton que solicita datos a una api pública de tareas.

Por último tenemos una sección con dos botones, los cuales emiten un evento. Estos eventos esperan ser escuchados por el App Shell 
con un eventListener para exponer una manera de comunicar datos entre ambas aplicaciones.

***
Ejemplo para capturar los eventos desde el App Shell:


```
function App() {
  useEffect(() => {
    const handleAddToCart = (detail: any) => {
      console.log(detail.detail);
    };
    window.addEventListener("ADD_TO_CART_TEST", handleAddToCart);

    return () => {
      window.removeEventListener("ADD_TO_CART_TEST", handleAddToCart);
    };
  }, []);

  useEffect(() => {
    const handleTestEvent = (detail: any) => {
      console.log(detail.detail);
    };
    window.addEventListener("EVENT_TEST", handleTestEvent);

    return () => {
      window.removeEventListener("EVENT_TEST", handleTestEvent);
    };
  }, []);

   return  (
    .....
   );

 }

export default App;
```

Esta seria una estrategia para compartir estados entre modulos federados.


