# Exploración del catálogo de Netflix

Análisis exploratorio en Python del [CSV incluido](netflix_titles.csv). Una primera pregunta reproducible es cómo se distribuyen sus títulos entre películas y series. Esta copia contiene **6.131 películas y 2.676 series**. Las cifras describen el archivo versionado y pueden diferir del catálogo actual.

## Reproducir el análisis

Con Python 3 y un entorno virtual activo, ejecuta desde la raíz:

```sh
python -m pip install jupyterlab pandas numpy matplotlib seaborn
python -m jupyterlab analisis_netflix.ipynb
```

Abre el [notebook principal](analisis_netflix.ipynb) y ejecuta sus celdas en orden. Conserva el CSV junto al notebook para que la ruta relativa funcione. El repositorio también contiene una [versión preliminar](netflix_data_analysis_previa.ipynb).

## Verificar el recuento

```python
import pandas as pd
catalogo = pd.read_csv("netflix_titles.csv")
print(catalogo["type"].value_counts())
```

La columna `date_added` representa la incorporación al catálogo y `release_year` el año de estreno. Esa distinción importa al interpretar tendencias.
