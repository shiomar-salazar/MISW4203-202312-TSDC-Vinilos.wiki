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
|  3 | Galaxy S22 Ultra | Samsung  | 8GB | Android 13 | Octa-core Qualcomm SM8450 | 5000 mAh |

## Resultados Generales
En la siguiente tabla se puede apreciar el resultado de aplicar las micro-optimizaciones que se aplicaron en este Sprint:

| ID | Grafica General Antes | Grafica General Despues | 
|----|-----------------------|-------------------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/181b8f6c-53f9-4064-a562-df391246b524) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/802faf12-7c35-4bbb-bf09-6c3c98f38910) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/503938fe-d2f0-4545-a32d-504ff91091b8) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/78e8bb80-2cc4-4061-9207-e88f0de8b53f) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/51ce3bce-bab0-4823-9527-87cb43d20df1) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/c264c27b-6612-44e8-b5ee-2d8fdd13caa2) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/3efec6e8-7b3f-43d7-9229-c201759d134d) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/b841a704-b6cd-49e3-be8a-fb0c8fc13115) |
| 3  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/1e5bf427-b6ec-4bdd-8aa4-c7bfb3f00186) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/1554b87d-4281-4b76-b2a7-364863305e05) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/934e2f92-a3a4-4087-9667-a1b994264176) ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/11e782bf-589c-4631-ad2d-c6fc560a85a7) |

## Resultados Especificos
En las siguiente secciones analizaremos a mas detalle los resultados obtenidos por categoria

### Consumo de Memoria

| ID | Cosumo Maximo - Antes | Cosumo Minimo - Antes | Cosumo Maximo - Despues | Cosumo Minimo - Despues | 
|----|-----------------------|-----------------------|-------------------------|-------------------------|
| 1  | 50.8 MB | 38.5 MB | 46.8 MB | 37 MB |
| 2  | 58.9 MB | 52.2 MB | 51.5 MB | 48.7 MB |
| 3  | 39.2 MB | 38.5 MB | 38.4 MB | 38 MB |

#### Graficas de Consumo de Memoria:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/31f2a2d0-28ef-4ebd-acbe-c19d10b85434) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/0014901e-1b0f-42ec-94be-6a837daa9762) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/6e2b958f-dc94-4ec2-990b-87db0c0e35bb) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/937d72ca-5265-4dad-8bdf-6d1adb823725) |
| 3  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/e7000ae8-ad8f-403a-8325-5185b3333693) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/f1773380-3e40-41f0-b375-9038d82d070c) |

### Uso de CPU

| ID | Uso Maximo - Antes | Uso Minimo - Antes | Uso  Maximo - Despues | Uso Minimo - Despues | 
|----|--------------------|--------------------|-----------------------|----------------------|
| 1  | 21% | 3% | 25% | 5% |
| 2  | 8% | 1% | 10% | 1% |
| 3  | 8% | 2% | 9% | 2% |

#### Graficas de Uso de CPU:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/786f58e6-89b3-4bbf-879c-387a859e1a21) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9f3b7f6b-0461-4295-9a3a-88a20c870760) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/da55cc83-52f4-4ca6-8c1e-c9f990883b8e) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/18b04cb7-6dd9-4967-a3d1-ab04f17db985) |
| 3  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/4d4943d2-314b-466c-91c3-8b40de118cfa) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9988944d-31af-4c8a-b941-aa2be8b7a35a) |

### Consumo de Energia

| ID | Cosumo Maximo - Antes | Cosumo Minimo - Antes | Cosumo Maximo - Despues | Cosumo Minimo - Despues | 
|----|-----------------------|-----------------------|-------------------------|-------------------------|
| 1  | Medium| Light | Light | Light |
| 2  | Light | Light | Light | Light |
| 3  | Light | Light | Light | Light |

#### Graficas de Consumo de Energia:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/d1a37fcf-d8c3-48de-888f-1c5165a91d34) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/afb078cb-09db-45c3-9fce-6a670f5d21bf) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/7cd57edb-dc8b-4297-b705-c7acb1a8942c) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/3a6e4015-2556-4a2e-814a-42d2712ba1eb) |
| 3  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/9b9c1d93-21de-476a-b85b-e88fcedf5e0f) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/bc049ec1-47cd-4d98-8910-74f8a0ccb44b) |

### Uso de Red

| ID | Cosumo Maximo Rx | Cosumo Minimo Rx | Cosumo Maximo Tx | Cosumo Minimo Tx | 
|----|------------------|------------------|------------------|------------------|
| 1 - Antes   | 0.6 KB/s | 0.6 KB/s | 0.8 KB/s | 0.6 KB/s |
| 1 - Despues | 0.7 KB/s | 0.6 KB/s | 0.7 KB/s | 0.6 KB/s |
| 2 - Antes   | 0.7 KB/s | 0.6 KB/s | 0.7 KB/s | 0.7 KB/s |
| 2 - Despues | 0.6 KB/s | 0.6 KB/s | 0.8 KB/s | 0.5 KB/s |
| 3 - Antes   | 0.7 KB/s | 0.6 KB/s | 0.7 KB/s | 0.7 KB/s |
| 3 - Despues | 0.7 KB/s | 0.6 KB/s | 0.8 KB/s | 0.6 KB/s |

#### Graficas de Uso de Red:
| ID | Grafica Antes | Grafica Despues | 
|----|---------------|-----------------|
| 1  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/06b1051a-66d6-4944-ba23-a9b531264d75) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/0d458b35-a018-4654-b738-85b815b60912) |
| 2  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/a60e464a-89ea-4b8a-88ea-f888b0c019c3) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/8304d5c9-16d4-43d4-b472-339e780dce36) |
| 3  | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/973863af-1842-4e8f-a0bc-954f0ae89f85) | ![image](https://github.com/shiomar-salazar/MISW4203-202312-TSDC-Vinilos/assets/111320185/ca85a596-d228-4488-96ca-b2d36f60fb24) |

## Conclusiones
Despues de Realizar las pruebas de perfilamiento podemos concluir lo siguiente:
* Las micro-optimizaciones presentan mejores en algunos aspectos del desempeño, en nuestro caso mejoro el uso de la memoria y ligeramente el uso de energia, pero no se obtuvieron resultados concluyentes en uso CPU.
* La gama (o costo) del celular afecta enormemente las optimizaciones y experiencia de usuario aun cuando la aplicacion sea la misma (celulares de alta gama, hicieron llamados a garbage collector, cuando del de gama baja no).
* Entre la misma version (con o sin micro-optimizaciones) se puede notar como la fragmentacion de los sistemas Android puede ser un factor determinanate en el comportamiento de una App.
* Las capacidades de mejora de las micro-optimizaciones tienen una alta correlacion entre con la experiencia tecnica del equipo de desarrollo, este aspecto puede haber influido en que no se tuvieran resultados mas abruptos en este reporte.
* Se tuvieron optimizaciones que fueron medibles en este reporte (corrutinas y uso de caching) ya que las mismas fueron integradas a la par del proceso de desarrolo, este es otro punto que pudo haber afectado la falta de resultados ams extremos.