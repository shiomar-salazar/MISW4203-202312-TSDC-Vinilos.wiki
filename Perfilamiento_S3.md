# Reporte de Desempeño (Perfilamiento) Sprint 3

## Introduccion
En esta Iteracion se realizara un acercamiento diferente a las pruebas de perfilamiento previamente ejecutadas.
Anterioremente se realizaron pruebas de perfilamiento de la aplicacion sobre una ruta de navegacion igual para tres disponitivos fisicos diferentes, estos disposivitvos variaban en gama, capacidades de memoria, procesador y bateria

Ahora realizaremos un recorrido por todas las historias de usuario sobre un unico dispositvo tanto antes como despues de realizar las optimizaciones y cambios relacionados a buenas practicas enunciados mas adelante. El dispositivo selecionado tiene las capacidades medias de los utilizados en el reporte anterior, esto con la intencion de enfocarnos realmente en las mejoras de todas las historias de usuario y proveer mas informacion de lo entregado el sprint anterior.

| Dispositivo | Marca | Memoria RAM | Sistema Operativo | CPU | Bateria |
|-------------|-------|-------------|-------------------|-----|---------|
| Galaxy S21 FE | Samsung | 6GB | Android 13 | Octa-core Exynos 2100 | 4500 mAh |


## Buenas practicas implementadas
Para este Sprint las siguientes practicas se aplicaran a todas las historias de usuario:
### Para la Reducion de consumo de memoria
1. Elimininacion de Recursos no utilizados:
   * Con esto se intenta hacer mas ligera la aplicacion, reeduciendo archivos, variables, imagenes y otros elementos que no son utilizados o llamados por el codigo, pero que son empaquetados en el APK y creados por el codigo en runtime que consumen memoria del dispositivo.
2. Evitar la creacion de objetos en ciclos:
   * Con esto se intenta reciclar los objetos creados para evitar que nuevos sean creados y que se consuma mas memoria durante la ejecucion de ciclos en el codigo.
3. Optimizacion de Imports: 
   * Con esto se intenta reducir el consumo de memoria, llamando solo a las librerias que se utilizan en el codigo, evitando cargar librerias de mas en la memoria del dispositivo en tiempo de ejecucion.

### Para evitar los ANR's:
1. Uso de corrutinas
   * Con esto se espera evitar estados de ANR's porque la aplicacion este esperando la respuesta o este procesando dicha respuesta proveniente de las API REST del backend.
2. Uso de Caching tanto para imagenes como para contenido de backend:
   * Al igual que el anterior se espera poder reducir los escenarios de ANR's en donde la aplicacion este realizando peticiones al backend constantemente, y en su lugar carge informacion disponible en el cache del dispositivo.

### Para mejoras de accesibilidad
Por favor referirse al reporte de accesibilidad: [Accesibility Scanner Sprint 3](Accesibility_s3)

### Analisis Estatico (Android Lint)
#### Antes de la Optimizaciones

![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9a8b2274-2190-4c8e-b4fa-fc31977da4e4)


#### Despues de la Optimizaciones
![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/1d498191-c1d1-491a-8a0c-d99c0cf41f92)

## Reporte por HU
* [Perfilamiento HU01](perfilamiento_HU01)
* [Perfilamiento HU02](perfilamiento_HU02)
* [Perfilamiento HU03](perfilamiento_HU03)
* [Perfilamiento HU04](perfilamiento_HU04)
* [Perfilamiento HU05](perfilamiento_HU05)
* [Perfilamiento HU06](perfilamiento_HU06)
* [Perfilamiento HU07](perfilamiento_HU07)
* [Perfilamiento HU09](perfilamiento_HU09)

## PR con cambios relacionados a las micro-optimizaciones
* https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/pull/79

## Conclusiones
En esta iteracion se aplicaron muchas de las buenas practicas y mejoras a la aplicacion sobre el nuevo desarrollo similar a lo realizado el sprint pasado, con el analisis realizado sobre todas las Historias de Usuario podemos concluir lo siguiente:
* En Historias de Usuario modificadas el sprint pasado, no se presentan cambios notables en el desempeño.
* En las Historias de Usuario nuevas (implementadas desde este tercer sprint) hay cambios significativos en el uso de CPU y consumo de memoria.
* Despues de aplicar las Micro-optimizaciones el sprint pasado, estas se vuelven parte fundamental del desarrollo, por lo cual en algunos casos las mejoras se implementaron desde el inicio, como por ejemplo la optimizacion de los imports o no crear nuevos recursos innecesarios.
* El desempeño de la aplicacion mejoro de con las micro-optimizaciones pero la cantidad de desarrollo nuevo no fue la suficiente para notar cambios significativos como el sprint pasado (que se optimizaron las 5 historias en lugar de 3 como en este sprint).
* Se incluyeron mejoras de accesibilidad que ayudaron a mejorar considerablemente la estetica visual y el pintado de la aplicacion durante la ejecucion.
* Las micro-optimizaciones siguen demostrando su valor, aunque siguen muy ligadas a la experiencia y capacidades tecnicas de los ingenieros aplicandolas y ahora tambien su impacto depende de cuantas HU se micro-optimicen, tal vez considerar aplicarlas cada 5 HU en lugar de cada 3.