# Verificación de la ejecución de referencia

La ejecución local de referencia se realizó en Jupyter con Python 3.13.15. El notebook final conserva las salidas de sus 12 celdas de código y las cuatro figuras. La celda 3 registra las versiones de esa ejecución (Python 3.13.18, pandas 2.2.3, scikit-learn 1.6.1 y SciPy 1.16.3). Las otras 12 celdas son de texto.

## Resultados que permiten contrastar otra ejecución

| Comprobación | Resultado observado |
| --- | --- |
| Dimensiones de Iris | 150 filas y 5 columnas, con 50 flores por especie. |
| Calidad de los registros | 0 faltantes y 0 mediciones menores o iguales a cero. Coincidencia completa en los índices 101 y 142. |
| Ancho medio por especie | 3,428 cm en setosa, 2,770 cm en versicolor y 2,974 cm en virginica. |
| Pearson global y por especie | −0,118 global. Por especie, 0,743, 0,526 y 0,457 en el orden anterior. |
| Largo de 5,0 cm | 8 setosa y 2 versicolor. Anchos de 3,0 a 3,6 cm y de 2,0 a 2,3 cm, respectivamente. |
| Sensibilidad | Sin la segunda coincidencia, la correlación de virginica pasa de 0,457 a 0,446. |
| Entradas y respuesta | A (largo) tiene 150 × 1, B (especie) tiene 150 × 2 y C (ambos) tiene 150 × 3. El ancho queda reservado en un vector de 150 valores. |

## Archivos que genera el notebook

- [Tabla por especie](../resultados/resumen_especies.csv) y [diagrama de caja](../resultados/ancho_por_especie.png).
- [Coeficientes y valores p](../resultados/correlaciones.csv) y [gráficos de dispersión](../resultados/dispersion_sepalos.png).
- [Ejemplo de 5,0 cm](../resultados/largo_5cm.csv) y [revisión de la coincidencia](../resultados/sensibilidad.csv).
- [Figura C1 del informe](../resultados/ancho_largo_5cm.png). Deben verse diez puntos, con dos pares de *setosa* en 3,4 y 3,5 cm.
- [Diagrama del proceso KDD](../resultados/flujo_kdd.png).

Los CSV conservan el punto decimal y una precisión mayor que las cifras redondeadas del informe. Distintas versiones de Matplotlib pueden cambiar el aspecto de los gráficos. Para comparar dos ejecuciones conviene revisar los valores de las tablas.
