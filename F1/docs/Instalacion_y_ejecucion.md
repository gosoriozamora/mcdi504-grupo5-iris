# Instalación y ejecución

[Fase 1](../) · [Documentación](README.md) · [Resultados](../resultados/)

## Google Colab

1. Abre [F1_Definición.ipynb en Colab](https://colab.research.google.com/github/gosoriozamora/mcdi504-grupo5-iris/blob/main/F1/F1_Definici%C3%B3n.ipynb). También puedes descargar el [notebook](../F1_Definici%C3%B3n.ipynb) y usar **Archivo → Subir notebook**.
2. Usa un entorno de Python 3 y selecciona **Entorno de ejecución → Ejecutar todas**. Las bibliotecas habituales de Colab bastan para ejecutar el análisis. La carga de Iris se realiza con `load_iris()`.
3. Comprueba las [salidas de referencia](Verificacion_reproduccion.md). Si quieres conservar los archivos recién generados, descárgalos desde el panel de archivos de Colab antes de cerrar la sesión.

## JupyterLab local en Windows

Usamos Python 3.13.15 y un kernel nuevo. Desde PowerShell, en la carpeta en la que quieras clonar el proyecto, ejecuta una vez lo siguiente.

```powershell
git clone https://github.com/gosoriozamora/mcdi504-grupo5-iris.git
Set-Location mcdi504-grupo5-iris\F1
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements.txt
.\.venv\Scripts\python.exe -m pip check
.\.venv\Scripts\python.exe -m ipykernel install --sys-prefix --name mcdi504-iris --display-name "Python (MCDI504 Iris)"
```

Si ya clonaste el proyecto, entra en la carpeta `F1` y omite las dos primeras líneas. Una vez preparado el entorno, inicia JupyterLab desde esa misma carpeta.

```powershell
.\.venv\Scripts\python.exe -m jupyterlab
```

Abre `F1_Definición.ipynb`, selecciona **Python (MCDI504 Iris)** y usa la opción de reiniciar el kernel y ejecutar todas las celdas. Al ejecutarse desde `F1/`, el notebook genera las salidas en [F1/resultados/](../resultados/) y reemplaza los archivos del mismo nombre. Las versiones de [requirements.txt](../requirements.txt) corresponden al entorno local de referencia.

## Datos y rutas

La base viene incorporada en [scikit-learn](https://scikit-learn.org/stable/modules/generated/sklearn.datasets.load_iris.html). El análisis es determinista. Se ejecuta sin archivos de entrada externos, semillas aleatorias, montajes de Drive ni credenciales. El notebook incluye los comentarios, el código y las salidas de referencia en el mismo archivo.
