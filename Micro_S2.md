# Micro-optimizaciones del Sprint 2

### Micro-optimizaciones realiadas previamente (antes de realizar de revisar el tema)
Durante el Sprint 2 se agregaron dos caracteristicas que pueden ser consideradas micro-optimizacion, las cuales fueron agregadas durante el proceso de desarrollo y que lastimosamente su efecto no pudo ser medido en el perfilamiento de la aplicacion:
1. [Implementacion de Corrutinas](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/pull/52)
1. [Implementacion de CacheManager](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/pull/53)

### Listado de Micro-optimizaciones
1. Correciones de Lint
   1. Eliminacion de Recursos no utilizados.
   1. Correccion de deeclaracion que no cambian (val -vs- var).
   1. Optimizacion de Imports.
2. Reemplazo de ciclos 'for' por 'forEach' en NetworkServiceAdapter
3. Reduccion de creacion de variables en NetworkServiceAdapter

#### Correcciones de Androind Lint
| Antes | Despues |
|-------|---------|
| ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/d70766d4-a847-4681-b1f2-72d60d8da90b) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/cb029950-f4a8-440b-be1f-2c7cce780549) | 

### PR en donde fueron aplicadas las micro-optimizaciones
https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/pull/64