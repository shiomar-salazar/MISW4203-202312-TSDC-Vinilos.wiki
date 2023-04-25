# Diseño de Arquitectura Sprint 1

En este primer Sprint se trabaja en la Historia de Usuario: 

* HU01: Consultar catálogo de álbumes.
* HU03: Consultar el listado de artistas.

Por eso se ha diseñado la siguiente Arquitectura del Sistema:

## Arquitectura Base del sistema:
### MVVM
Aqui podemos ver la Arquitecutra base del sistema, el cual sera utilizado a lo largo de todo el proyecto.

![MVVM_Android](https://user-images.githubusercontent.com/111320185/233661043-8993b2a6-7cfd-4984-9e35-fe92a71ed04c.png)

### Navegacion del Sistema Sprint 1:
En esta seccion podemos ver la navegacion que sera implementada para cumplir con la implementacion de las historias seleccionadas.
Este diagrama se ira actualizado a medida que avancen los sprint de desarrollo agregando las nuevas vistas y navegaciones.

![Pateques_HU01](https://user-images.githubusercontent.com/111320185/234149829-edaa3748-7b3f-41dc-a567-05fc602061c8.png)

## Arquitectura de HU01: Consultar catálogo de álbumes.
* Esta historia se centra en poder ver el Catálogo de Albumespresentes en el Backend en forma de lista.
* Esta vista tiene ser accesible desdel Menu Principal -> Menu de Usuario ya que este solo contiene permisos de lectura mas no de modificacion.
* En las siguientes secciones se expondra solamente la vista correspondiente a la Historia de Usuarion en cuestion, esto con la finalidad de ayudar al proceso de desarrollo evitando tener informacion innecesaria y ayudando al lector a compreder mejor las Historias de Usuario como elementos individuales.
### Diagrama de Clases
![image](https://user-images.githubusercontent.com/111320185/233675523-88dc5dbe-4b42-4ba6-a79f-86ccae12adfc.png)


### Diagrama de Paquetes
En el diagrama es posible evidenciar la implementación de los patrones de diseño MVVM, Repository y Service Adapter, en donde la mayoría de la implementación hasta ahora desarrollada está enfocada a Albums.

![Pateques_HU01](https://user-images.githubusercontent.com/111320185/234150021-b1916dbf-d880-427d-b2b2-176fc5f4fff6.png)


### Diagrama de Componentes
![Componente_HU01](https://user-images.githubusercontent.com/111320185/233672447-c35e1a98-7066-48b9-96a2-0e03aac37d59.png)

## Arquitectura de HU03: Consultar el listado de artistas.
* Esta historia se centra en poder ver el Catálogo de Artistas presentes en el Backend en forma de lista.
  * En la descripcion del modelo de datos, se expone que los Artistas (Performer) pueden ser Musicos (Musicians) o Bandas (Bands), como equipo se decidio canservar el nombre de Performer pero unicamente incluir los Musicians a la implmentacion, esto con la finalidad de cumplir los tiempos dado el alcance de las 3 iteraciones de desarrollo pero aun asi dejar las bases para la futura integracion de Bands a la aplicacion. 
* Esta vista tiene ser accesible desdel Menu Principal -> Menu de Usuario ya que este solo contiene permisos de lectura mas no de modificacion.
* En las siguientes secciones se expondra solamente la vista correspondiente a la Historia de Usuarion en cuestion, esto con la finalidad de ayudar al proceso de desarrollo evitando tener informacion innecesaria y ayudando al lector a compreder mejor las Historias de Usuario como elementos individuales.
### Diagrama de Clases
![image](https://user-images.githubusercontent.com/111320185/233676228-b3173350-1ebb-4574-a424-503a2d0f7eac.png)

### Diagrama de Paquetes
En el diagrama es posible evidenciar la implementación de los patrones de diseño MVVM, Repository y Service Adapter, en donde la mayoría de la implementación hasta ahora desarrollada está enfocada a Artistas (Performers).

![Pateques_HU03](https://user-images.githubusercontent.com/111320185/234149930-c1a903cf-e9d5-48fd-ab38-38ac1677121b.png)


### Diagrama de Componentes
![Componente_HU03](https://user-images.githubusercontent.com/111320185/233672490-c8d990ae-ecfa-47ec-9978-28b294895e48.png)


