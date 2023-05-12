# Perfilamiento Sprint 2

## Descripcion de la prueba de Perfilamiento
Para esta prueba de Perfilamiento y con la intencion de que poder tener datos y graficas comparables tanto entre si como entre diferentes sprints, se desea medir el usos de recursos y el desempeño general de la aplicacion siguiente la siguiente ruta de Navegacion:

```
Menu Principal -> Menu Usuario -> Catalogo de Artistas -> Vista detallada de Artista
```

Esta navegacion sera realizada en tres dispositivos fisicos utilizando la opcion: "Profile 'app' with complete data" que nos permitira obtener datos de Consumo de Memoria, Consumo de Energia y Uso de CPU.

### Dispositivos y Especificaciones

| ID | Dispositivo | Marca | Memoria RAM | Sistema Operativo | CPU | Bateria |
|----|-------------|-------|-------------|-------------------|-----|---------|
|  1 | RMX2001 | RealMe 6  | 4 GB | Android 11 | Octa-Core MediaTek Helio G90T | 4300 mAh |
|  2 | Galaxy S21 FE | Samsung | 6GB | Android 13 | Octa-core Exynos 2100 | 4500 mAh |
|  3 |  |  |  |  |  |  |

## Resultados Generales
En la siguiente tabla se puede apreciar el resultado de aplicar las micro-optimizaciones que se aplicaron en este Sprint:

| ID | Grafica General Antes | Grafica General Despues | 
|----|-----------------------|-------------------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/7c9012d4-1d3f-4d69-953a-4a15df36b562)![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/be377efe-92a0-4a8c-a8b5-266c7ff2dbac) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/503938fe-d2f0-4545-a32d-504ff91091b8) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/78e8bb80-2cc4-4061-9207-e88f0de8b53f) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/57f18693-e224-478a-a6d6-fac2d512ffdb)![2023-05-12_11h02_37](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/38ee3432-b448-4773-aa88-73a73cd0616a) |  |
| 3  |  |  |

## Resultados Especificos
En las siguiente secciones analizaremos a mas detalle los resultados obtenidos por categoria

### Consumo de Memoria

| ID | Cosumo Maximo - Antes | Cosumo Minimo - Antes | Cosumo Maximo - Despues | Cosumo Minimo - Despues | 
|----|-----------------------|-----------------------|-------------------------|-------------------------|
| 1  | 42.4 MB | 40.9 MB  | 46.8 MB | 37 MB |
| 2  | 41.9 MB | 40.1 MB |  |  |
| 3  |  |  |  |  |

#### Graficas de Consumo de Memoria:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/72951800-3df4-4da0-9be7-4fcf0b5a9192) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/0014901e-1b0f-42ec-94be-6a837daa9762) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9f12a715-fd5d-4626-a940-1b2f5df9a3c2) |  |
| 3  |  |  |

### Uso de CPU

| ID | Uso Maximo - Antes | Uso Minimo - Antes | Uso  Maximo - Despues | Uso Minimo - Despues | 
|----|--------------------|--------------------|-----------------------|----------------------|
| 1  | 21% | 3% | 25% | 5% |
| 2  | 15% | 1% |  |  |
| 3  |  |  |  |  |

#### Graficas de Uso de CPU:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/b8e1cfd8-179c-4778-9568-14e05b02fba4)  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9f3b7f6b-0461-4295-9a3a-88a20c870760) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/f4b46feb-8e3f-4d48-aa4e-e03f8a13600e) |  |
| 3  |  |  |

### Consumo de Energia

| ID | Cosumo Maximo - Antes | Cosumo Minimo - Antes | Cosumo Maximo - Despues | Cosumo Minimo - Despues | 
|----|-----------------------|-----------------------|-------------------------|-------------------------|
| 1  | Medium | Light | Light   | Light   |
| 2  | Light  | Light |  |  |
| 3  |  |  |  |  |

#### Graficas de Consumo de Energia:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/69c37af3-eb12-4479-946d-5f9b9d939d46) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/afb078cb-09db-45c3-9fce-6a670f5d21bf) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/f7bcda91-7b49-4fac-87c7-91401a750b6c) |  |
| 3  |  |  |

### Uso de Red

| ID | Cosumo Maximo Rx | Cosumo Minimo Rx | Cosumo Maximo Tx | Cosumo Minimo Tx | 
|----|------------------|------------------|------------------|------------------|
| 1 - Antes   | 745.1 B/s | 622.7 B/s | 754.7 B/s | 545.2 B/s |
| 1 - Despues | 0.6 KB/s | 0.7 KB/s | 0.6 KB/s | 0.8 KB/s |
| 2 - Antes  | 0.7 KB/s | 0.7 KB/s | 0.6 KB/s | 0.6 KB/s |
| 2 - Despues |  |  |  |  |
| 3 - Antes  |  |  |  |  |
| 3 - Despues |  |  |  |  |

#### Graficas de Uso de Red:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/6ef75af9-2374-4452-ba97-afa83f35cf47)  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/0d458b35-a018-4654-b738-85b815b60912) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/ad76901f-a39b-4f25-9895-89683e3bf76d) |  |
| 3  |  |  |

