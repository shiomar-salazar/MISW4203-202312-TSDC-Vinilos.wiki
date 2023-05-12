# Estrategia de Pruebas Sprint 2
En este Segundo Sprint se trabaja en las siguientes Historias de Usuario:

* HU02: Consulta la información detallada de un álbum.
* HU04: Consultar la información detallada de un artista.
* HU05: Consultar listado de coleccionistas.

Por eso se ha diseñado la siguiente estrategia de pruebas:

## Objetivo:
En esta Estrategia de Pruebas se espera lograr lo siguiente:
1. En el aspecto Administrativo:
   - Aumentar el inventario de pruebas manuales sobre la aplicacion a desarrollar.
   - Expandir el repositorio con resultados de pruebas ejecutados que permita ayudar a nuevos miembros del equipo a integrarse.
   - Ampliar el conocimiento en el desarrollo de pruebas sobre aplicaciones Android.
2. En el Aspecto Técnico de Pruebas:
   - Generacion de Scripts para pruebas automatizadas de Navegacion sobre la aplicacion movil.
   - Generacion de Scripts para pruebas automatizadas de verificacion de elementos de UI/UX.
   - Generacion de Scripts para pruebas automatizadas de E2E.
   - Realizar un analisis de Desempeño (Perfilamiento) de la aplicacion.

## Contexto de la estrategia
En este sprint el equipo de desarrollo continuara desarrollando la aplicacion movil de Vinilos como ya se explico anteriormente, incluyendo vistas detallas de algunas informacicones antes desplegadas. Por eso deseamos continuar con el buen progreso alaccanzado hasta ahora aumentando el balance entre pruebas automatizadas y manuales hacia las primeras.

En la interacion pasada se presentaron retos para los cuales el equipo de pruebas tuvo que improvisar y entregar un catalogo de pruebas con mas elementos manuales que automatizados, por eso este sprint se tiene como espectativa correguir las deficiencias en pruebas automatizadas y encaminar mejor el inventario de pruebas con vistas al Sprint 3.

En este segundo sprint el equipo de dsarrollo entregara 3 historias de usuario, por eso se espera entregar scripts de automatizacion que permita validar estas nuevas Historias a Implementar utilizando Espresso que es la herramienta incluida en Android Studio.

## Duración de las pruebas:
Las diferentes pruebas trazadas serán ejecutadas durante un periodo de dos (2) semanas de manera consecutiva con una asignación de 2.75 horas hombre por semana. Esto da un total de 22 horas totales al sprint, esto constituye un 34% de la dedicacion del sprint.
La distribución de las actividades de pruebas y las estrategias de pruebas se muestran de manera resumida a continuación:

| Semana | Actividad | Recursos | Horas Totales |
|--------|-----------|----------|---------------|
| 5 | Pruebas Manuales de Desarrollo  | 3 Ingenieros de SW | 6 horas |
| 5 | Diseño de Pruebas Automatizadas | 1 Ingeniero de SW | 8 horas |
| 6 | Pruebas Manuales de Desarrollo  | 2 Ingenieros de SW | 2 horas |
| 6 | Diseño y ejecucióbn de pruebas manuales | 2 Ingenieros de SW | 6 horas |

## TNT (Técnicas, Niveles y Tipos) de Pruebas:
| Nivel | Tipo| Técnicas| Objetivo |
|-------|-----|---------|----------|
| Sistema | Funcional / Caja Negras / Positiva  | Manual | Estas pruebas generalmente desarrolladas por el desarrollador android se espera que sirvan como guia para el desarrollo de las pruebas automatizadas, que exprese el uso esperado de la aplicaciones. Se espera un reporte manual por prueba.  |
| Sistema | Unitarias / Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona segun el diseño UX/IX esperado. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |
| Sistema | Extremo a Extremo/ Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona de Extremo a Extremo. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |

## Distribucion de Esfuerzos:
En esta Estrategia de Pruebas se espera lograr los objetivos propuestos, por lo que se distribuirán los
esfuerzos de la siguiente forma:

- Pruebas Manuales (8 horas)
   - Recursos Humanos para Diseño: 4 Ingenieros de SW.
      - Dedicación Horas/Persona: 1 horas/persona.
   - Recurso Humano para Ejecución: 4 Ingeniero de Software.
      - Dedicación Horas/Persona: 1 horas/persona.

- Pruebas Automatizadas (14 horas)
   - Recursos Humanos para Diseño: 2 Ingenieros de SW.
      - Dedicación Horas/Persona: 6 horas/persona.
   - Recurso Humano para Ejecución: 2 Ingeniero de Software.
      - Dedicación Horas/Persona: 1 horas/persona.

## Analisis de Desempeño:
Durante este sprint se realizara un analisis de Desempeño (o Perfilamiento) de la aplicacion web, para esto realizaremos una misma secuencia de pasos (clicks e interacciones) sobre la aplicacion movil cargada en tres diferentes dispositivos fisicos, variando aspectos de Memoria, Gama, Capacidad de Bateria y Procesadores; esto con el fin de determinar el desempeño presentado por la aplicacion.

Luego el equipo de desarrollo realizara una serie de Micro-optimizaciones, sobre las cuales se ejecutan las misma secuencia de pasos (clicks e interacciones) con los mismos 3 dispositivos moviles y para luego pasar a comparar los desempeños tanto entre dispositivos, como entre versiones (con o sin micro-optimizaciones).

Al final se obtendran unas concluciones en el mismo reporte.

### Resultados de Analisis de Desempeño:
Se puede encontrar el reporte en la siguiente wiki:
* [Perfilamiento de la Aplicacion](Perfilamiento_S2)