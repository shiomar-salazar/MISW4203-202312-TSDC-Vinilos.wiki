# Detalle de Backlog

### HU01
| ID          | HU01 |
|-------------|------|
| Nombre      | Consultar catálogo de álbumes. |
| Descripción | Como usuario visitante quiero navegar el catálogo de los álbumes para escoger los que me más me interesan. |
| Puntos      | 8 |
|Criterios de aceptación | El título de la ventana debe ser Álbumes |
| | La ventana debe llevar un botón de ordenamiento  en la parte superior |
| | Se debe visualizar la imagen en miniatura de la caratula del álbum  |
| | Se debe visualizar el nombre del álbum al lado derecho de la imagen en miniatura  |
| | Se debe visualizar el autor del álbum en un tono de letra más claro y su ubicación debe ser inmediatamente debajo del nombre del álbum |
| |Se deben visualizar en la parte posterior de la ventana los botones Álbumes, Artistas y Coleccionistas  |
| |Se debe visualizar un botón en forma de flecha  en la parte superior de la ventana, el cual darle clic devolverá a la ventana anterior|

| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
|      Creación de la ventana Catálogo de álbumes     |    Se implementará la interfaz gráfica correspondiente a la ventana del catálogo de álbumes, que tiene como objetivo listar todos los álbumes que se encuentren registrados en la aplicación.     | Sprint 1             |
|      Creación del servicio para listar el catálogo de álbumes  |    Se implementará el servicio que consulta el catálogo de álbumes a través del consumo del recurso Get All Albums del API Vynils     | Sprint 1             |
|      Integración del servicio de consulta de álbumes con la ventana de Catálogo   |      Se integrará la información retornada del servicio de consulta de álbumes con la ventana de Catalogo y se implementará la lógica necesaria para generar la lista deslizable de álbumes, visualización de caratula del álbum en miniatura y transiciones entre ventanas| Sprint 1             |
|      Creación de pruebas E2E de la ventana de Catálogo de álbumes  |     Se implementarán las pruebas de extremo a extremo de la funcionalidad de Catalogo de álbumes, con la finalidad de validar el correcto funcionamiento y el cumplimento de los diferentes criterios de aceptación establecidos | Sprint 1             |


### HU02
| ID          | HU02 |
|-------------|------|
| Nombre      | Consulta la información detallada de un álbum |
| Descripción | Como usuario visitante quiero ver el detalle de un álbum para ampliar la informacion sobre él  |
| Puntos      | 8  |
|Criterios de aceptación |  Se debe visualizar la imagen en miniatura de la caratula del álbum  |
| | Se debe visualizar el nombre del álbum inmediatamente debajo de la caratula del álbum |
| | Se debe visualizar la fecha de lanzamiento del álbum |
| |Debajo de la fecha de lanzamiento se debe visualizar la descripción del álbum |
| |Se debe visualizar el género o los géneros del álbum, y esto debe estar posicionado debajo de la descripción del álbum |
| |Se debe visualizar la disquera del álbum  |
| |Se debe visualizar el nombre del artista del álbum  |
| |Se debe visualizar el listado de tracks asociados al álbum  |
| |El listado de álbumes debe visualizar el nombre y la duración de cada track  |
| |Se debe visualizar un botón en forma de flecha en la parte superior de la ventana, el cual darle clic devolverá al catálogo de álbumes |

| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
|      Creación de la ventana Detalle del Album     |    Se implementará la interfaz gráfica correspondiente a la ventana del álbum seleccionado, que contendrá toda la información referente  a nombre, caratula miniatura, fecha de lanzamiento, genero, disquera, artista y tracks   | Sprint 2|
|      Creación del servicio para consultar el detalle del Álbum |    Se implementará el servicio que consulta el detalle del álbum a través del consumo del recurso Get Album By Id del API Vynils     | Sprint 2|
|      Integración del servicio de consulta del detalle del álbum con la ventana del detalle |      Se integrará la información retornada del servicio de consulta de detalle de información del álbum con la ventana de Detalle y se implementará la lógica necesaria para generar la lista deslizable de álbumes, visualización de la información del álbum, caratula del álbum en miniatura y transiciones entre ventanas| Sprint 2|
|      Creación de pruebas E2E de la ventana Detalle de Álbum   |     Se implementarán las pruebas de extremo a extremo de la funcionalidad del Detalle de un Álbum especifico, con la finalidad de validar el correcto funcionamiento y el cumplimento de los diferentes criterios de aceptación establecidos | Sprint 2|


### HU03
| ID          | HU03 |
|-------------|------|
| Nombre      | Consultar el listado de artistas. |
| Descripción | Como usuario visitante quiero ver el listado de artistas para escoger los que más me interesan. |
| Puntos      | 5 |
| Criterios de Aceptación | * En la ventana "Inicio Visitante" de la aplicacion debe exitir la opción "Catalogo de artistas" |
| | * Al dar click en la opción "Catalogo de artistas" nos lleva a una pantalla con el listado de los artistas. |
| | * La pantalla con el listado debe tener el nombre de cada artista y su correspondiente foto en miniatura |
| | * Se debe contar con una opcion para ordenar el listado de artistas de forma ascedente o descendente |
| | * Se debe contar con un botón (flecha hacia atras) para regresar a la ventana "Inicio Visitante" |
| | * Se debe contar con tres iconos en la parte inferior (Albumes, Artistas, Coleccionistas) para poder desplazarse a otras ventanas. El icono Artistas debe estar resaltado para mostrar al usuario que se encuentra en esa ventana. |

| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Creación de la ventana Catalogo de artistas | Implementacion de la interfaz gráfica que corresponde a la ventana del catálogo de artistas, donde se listaran todos los artistas que se encuentren registrados en la aplicación. | Sprint 2 |
| Creación del servicio para obtener el catálogo de artistas | Implementacion del servicio que consulta el catálogo de artistas a través del consumo del recurso Get FindAll (musicians) del API Vynils | Sprint 2 |
| Integración del servicio de consulta de artistas con la ventana de Catálogo de artistas | Integracion de la información que retorna el servicio de consulta de artistas con la ventana de Catalogo e implementacion de la lógica necesaria para generar la lista deslizable de artistas, visualización de foto del artista en miniatura, transiciones entre ventanas, y demas funciones auxilares como ordenar listado y agregar artista. | Sprint 2  |
| Creación de pruebas unitarias | Implementacion de pruebas unitarias para la ventana de Catalogo de artistas, para validar el listado de artistas obtenido y el funcionamiento de los diferentes componentes de esta ventana | Sprint 2 |

### HU04
| ID          | HU04 |
|-------------|------|
| Nombre      | Consultar la información detallada de un artista. |
| Descripción | Como usuario visitante quiero ver el detalle de un artista para ampliar la información sobre él |
| Puntos      | 8  |
| Criterios de Aceptación | * Al dar click sobre cualquier artista que aparezca en la ventana "Listado de Artistas" nos lleva a una pantalla con el detalle del artista seleccionado. |
| | * La pantalla con el detalle del artista debe contener una foto del artista en la parte superior de la ventana con su nombre debajo de ella. |
| | * En la siguiente seccion de la pantalla debe mostrarse una corta biografia del artista |
| | * En la siguiente seccion de la pantalla se deben mostrar los principales albumes del artista con su respectiva foto en miniatura. |
| | * En la ultima seccion de la pantalla se deben mostrar el listado de premios asociados al artista |
| | * Se debe contar con un botón (flecha hacia atras) para regresar a la ventana "Listado de Artistas" |

| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Creación de la ventana detalle de artista | Implementacion de la interfaz gráfica que corresponde a la ventana del detalle del artista, donde se mostrara informacion relevante del artista seleccionado. | Sprint 2  |
| Creación del servicio para obtener el detalle de un artista | Implementacion del servicio que consulta la informacion de un artista a través del consumo del recurso Get musicianID del API Vynils | Sprint 2  |
| Integración del servicio de consulta de artista con la ventana de detalle de artista | Integracion de la información que retorna el servicio de consulta de un artista con la ventana de detalle e implementacion de la lógica necesaria para generar la lista deslizable con la informacion relevante del artista, visualización de foto y nombre del artista, biografia, albumes principales y premios asociados al artista. | Sprint 2  |
| Creación de pruebas unitarias | Implementacion de pruebas unitarias para la ventana de detalle de artista, para validar la informacion obtenida del artista y el funcionamiento de los diferentes componentes de esta ventana | Sprint 2  |

### HU05
| ID          | HU05 |
|-------------|------|
| Nombre      | Consultar listado de coleccionistas. |
| Descripción | Como usuario visitante quiero consultar el listado de coleccionistas para seleccionar el que más me interese. |
| Puntos      | 5 |
| Criterios de Aceptación| * En la ventana principal de la aplicacion debe exitir la opción "Ver Coleccionistas" |
||* Al dar click en la opción ver coleccionistas nos lleva a una pantalla con el listado de los coleccionistas|
||* La pantalla con el listado debe tener el nombre de cada coleccionista|

| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Crear boton en la ventana principal "Ver Coleccionistas"            | Esta actividad se refiere a la creación de una opción en el menu que nos permita ver el listado de coleccionistas        | Sprint 2             |
| Crear ventana principal Listado de Coleccionistas            | Esta actividad crea la interfaz grafica donde se mostrara el listado de coleccionistas existente        | Sprint 2             |
|  Creación del servicio para consultar el listado de Coleccionistas  | Esta actividad realizara la implementación del API que permitira consultar el listado de conleccionistas registrados en la aplicacion        | Sprint 2              |
| Creación de pruebas E2E de la ventana Listado de Coleccionistas | Crear el set de pruebas E2E que nos ayude a garantizar el funcionamiento de la funcionalidad para consultar Coleccionistas |  Sprint 2|
|Creación de la navegación de Listado de Coleccionistas| Se crearan la navegación entre pantallas que permita llegar a la opción de ver el listado de coleccionistas adicional, se creara la navegaciión para volver al menu principal | Sprint 2|


### HU06
| ID          | HU06 |
|-------------|------|
| Nombre      | Consultar la información detallada de coleccionista. |
| Descripción | Como usuario visitante quiero ver el detalle de un coleccionista para conocer sus gustos musicales. |
| Puntos      | 5  |
| Criterios de Aceptación| * Al dar seleccionar el coleccionista en el listado de coleccionistas se debe abrir una nueva pantalla que muestre la información del coleccionista. |
| | * En la  nueva ventana se debe visualizar  la información de coleccionista, que correspondea los siguuientes datos : Nombre, Telefono, email |
| | * Debe existir un boton para regresar al menu principal |


| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Creación evento Ver Detalle Coleccionista | Esta actividad consiste en que al dar click a un coleccionista se debe generar un evento que nos lleve a una nueva pantalla que muestre la información del coleccionista   | Sprint 3             |
| Creación de la ventana Detalle del Coleccionista            | Esta actididad consist en en creación de la pantalla del detalle del coleccionista seleccionado mostrando la información de Nombre, Telefono, Email        | Sprint 3             |
| Boton Volver            | Se debe tener un botón para regresar al menu principal         | Sprint 3              |
| Implementar Api Consulta Coleccionista            | Se realizara la implementación del API que permita realizar la consulta del detalle del coleccionista     | Sprint  3             |
| Creación pruebas E2E de la ventana Detalle de coleccionista  | Esta actividad consiste en la creación del set de pruebas E2E que permita garantizar el funcionamiento del detalle de los coleccionistas  | Sprint  3           |
|Creación de la navegación del Detalle de coleccionista | Esta actividad consiste en la creación de la navegación entre pantallas que permita llegar a la opción de ver detalle coleccionista adicional, se creara la navegaciión para volver al menu principal | Sprint 3|


### HU07
| ID          | HU07 |
|-------------|------|
| Nombre      | Crear álbum |
| Descripción | Como coleccionista quiero agregar un álbum al listado. |
| Puntos      | 8 |
| Criterios de Aceptación | La creación de un nuevo álbum debe ser invocada después de hacer clic en el botón “+” en la ventana de listado de álbumes. | 
| | La creación de un nuevo álbum debe ser invocada después de hacer clic en el botón “+” en la ventana principal del menú de coleccionista. |
| | La creación de un nuevo álbum debe llevar a una nueva ventana para ingresar los siguientes datos. |
| | El formulario para la creación de un nuevo álbum debe tener un campo de Nombre. |
| | El campo Nombre deber alfanumérico de máximo 50 caracteres |
| | El formulario para la creación de un nuevo álbum debe tener un campo de Portada. |
| | El campo Portada deber ser un enlace a la imagen del álbum |
| | El campo Portada deber ser un alfanumérico máximo 180 caracteres |
| | El formulario para la creación de un nuevo álbum debe tener un campo de Fecha de Lanzamiento. |
| | El campo Fecha de lanzamiento debe ser una fecha con formato DD/MM/AAAA |
| | El formulario para la creación de un nuevo álbum debe tener un campo de Descripción. |
| | El campo Descripción deber ser un alfanumérico máximo 255 caracteres |
| | El formulario para la creación de un nuevo álbum debe tener un campo de Género. |
| | El campo Género debe ser un elemento de la siguiente lista: Classical/Salsa/Rock/Folk.|
| | El formulario para la creación de un nuevo álbum debe tener un campo de Disquera. |
| | El campo Disquera deber ser un elemento de la siguiente lista: Sony Music/EMI/Discos Fuentes/Elektra/Fania Records.|
| | El formulario para la creación de un nuevo álbum debe tener un botón para aceptar la creación de un álbum con la información proporcionada. |
| | El formulario para la creación de un nuevo álbum debe tener un botón para cancelar la creación del álbum, borrar la información proporcionada y regresar a la vista de Listado de álbumes. |


| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Creación de Ventana de Agregar álbum. | Esta actividad se refiere a la creación de la ventana que llevara el formulario para crear un nuevo álbum. | Sprint 3 |
| Creación de Servicio para la creación del álbum. | Esta actividad se refiere a la creación del servicio que va a realizar la peticion al backend para la creación del álbum con la información ingresada. | Sprint 3 |
| Integrar navegación con vistas existentes. | Se integrará la información retornada del servicio de creación del álbum con la ventana de creación y se implementará la lógica necesaria para generar la lista deslizable de álbumes, visualización de la información del álbum, caratula del álbum en miniatura y transiciones entre ventanas. | Sprint 3 |
| Creación de Pruebas E2E. | Esta actividad se refiere a la creación pruebas E2E para la creación de un nuevo álbum. | Sprint 3 |

### HU09
| ID          | HU09 |
|-------------|------|
| Nombre      | Comentar un álbum. |
| Descripción | Como coleccionista quiero comentar un álbum para dar a conocer mi opinión. |
| Puntos      | 5 |
|Criterios de aceptación | La creación de un nuevo comentario debe ser invocada después de hacer clic en el botón “+” en la ventana de detalle de álbum. | 
| | La creación de un nuevo comentario debe llevar a una nueva ventana para ingresar los siguientes datos. |
| | El formulario para la creación de un nuevo comentario debe tener un campo de Descripción. |
| | El campo Descripción deber ser un alfanumérico máximo 255 caracteres |
| | El formulario para la creación de un nuevo comentario debe tener un campo de Valoración. |
| | El campo Valoración debe ser un numérico con rango entre 0 y 100. |
| | El formulario para la creación de un nuevo comentario debe tener un botón para aceptar la creación del comentario con la información proporcionada. |
| | El formulario para la creación de un nuevo comentario debe tener un botón para cancelar la creación del comentario, borrar la información proporcionada y regresar a la vista de Detalle del álbum. |


| Tareas      | Detalle | Sprint a Realizarse |
|-------------|---------|---------------------|
| Creación de Ventana de Agregar comentario. | Esta actividad se refiere a la creación de la ventana que llevara el formulario para crear un nuevo comentario. | Sprint 3 |
| Creación de Servicio para la creación del comentario. | Esta actividad se refiere a la creación del servicio que va a realizar la peticion al backend para la creación del comentario con la información ingresada. | Sprint 3 |
| Integrar navegación con vistas existentes. | Se integrará la información retornada del servicio de creación de comentarios con la ventana de Detalle y se implementará la lógica necesaria para generar la lista deslizable de comeentarios, valoración de cada comentario y transiciones entre ventanas. | Sprint 3 |
| Creación de Pruebas E2E. | Esta actividad se refiere a la creación pruebas E2E para la creación de un nuevo comentario. | Sprint 3 |

# Detalles de Estimación de Puntos
| Historia de Uusario | Puntos | Explicación |
|---------------------|--------|-------------|
| HU01                | 8      | Al ser la primera historia y el equipo tener poca experiencia con Kotlin se le agrego mas puntaje.  |
| HU02                | 8      | De igual forma al ser la primera historia con detalle se agrega una puntaje alto.   |
| HU03                | 5      | Al tener la experiencia de una historia similar a la HU01, el puntaje asignado baja a 5.  |
| HU04                | 8      | Al ser esta una historia de vista de detalle y estas tienen mucha informacion especifica y que no se puede reutilizar se le asigno un puntaje mas alto. |
| HU05                | 5      | Al tener la experiencia de una historia similar a la HU01, el puntaje asignado baja a 5.  |
| HU06                | 5      | Aunque esta historia es una vista de detalle, la misma tiene poca informacion que nos permite estimarla en 5 haciendo uso del aprendizaje de las historias ya desarrolladas.  |
| HU07                | 8      | Al ser esta una historia completamente nueva (creacion en lugar de solo mostrar, el tipo de servicio, la vista, las pruebas) eestamos estimando un puntaje de 8 considerando muchas variables desconocidas a este punto.  |
| HU09                | 5      | Aunque esta historia es completamente nueva (creacion en lugar de solo mostrar) los campos e informacion a agregar es menor, lo que permite asignare un valor menor con relacion al HU07 |

### Velocidad calculada del equipo: 
- 18 puntos de Historia de Usuario.
  - Excepto el primer sprint por la incertidumbre de trabajar con un projecto en Kotlin.
