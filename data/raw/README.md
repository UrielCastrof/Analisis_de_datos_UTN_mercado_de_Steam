Acceso a la base de datos sin limpieza; Steam_games_dataset.csv

https://drive.google.com/file/d/1k39CbKinNh_uqHRDt2EGHNOxD2U3-D8c/view?usp=sharing

# Datos originales (sin limpiar)

## Steam Games Dataset

- **Archivo:** `Steam_games_dataset.csv` (`games.csv` en Kaggle), unos 500 MB: 156.468 juegos y 46 columnas.
- **Fuente original:** [Steam Games Dataset, FronkonGames (Kaggle)](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset)
- No se sube al repositorio porque supera el límite de tamaño de GitHub.
- Es la entrada del notebook de limpieza: [`notebooks/limpieza/games.ipynb`](../../notebooks/limpieza/games.ipynb).

## Índice Big Mac

- **Archivo:** [`big-mac-full-index.csv`](big-mac-full-index.csv) (incluido en esta carpeta).
- **Fuente:** [The Big Mac index, The Economist (GitHub)](https://github.com/TheEconomist/big-mac-data)
- **Uso:** se toma el PBI per cápita (columna `GDP_bigmac`) de la medición más reciente (julio de 2026) para calcular cuántas horas de ingreso cuesta un juego AAA en cada país. Lo usan el notebook de análisis y el dashboard de Power BI.

## Citas

- FronkonGames. (2026). *Steam Games Dataset* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/fronkongames/steam-games-dataset
- The Economist. (2026). *The Big Mac index* [Conjunto de datos]. GitHub. https://github.com/TheEconomist/big-mac-data
