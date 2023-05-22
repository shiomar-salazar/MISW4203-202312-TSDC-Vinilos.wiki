# Pruebas de Accesibilidad - Sprint 3

## Cambios Realizados para Mejorar la Accesibilidad
En esta iteracion se implementaron cambios o correcciones de elementos de accesibilidad presentes en nuestra aplicacion, en la siguiente lista se enumeran los cambios referentes a accesibilidad realizados y sus efectos en la aplicacion:

1. Reducir el uso de tamaños definidos en elementos graficos de la interfaz:
   * Con esto se permite el autoescalamiento de Android de las pantallas de mayor tamaño, usando el atributo _wrap_content_, los elementos siempre estarian condicionados por el contenidos de los mismos y no a tamaños de pixeles.
1. Establecer valores de _android:maxWidth_, _android:minHeight_:
   * Con esto y el punto anterior se pueden establecer interfaces de usuario que cambien segun el tamaño de la pantalla, pero manteniendo ciertos parametros y estetica visual.
2. Correcciones de contraste de colores en la aplicacion:
   * Con estas modificaciones se espera ayudar a la personas con limitaciones de visibilidad a poder diferenciar claramente entre textos y elementos de la interfaz teniendo buenos contrastes entre el fondo y los colores usados de al menos 4.5:1.
4. Habilitando parametros de _android:contentDescription_:
   * Con este parametro se provee una descripcion que puede ser utilizado por personas con limitaciones visuales para usar la aplicacion movil desarrollada con la ayuda de lectores de pantalla, proveyendo una descripcion de la funcionalidad o intencion de un elemento en la interfaz de usuario.

## Resultados del Analisis previo a los Cambios de Accesibilidad
### Android Lint
Android Lint no reporta mejoras de accesibilidad estaticamente.

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/13729172-4e66-415f-aee2-5605a68dd696)

### Analisis de Ventanas de Apps
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/782dd4bb-064d-4eaa-bd0d-be4d25528e09)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/27e9e941-3394-4b8b-83a1-cd1e565ba8c7)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/e88db39a-8496-4254-8bd1-335640cceae6)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/05959cc6-6a52-4447-bf60-71069e331506)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/b6d087ba-3be9-42ff-aafd-e3e479501749)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/0851c9a6-e1ac-4c25-afd3-cef337df0194)

### Herramienta Accessibility Scanner

<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/c5c172bc-299b-4bab-aa32-be2d921ea734"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/ec679e4c-41bf-40ee-a310-31f87dd8006b"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/31e77deb-7db7-4373-ba48-d0301d8d0323"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/dfda33f0-f089-49dc-a260-e779155bca97"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/35d50ee9-0367-4e0a-ae14-83a457d3b272"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/8d46ba81-65eb-4824-a78a-411cf3426f83"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/48a88eb3-8da4-467c-a05b-65d49183b54a"  width="25%" height="25%">

## Resultados del Analisis posterior a los Cambios de Accesibilidad
### Analisis de Ventanas de Apps

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/10736a15-5f00-4489-a66d-0f9aacb840fd)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57dbee53-87f8-40fb-ad2e-fec709fac61a)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57dbee53-87f8-40fb-ad2e-fec709fac61a)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57dbee53-87f8-40fb-ad2e-fec709fac61a)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/5d3ce4f5-2d6e-4c5b-81c8-94e64a514d70)

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57dbee53-87f8-40fb-ad2e-fec709fac61a)

### Herramienta Accessibility Scanner

> Los resultados despues de los cambios muestran algunos problemas de accesibilidad, pero son refentes al contraste entre las imagenes y el borde las tarjetas en los listados, este error esta siendo ignorado, ya que son elementos descargados desde el backend.

<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/5af1354e-5aec-436e-b3a3-2a188bdb258b"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/8f26b4e5-6ebe-4ddc-be26-8d53bdf66ae5"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/fb65cade-40d4-4613-bb3c-c7c53141a114"  width="25%" height="25%">
<img src="https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57be8ae6-ec6a-40e3-ad95-cd69245227de"  width="25%" height="25%">

## Listado de PR's relacionados a Accesibilidad
* https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/pull/78

## Conclusiones

Despues de realizar los ejercicios de analisis de Accesibilidad y correccion de la mayoria de los problemas de accesibilidad nos pudimos percatar que muchos de los elementos corregidos no solo representan una mejoria a nivel de accesibilidad, sino tambien unas buenas practicas que hacen del desarrollo mas facil y mantenible.

Nos pudimos percatar que muchos de los problemas de accesibilidad venian del desarrollo de las primera iteraciones, en donde no teniamos el mismo nivel de capacidades tecnicas que en este ultimo sprint, por lo cual se podria decir que a medida que paso el tiempo, agarramos mejores practicas de desarrollo generales (incluidas de accesibilidad) que nos permitio tener un mejor producto de software.

Por ultimo podemos agregar que Android Studio proporciona muchas herramientas para este analisis de accesibilidad que nos ayudo ampliamente a realizar algunas correcciones de forma estatica (antes de ejecutar las pruebas en la aplicacion corriendo) que definitivamente formaran parte de nuestra caja de herramientas obligado ante un futuro desarrollo Android de forma profesional.