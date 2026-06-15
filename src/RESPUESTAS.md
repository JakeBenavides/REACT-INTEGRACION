/*
24. Preguntas de análisis

1. ¿Para qué sirve useState en este laboratorio?
useState se utiliza para almacenar y actualizar datos dentro de los componentes,
como el título, el contenido, el autor, la búsqueda y la lista de publicaciones.

2. ¿Por qué usamos useEffect para cargar las publicaciones?
Porque permite ejecutar código cuando el componente se monta por primera vez.
En este caso, se usa para llamar a la API y cargar las publicaciones automáticamente
al iniciar la aplicación.

3. ¿Qué diferencia hay entre api.js y postService.js?
api.js configura Axios con la URL base y opciones generales.
postService.js utiliza esa configuración para realizar operaciones específicas
relacionadas con las publicaciones, como obtener, crear y eliminar posts.

4. ¿Por qué separamos la lógica en un custom hook?
Para reutilizar código y mantener separados los datos de la interfaz.
El hook usePosts se encarga de la lógica de negocio mientras que GestorPosts
se enfoca en mostrar la información al usuario.

5. ¿Qué hace setPosts(datos.slice(0, 10))?
Guarda en el estado únicamente las primeras 10 publicaciones obtenidas desde la API.
slice(0, 10) crea una copia con los elementos desde la posición 0 hasta la 9.

6. ¿Qué hace filter cuando eliminamos una publicación?
filter crea un nuevo arreglo excluyendo la publicación cuyo id coincide con el que
se desea eliminar. De esta forma el estado se actualiza sin modificar directamente
el arreglo original.

7. ¿Qué ocurre si la API no responde?
Se produce un error que es capturado por el bloque catch, donde se muestra un mensaje
indicando que no se pudieron cargar o procesar las publicaciones.

8. ¿Por qué se usa preventDefault() en el formulario?
Para evitar que el navegador recargue la página al enviar el formulario.
Así React puede manejar el envío y actualizar la interfaz sin perder el estado.

9. ¿Qué ventaja tiene Axios frente a escribir todo directamente con fetch?
Axios simplifica las solicitudes HTTP, convierte automáticamente las respuestas JSON,
permite configurar una URL base y facilita el manejo de errores y tiempos de espera.

10. ¿Qué parte del proyecto se encarga de la interfaz visual?
Principalmente el componente GestorPosts.jsx, que muestra formularios, botones y
publicaciones, junto con App.jsx que organiza la aplicación.
Los estilos visuales se encuentran en index.css.
*/