# Diccionario de datos de Iris

La función [load_iris](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html) incluye las mediciones de 150 flores. Hay 50 ejemplares de cada especie. Cambiamos los nombres de las columnas para mantener la convención del notebook revisado en clase.

| Variable | Tipo y unidad | Valores observados | Uso en el proyecto |
| --- | --- | --- | --- |
| `Sepal.Length` | Continua, cm | 4,3–7,9 | Entrada en A y C. |
| `Sepal.Width` | Continua, cm | 2,0–4,4 | Ancho registrado, reservado como respuesta. |
| `Petal.Length` | Continua, cm | 1,0–6,9 | Revisión de la ficha original. |
| `Petal.Width` | Continua, cm | 0,1–2,5 | Revisión de la ficha original. |
| `Species` | Categórica nominal | setosa, versicolor y virginica | Entrada en B y C. Debe conocerse al estimar el ancho. |

## Transformaciones

En la celda 5 recuperamos las etiquetas de `iris.target_names`. Para interpretar la relación entre largo y ancho, agrupamos las flores por especie. La matriz de Pearson utiliza solo las cuatro medidas.

En la celda 21 creamos dos indicadores binarios a partir de la especie.

| Especie | especie_versicolor | especie_virginica |
| --- | ---: | ---: |
| setosa | 0 | 0 |
| versicolor | 1 | 0 |
| virginica | 0 | 1 |

| Alternativa | Matriz | Tamaño | Información disponible |
|---|---|---|---|
| A | `X_largo` | 150 × 1 | Largo |
| B | `X_especie` | 150 × 2 | Dos indicadores de especie |
| C | `X_completo` | 150 × 3 | Largo y dos indicadores de especie |

La respuesta `y` conserva las 150 mediciones del ancho en centímetros. La celda 21 comprueba que las tres matrices estén alineadas con la respuesta y que ninguna incluya el ancho.

Si falta la especie, solo puede utilizarse A. Dos ceros identifican a *setosa*, de modo que usarlos para una especie desconocida introduciría un dato falso.
