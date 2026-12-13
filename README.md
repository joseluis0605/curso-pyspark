# Curso de PySpark

> 🚀 Proyecto personal · Curso de **Apache Spark con Python** que estoy haciendo por mi cuenta

Repositorio con el código del curso: desde crear una sesión de Spark hasta optimizar *joins* y construir un pipeline ETL completo.

## 📚 Contenido

| # | Archivo | Tema |
|---|---|---|
| 01 | [`01_crear_sesion.py`](01_crear_sesion.py) | Crear una `SparkSession` en local y un primer DataFrame |
| 02 | [`02_lectura_+_transformaciones.ipynb`](02_lectura_+_transformaciones.ipynb) | Lectura de CSV y primeras transformaciones |
| 03 | [`03_parquet+particiones.ipynb`](03_parquet+particiones.ipynb) | Escritura en **Parquet** particionado por año y mes |
| 04 | [`04_RDD_Dataframe.ipynb`](04_RDD_Dataframe.ipynb) | Comparativa del mismo código con **RDD** y con **DataFrame** |
| 05 | [`05_transformacion_simples.ipynb`](05_transformacion_simples.ipynb) | Transformaciones simples: `select`, `filter`/`where`, agregaciones y *joins* |
| 06 | [`06_Transformaciones_Complejas.ipynb`](06_Transformaciones_Complejas.ipynb) | *Joins* avanzados: **Broadcast**, **Sort-Merge** y tratamiento del **Data Skew** |

## 🛠️ Ejercicios prácticos

| Ejercicio | Descripción |
|---|---|
| [`ej_practico_1/`](ej_practico_1) | `inferSchema` frente a schema explícito (con medición de tiempos), columnas derivadas con fechas, agregaciones por día de la semana y gestión de registros corruptos |
| [`ej_practico_2/`](ej_practico_2) | **Pipeline ETL** completo: extracción desde CSV, transformación y carga en Parquet particionado por país y por fecha |

**Tecnologías:** Python · PySpark (DataFrames, RDDs, Spark SQL) · Parquet

## ▶️ Ejecución

```bash
pip install pyspark jupyter
python 01_crear_sesion.py        # comprobar que Spark funciona
jupyter notebook                 # abrir los notebooks
```

---

## 🧾 Chuleta de Git

**Configuración inicial y conectar un repositorio**
```bash
git init                                   # inicia un repositorio en la carpeta actual
git remote add origin <url_repositorio>    # conecta con el repositorio remoto de GitHub
git branch -M main                         # renombra la rama actual a main
git clone <url_repositorio>                # o descarga un repositorio que ya existe
```

**Día a día**
```bash
git status                                 # ver qué archivos han cambiado
git add <fichero>                          # preparar un fichero (git add . para todos)
git commit -m "mensaje"                    # guardar los cambios con un mensaje
git push -u origin main                    # subir a GitHub (la 1ª vez; después basta con git push)
git pull                                   # traer los últimos cambios de GitHub
```

**Ramas y consultas**
```bash
git log --oneline                          # historial de commits resumido
git diff                                   # ver los cambios que aún no has añadido
git checkout -b <rama>                     # crear una rama nueva y cambiarte a ella
git switch main                            # volver a la rama main
git merge <rama>                           # unir una rama a la rama actual
```

**Deshacer**
```bash
git restore <fichero>                      # descartar cambios no guardados de un fichero
git restore --staged <fichero>             # quitar un fichero del git add
git commit --amend -m "nuevo mensaje"      # corregir el último commit (antes de hacer push)
```
