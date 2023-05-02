# Estrategia de Pruebas Sprint 1

En este primer Sprint se trabajara en las siguientes Historias de Usuario: 

* HU01: Consultar catálogo de álbumes.
* HU03: Consultar el listado de artistas.

Por eso se ha diseñado la siguiente estrategia de pruebas:

## Objetivo:
En esta Estrategia de Pruebas se espera lograr lo siguiente:
1. En el aspecto Administrativo:
   - Un inventario de pruebas manuales sobre la aplicacion a desarrollar.
   - Repositorio con resultados de pruebas ejecutados que permita ayudar a nuevos miembros del equipo a integrarse.
   - Ampliar el conocimiento en el desarrollo de pruebas sobre aplicaciones android.
2. En el Aspecto Técnico de Pruebas:
   - Generacion de Scripts para pruebas automatizadas de Navegacion sobre la aplicacion movil.
   - Generacion de Scripts para pruebas automatizadas de verificacion de elementos de UI/UX.
   - Generacion de Scripts para pruebas automatizadas de E2E.

## Contexto de la estrategia
En este sprint el equipo de desarrollo empezara con las labores de desarrolla la aplicacion de Vinilos para el registro y consulta de informacion relevante para los coleccionistas y aficionados de la musica, es por esto que nuestro presupuesto de pruebas contempla algunos elemenos que no seran repetidos en la siguientes iteraciones como la preparacion de ambiente; queremos como equipo tener un buen equilibrio entre pruebas manuales (que seran añadidas a nuestro inventario de pruebas a manera de documentacion) y pruebas automatizadas (que sirvan no solo como elementos de verificacion durante este sprint, sino que sirvan para crear un inventario que pueda ser ejecutado antes de cada release como pruebas de regresion).

Como durante este sprint el equipo de desarrollo se comprometio a entregar dos historias de usuario completas se espera poder entregar scripts de automatizacion sobre dichas Historias de Usuario, creados en la Herramienta Espresso incluida en las herramientas que trae Android Studio.

## Duración de las pruebas:
Las diferentes pruebas trazadas serán ejecutadas durante un periodo de dos (2) semanas de manera consecutiva con una asignación de 2.25 horas hombre por semana. Esto da un total de 18 horas totales al sprint, esto constituye un 37.5% de la dedicacion del sprint.
La distribución de las actividades de pruebas y las estrategias de pruebas se muestran de manera resumida a continuación:

| Semana | Actividad | Recursos | Horas Totales |
|--------|-----------|----------|---------------|
| 3 | Preparacion de ambientes de trabajo. | 4 Ingenieros de SW. | 4 horas |
| 3 | Inicio de Pruebas Manuales | 1 Ingenieros de SW | 1 horas |
| 4 | Diseño de Pruebas Automatizadas | 1 Ingeniero de SW | 6 horas |
| 4 | Ejecución de Pruebas Automatizadas | 1 Ingeniero de SW | 2 horas |
| 4 | Diseño y ejecucióbn de pruebas manuales | 3 Ingenieros de SW | 6 horas |

## TNT (Técnicas, Niveles y Tipos) de Pruebas:

| Nivel | Tipo| Técnicas| Objetivo |
|-------|-----|---------|----------|
| Sistema | Funcional / Caja Negras / Positiva  | Manual | Estas pruebas generalmente desarrolladas por el desarrollador android se espera que sirvan como guia para el desarrollo de las pruebas automatizadas, que exprese el uso esperado de la aplicaciones. Se espera un reporte manual por prueba.  |
| Sistema | Unitarias / Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona segun el diseño UX/IX esperado. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |
| Sistema | Extremo a Extremo/ Caja Negras / Positiva  | Automatizada | Estas pruebas seran desarrolladas por un miembro del equipo cuya labor es aumentar el protocolo de pruebas y servir como verificador imparcial que la aplicacion funciona de Extremo a Extremo. Se esperan scripts de pruebas que sean repetibles y ejecutados en cada sprint. |

## Distribucion de Esfuerzos: 
En esta Estrategia de Pruebas se espera lograr los objetivos propuestos, por lo que se distribuirán los
esfuerzos de la siguiente forma:

- Pruebas Manuales (6 horas)
   - Recursos Humanos para Diseño: 3 Ingenieros de SW.
      - Dedicación Horas/Persona: 1 horas/persona.
   - Recurso Humano para Ejecución: 3 Ingeniero de Software.
      - Dedicación Horas/Persona: 1 horas/persona.

- Pruebas Automatizadas (8 horas)
   - Recursos Humanos para Diseño: 1 Ingenieros de SW.
      - Dedicación Horas/Persona: 6 horas/persona.
   - Recurso Humano para Ejecución: 1 Ingeniero de Software.
      - Dedicación Horas/Persona: 2 horas/persona.

- Otras actividades (4 horas):
   - Creacion de ambientes de trabajo.
      - Recursos Humanos: 4 Ingenieros de SW.
         - Dedicación Horas/Persona: 1 horas/persona.

