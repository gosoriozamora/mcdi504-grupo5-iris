# Fase 1 · Definición y orientación de la situación

[Índice del proyecto](../) · [Informe en PDF](MCDI504_S1_1_GRUPO5.pdf) · [Notebook](F1_Definici%C3%B3n.ipynb) · [Abrir en Colab](https://colab.research.google.com/github/gosoriozamora/mcdi504-grupo5-iris/blob/main/F1/F1_Definici%C3%B3n.ipynb) · [Guía de ejecución](docs/Instalacion_y_ejecucion.md)

## Pregunta de investigación

¿En qué medida la especie y el largo del sépalo permiten predecir el ancho del sépalo de una flor Iris mediante aprendizaje supervisado?

Una ficha botánica tiene registrada la especie y el largo del sépalo. Queremos estudiar si esos antecedentes permiten estimar el ancho cuando falta esa medición. El caso es hipotético. En Iris disponemos de las 150 mediciones del ancho y, más adelante, podremos contrastarlas con las predicciones.

## Objetivo y alcance

Elegimos la regresión supervisada porque conocemos el ancho de las 150 flores y queremos estimar esa medida en centímetros. Preparamos tres alternativas para comparar en la fase de modelamiento.

| Alternativa | Información que se conoce | Columnas de entrada |
| --- | --- | ---: |
| A | Largo del sépalo | 1 |
| B | Especie | 2 indicadores |
| C | Largo y especie | 3 |

Comparar A con C permitirá medir el aporte de la especie. Comparar B con C permitirá medir el del largo. Para ambas comparaciones usaremos las mismas flores de prueba y calcularemos el error absoluto medio en centímetros.

## Aplicación de KDD

| Etapa KDD | Aplicación al caso | Evidencia |
| --- | --- | --- |
| Selección | Usar el largo y la especie como entradas. Reservar el ancho para la respuesta. | Celdas 1–5 y [diccionario](docs/Diccionario_de_datos.md). |
| Preprocesamiento | Revisar faltantes, medidas y coincidencias. Conservar los 150 registros. | Celdas 6–7 y [análisis de sensibilidad](resultados/sensibilidad.csv). |
| Transformación | Separar la respuesta y representar la especie mediante dos indicadores. | Celdas 20–21. |
| Minería de datos | En una fase posterior, ajustar las tres regresiones con las mismas particiones. | Plan de las celdas 22–24. |
| Interpretación | Medir el cambio del error absoluto medio en centímetros al agregar la especie (A frente a C) o el largo (B frente a C). | Sección VII del informe. |

## Qué cambió al revisar la muestra

La [correlación](resultados/correlaciones.csv) entre largo y ancho del sépalo es −0,118 en las 150 flores. Al separarlas por especie, el signo cambia. El coeficiente alcanza 0,743 en *setosa*, 0,526 en *versicolor* y 0,457 en *virginica*.

![Largo y ancho del sépalo en la muestra completa y dentro de cada especie](resultados/dispersion_sepalos.png)

En las [diez flores con un largo de 5,0 cm](resultados/largo_5cm.csv) observamos ocho *setosa* y dos *versicolor*. La [figura C1](resultados/ancho_largo_5cm.png) muestra los anchos individuales. Queda por medir si conocer la especie reduce el error de predicción.

## Material de la fase

- [Documentación técnica](docs/) y [bitácora de decisiones](docs/Bitacora.md).
- [Resultados](resultados/) y [verificación de la ejecución](docs/Verificacion_reproduccion.md).
- [Guía para Colab y JupyterLab](docs/Instalacion_y_ejecucion.md) y [dependencias locales](requirements.txt).

En Colab, selecciona **Entorno de ejecución → Ejecutar todas**. En JupyterLab, abre el notebook desde esta carpeta para que los archivos se guarden en `F1/resultados/`.
