# Diseño de Arquitectura Sprint 2

En este segundo Sprint se trabajara en las siguientes Historia de Usuario: 

* HU02: Consulta la información detallada de un álbum.
* HU04: Consultar la información detallada de un artista.
* HU05: Consultar listado de coleccionistas.

Por eso se ha diseñado la siguiente Arquitectura del Sistema:

## Arquitectura Base del sistema:
### MVVM
Aqui podemos ver la Arquitecutra base del sistema, el cual sera utilizado a lo largo de todo el proyecto.

![MVVM_Android_2](https://user-images.githubusercontent.com/111320185/235562469-1f476523-b056-45d8-980e-c9b629eb16e8.png)

### Navegacion del Sistema Sprint 2:
En el siguiente diagrama se puede observar la navegacion que se implemento en el Sprint 1 en blanco y negro, siendo las ventanas nuevas representadas con color.

![Nav_sprint2](https://user-images.githubusercontent.com/111320185/235561427-53a6035c-7117-41b4-9e32-a1144b4b1591.png)

## Arquitectura de HU02: Consulta la información detallada de un álbum.
* Esta historia se centra en poder ver el Detalle los álbum previamente presentados en forma de Lista.
* Esta vista tiene ser accesible desdel Menu Principal -> Menu de Usuario -> Catálogo de álbumes, seleccionando cada álbum para ver el detalle, ya que este solo contiene permisos de lectura mas no de modificacion.
* En las siguientes secciones se expondra solamente la vista correspondiente a la Historia de Usuarion en cuestion, esto con la finalidad de ayudar al proceso de desarrollo evitando tener informacion innecesaria y ayudando al lector a compreder mejor las Historias de Usuario como elementos individuales.

### Diagrama de Clases
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/7473906c-6281-4a97-a102-34d61bba6b01)

### Diagrama de Paquetes
* Algunos elementos en este diagrama son compartidos con el Catalogo de álbumes pero aun asi representa una vista completa de los paquetes involucrados en esta Historia de Usuario

![Paquetes_HU02](https://user-images.githubusercontent.com/111320185/235807769-4906093c-1b4f-4ed4-860f-2dd43c72a695.png)

### Diagrama de Componentes
* Este diagrama es el mismo que el presentado para la HU01, ya que forma parte del mismo componente.
![Componente_HU02](https://user-images.githubusercontent.com/111320185/235573399-8efdc8e3-a6a0-45c0-af0b-64e08da860df.png)



## Arquitectura de HU04: Consultar la información detallada de un Artista.
* Esta historia se centra en poder ver el Detalle los Artistas previamente presentados en forma de Lista.
* Esta vista tiene ser accesible desdel Menu Principal -> Menu de Usuario -> Catálogo de Artistas, seleccionando cada artista para ver el detalle, ya que este solo contiene permisos de lectura mas no de modificacion.
* En las siguientes secciones se expondra solamente la vista correspondiente a la Historia de Usuarion en cuestion, esto con la finalidad de ayudar al proceso de desarrollo evitando tener informacion innecesaria y ayudando al lector a compreder mejor las Historias de Usuario como elementos individuales.

### Diagrama de Clases
![image](https://user-images.githubusercontent.com/111320185/235804775-9b949db4-eac0-4566-ab52-f1d47f415d15.png)

### Diagrama de Paquetes
* Algunos elementos en este diagrama son compartidos con el Catalogo de Artista pero aun asi representa una vista completa de los paquetes involucrados en esta Historia de Usuario
![Paquetes_HU04](https://user-images.githubusercontent.com/111320185/235808055-f6519d0d-1d9c-437d-9488-bdc8e6b98592.png)

### Diagrama de Componentes
* Este diagrama es el mismo que el presentado para la HU03, ya que forma parte del mismo componente.
![Componente_HU04](https://user-images.githubusercontent.com/111320185/235573414-8e4ac6fc-26b5-46d6-9c68-b6c9fdd2b7d3.png)



## Arquitectura de HU05: Consultar listado de coleccionistas.
* Esta historia se centra en poder ver el Catálogo de Coleccionistas presentes en el Backend en forma de lista.
* Esta vista tiene ser accesible desdel Menu Principal -> Menu de Usuario ya que este solo contiene permisos de lectura mas no de modificacion.
* En las siguientes secciones se expondra solamente la vista correspondiente a la Historia de Usuarion en cuestion, esto con la finalidad de ayudar al proceso de desarrollo evitando tener informacion innecesaria y ayudando al lector a compreder mejor las Historias de Usuario como elementos individuales.

### Diagrama de Clases
![image](https://user-images.githubusercontent.com/111320185/235562140-e3c581c2-99c0-4466-8ed5-0e5d494febe5.png)

### Diagrama de Paquetes
En el diagrama es posible evidenciar la implementación de los patrones de diseño MVVM, Repository y Service Adapter, en donde la mayoría de la implementación hasta ahora desarrollada está enfocada a Colleccionista (Collector).
![Paquetes_HU05](https://user-images.githubusercontent.com/111320185/235574408-7aa4ca57-0d3a-4347-92db-785b80a73494.png)

### Diagrama de Componentes
![Componente_HU05](https://user-images.githubusercontent.com/111320185/235561312-e527a68b-3625-40fa-ab4e-6e366f854c7f.png)