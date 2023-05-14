# Estrategia de Pruebas Sprint 3
En este Segundo Sprint se trabaja en las siguientes Historias de Usuario:

* HU06: Consultar la información detallada de coleccionista.
* HU07: Crear álbum
* HU09: Comentar un álbum.

Por eso se ha diseñado la siguiente estrategia de pruebas:

## Objetivo:
En esta Estrategia de Pruebas se espera lograr lo siguiente:
1. En el aspecto Administrativo:
   - Expandir el repositorio con resultados de pruebas ejecutados que permita ayudar a nuevos miembros del equipo a integrarse.
   - Ampliar el conocimiento en el desarrollo de pruebas sobre aplicaciones Android.
   - Ejecutar pruebas de reconocimiento que permitan conocer un poco mas sobre la aplicacion desarrollada.
2. En el Aspecto Técnico de Pruebas:
   - Generacion de Scripts para pruebas automatizadas de Navegacion sobre la aplicacion movil.
   - Generacion de Scripts para pruebas automatizadas de verificacion de elementos de UI/UX.
   - Generacion de Scripts para pruebas automatizadas de E2E.
   - Realizar un analisis de Desempeño (Perfilamiento) de la aplicacion.
   - Realizar un analisis de accesibilidad de la aplicacion.
   - Realizar Pruebas de Reeconocimiento sobre la Aplicacion 

## Contexto de la estrategia
En este ultimo sprint de desarrollo se empezara a trabajar mas de forma automatizada, se dejaran de lado las pruebas manuales y en su lugar se ejecutaran pruebas de reconocimiento, estas seran de mucha utilidad para conocer el comportamiento y reaccion de la aplicacion usando un Monkey Tester con 1000 eventos aleatorios; a su vez con el Ripper se espera tener una exploracion mas sistematica de la aplicacion que nos de mas informacion de su estructura y comportamiento.

En este Sprint continuamos con los trabajo de Perfilamiento, en donde mediremos las mejoras en Consumo de Memoria, Uso de CPU, Consumo de Bateria y Uso de Red de nuestra aplicacion antes y despues de aplicacion de Micro-optimizaciones, estas pruebas seran ejecutas en los mismos 3 dispositivos que el sprint pasado.

Por ultimo agregaremos las pruebas de Accesibilidad, estas seran ejecutadas con la aplicacion accesibility scanner de Google, y obtendremos datos antes y despues de aplicar cambios de accesibilidad para poder tener punto de comparacion en las mejoras realizadas por el equipo de desarrollo en temas de accesibilidad. 

## Duración de las pruebas:
Las diferentes pruebas trazadas serán ejecutadas durante un periodo de dos (2) semanas de manera consecutiva con una asignación de 2.75 horas hombre por semana. Esto da un total de 22 horas totales al sprint, esto constituye un 34% de la dedicacion del sprint.
La distribución de las actividades de pruebas y las estrategias de pruebas se muestran de manera resumida a continuación:

| Semana | Actividad | Recursos | Horas Totales |
|--------|-----------|----------|---------------|
| 7 | Diseño de Pruebas Automatizadas | 2 Ingeniero de SW | 8 horas |
| 8 | Diseño de Pruebas Automatizadas | 2 Ingeniero de SW | 8 horas |
| 8 | Pruebas de Reconocimiento y Accesibilidad | 1 Ingenieros de SW | 4 horas |

## TNT (Técnicas, Niveles y Tipos) de Pruebas:
| Nivel | Tipo| Técnicas| Objetivo |
|-------|-----|---------|----------|
| Sistema | Reconocimiento / Caja Negras / Positiva  | Automatizada | Estas pruebas incluye la ejecuciond e monkey con 1000 pasos aleatorios y la ejecucion deL Ripper de Google Firebase |
| Sistema | Accesibilidad / Caja Negras / Positiva  | Manual | Estas pruebas de accesibilidad se ejecutaran con la aplicacion Accesibility Scanner de Google y deberan ser ejecutadas manualmente y tomar reportes para su analisis.|
| Sistema | Unitarias / Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona segun el diseño UX/IX esperado. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |
| Sistema | Unitarias / Caja Negras / Negativas | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona segun el diseño UX/IX esperado. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint, validando la capacidad de la aplicacion de manejar escenarios de error o de informacion faltante.  |
| Sistema | Extremo a Extremo/ Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona de Extremo a Extremo. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |
| Sistema | Extremo a Extremo/ Caja Negras / Negativas | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona de Extremo a Extremo. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint, validando la capacidad de la aplicacion de manejar escenarios de error o de informacion faltante. |

## Distribucion de Esfuerzos:
En esta Estrategia de Pruebas se espera lograr los objetivos propuestos, por lo que se distribuirán los esfuerzos de la siguiente forma:

- Pruebas de Reconocimiento y Accesibilidad (4 horas)
   - Recursos Humanos para Diseño: 1 Ingeniero de SW.
      - Dedicación Horas/Persona: 4 horas/persona.

- Pruebas Automatizadas (18 horas)
   - Recursos Humanos para Diseño: 2 Ingenieros de SW.
      - Dedicación Horas/Persona: 8 horas/persona.
   - Recurso Humano para Ejecución: 2 Ingeniero de Software.
      - Dedicación Horas/Persona: 1 horas/persona.

## Analisis de Desempeño:
Durante este sprint se realizara un analisis de Desempeño (o Perfilamiento) de la aplicacion web, para esto realizaremos una misma secuencia de pasos (clicks e interacciones) sobre la aplicacion movil cargada en tres diferentes dispositivos fisicos, variando aspectos de Memoria, Gama, Capacidad de Bateria y Procesadores; esto con el fin de determinar el desempeño presentado por la aplicacion.

Luego el equipo de desarrollo realizara una serie de Micro-optimizaciones, sobre las cuales se ejecutan las misma secuencia de pasos (clicks e interacciones) con los mismos 3 dispositivos moviles y para luego pasar a comparar los desempeños tanto entre dispositivos, como entre versiones (con o sin micro-optimizaciones).

Al final se obtendran unas concluciones en el mismo reporte.

### Resultados de Analisis de Desempeño:
Se puede encontrar el reporte en la siguiente wiki:
* [Perfilamiento de la Aplicacion](Perfilamiento_S3)