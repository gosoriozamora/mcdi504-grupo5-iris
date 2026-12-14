# Bitácora de decisiones de la Fase 1

Las decisiones se pueden verificar en el [notebook de F1](../F1_Definici%C3%B3n.ipynb). La numeración de las celdas incluye los bloques de texto, desde el título.

| Punto de partida | Decisión | Motivo y evidencia |
| --- | --- | --- |
| En Iris, la especie es la variable objetivo original. | Estimar el ancho del sépalo en centímetros. | La especie se conoce al completar la ficha. Cambia la variable objetivo y se justifica una regresión. Celdas 1–5. |
| Dos filas comparten todas sus medidas y la especie. | Mantener ambas en el análisis principal y repetir el cálculo con 149 filas. | Falta un identificador que pruebe una duplicación de la misma flor. Se mantiene el signo de las correlaciones. Celdas 7 y 19. |
| La correlación global es −0,118. | Revisar las relaciones por especie antes de descartar el largo. | Cada especie presenta una correlación positiva. Véanse la [figura 3](../resultados/dispersion_sepalos.png) y las celdas 12–15. |
| El conjunto de datos usa códigos numéricos para las especies. | Trabajar por grupos e introducir indicadores binarios. | Los códigos de especie son etiquetas nominales. Celdas 14 y 21. |
| Las cuatro medidas están disponibles en Iris. | Excluir las dimensiones del pétalo de las entradas y conservar el ancho en centímetros. | El caso solo ofrece largo y especie. El ancho medido será la referencia para calcular el error. Celdas 20–21. |
| Diez flores tienen un largo de sépalo de 5,0 cm. | Mostrar cada flor en un gráfico y separar los puntos que se superponen. | En *setosa* se repiten los anchos de 3,4 y 3,5 cm. [Figura C1](../resultados/ancho_largo_5cm.png), celda 17. |
| Comparar solo el largo con la combinación de ambas variables permite evaluar el aporte de la especie. | Incorporar una alternativa que use solo la especie para estudiar también el aporte del largo. | A usa largo, B usa especie y C combina ambas variables. Las tres matrices conservan el mismo orden de las 150 fichas. Celdas 20 y 21. |
| Las correlaciones describen la muestra. | Dejar el ajuste y la evaluación para una fase posterior, con las mismas particiones y el mismo método. | MAE(A) − MAE(C) medirá el aporte de la especie y MAE(B) − MAE(C) el del largo. Se revisarán los resultados por especie y en conjunto. Celda 24. |

[Informe en PDF](../MCDI504_S1_1_GRUPO5.pdf) · [Volver a F1](../README.md)
