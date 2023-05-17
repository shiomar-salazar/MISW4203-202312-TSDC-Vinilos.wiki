# Diseño de Arquitectura Sprint 3

En este segundo Sprint se trabajara en las siguientes Historia de Usuario: 

* HU06: Consultar la información detallada de coleccionista.
* HU07: Crear álbum.
* HU09: Comentar un álbum.

Por eso se ha diseñado la siguiente Arquitectura del Sistema:

## Arquitectura Base del sistema:
### MVVM
Aqui podemos ver la Arquitecutra base del sistema, el cual sera utilizado a lo largo de todo el proyecto.

![MVVM_Android_2](https://user-images.githubusercontent.com/111320185/235562469-1f476523-b056-45d8-980e-c9b629eb16e8.png)

### Navegacion del Sistema Sprint 3:
En el siguiente diagrama se puede observar la navegacion que se implemento en el Sprint 1 en blanco y negro, siendo las ventanas nuevas representadas con color.

![Nav_sprint3](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/1b8ebdff-119e-4f8b-b26a-dd1ee4438942)




## Arquitectura de HU06: Consultar la información detallada de coleccionista.
* Esta funcionalidad sera accedida unicamente desde el menu Uusario , ya que este tipo de usuario no cuenta con permisos para escritura y creacion, solo lectura de los detalles de un Coleccionistas.
* La navegacion de esta funcionalidad esta dada por:
```
Menu Usuario-> Listado de Coleccionistas -> Detalle del Coleccionista.
```
### Diagrama de Clases
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/c0038a1b-6354-4ece-b841-50b57891f496)

### Diagrama de Paquetes
![Paquetes_HU06](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/45c60fcb-0165-48d8-9ecd-5eb75407fbad)

### Diagrama de Componentes
![Componente_HU06](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/cf661f6d-d5b8-407a-8a01-7c5da777ec4d)




## Arquitectura de HU07: Crear álbum.
* Esta funcionalidad sera accedida unicamente desde el menu Coleccionista, ya que es el unico tipo de usuario con permisos para escritura y creacion.
* Para este MVP se considerara solo el Coleccionista 1, ya que no se la creacion de LogIn o identificacion de Coleccionista esta fuera del alcance del proyecto.
* Para esta HU se va a reciclar la ventana de listado de Albumes implmentada para el Usuario, solo que esa ultima tendra un boton extra "+" que permitira llevar a la ventana de creacion de Album descrita en este Diseño.
* La navegacion de esta funcionalidad esta dada por:
```
Menu Coleccionista -> Listado de Albumes -> Crear un nuevo Album.
```

### Diagrama de Clases
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/bc48c61e-6d3e-4331-ae65-f09b36a11f57)

### Diagrama de Paquetes
![Paquetes_HU07](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/2ffc929f-05b7-43a9-9cad-b1d01a3bd20a)

### Diagrama de Componentes
![Componente_HU07](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/080355d8-b9ff-4f5c-949c-a216bfd75d6a)




## Arquitectura de HU09: Comentar un álbum.
* Esta funcionalidad sera accedida unicamente desde el menu Coleccionista, ya que es el unico tipo de usuario con permisos para escritura y creacion.
* Para este MVP se considerara solo el Coleccionista 1, ya que no se la creacion de LogIn o identificacion de Coleccionista esta fuera del alcance del proyecto.
* Para esta HU se va a reciclar la ventana de listado de Albumes y la ventana de detalle de Album implmentadas para el Usuario, solo que esa ultima tendra un boton extra "+" que permitira llevar a la ventana de creacion de Comentario descrita en este Diseño.
* La navegacion de esta funcionalidad esta dada por:
```
Menu Coleccionista -> Listado de Albumes -> Detalle de un Album -> Crear Comentario.
```

### Diagrama de Clases
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/f9446ce5-c6ec-4634-b935-14c36028b20a)

### Diagrama de Paquetes
![Paquetes_HU09](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/4cd144d2-26e1-490f-8785-71bbb4676204)

### Diagrama de Componentes
![Componente_HU09](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/ccb9754b-5476-4c0c-a8b9-0f93b43a1ad1)