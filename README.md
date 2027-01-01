# Videojuegos en Steam: qué tiene éxito y cuánto cuesta según el país

Este proyecto analiza **156.468 juegos de Steam** para identificar qué características (género, precio, idioma y ofertas) se asocian con el éxito comercial, y compara cuánto esfuerzo representa comprar un juego en distintos países según su poder adquisitivo.

La limpieza y el análisis exploratorio se realizaron en Python (Google Colab, pandas, NumPy, Matplotlib y Seaborn), y los resultados se presentan en un dashboard de tres páginas en Power BI. Todos los indicadores del dashboard se validaron contra los cálculos en Python.

Trabajo Final Integrador del curso **Herramientas básicas para el Análisis de Datos** · Centro de e-Learning UTN BA.

**Autor:** Franco Uriel Castro · **Cohorte:** 186376

---

## Objetivo del proyecto

- Identificar qué **géneros** tienen más chances de éxito y cuáles están saturados.
- Analizar la relación entre **precio** y éxito.
- Medir el **crecimiento de la oferta** de juegos en Steam.
- Evaluar si **traducir** un juego se asocia con más éxito.
- Comparar el **esfuerzo de compra** de un juego AAA entre países y evaluar la conveniencia de precios regionales o moneda local.
- Construir un dashboard en Power BI con KPIs, filtros y conclusiones.

---

## Preguntas de investigación

**Pregunta principal:** ¿Qué tipo de juego, precio, idioma y estrategia de ofertas tienen más chances de éxito en Steam, y qué tan accesible es el precio de un juego según el poder adquisitivo de cada país?

**Subpregunta (KPI 1):** ¿Qué género tiene la mayor tasa de éxito en relación con la cantidad de juegos que compiten en él?

**Preguntas específicas:**

1. ¿Qué géneros tienen más éxito y cuáles están saturados?
2. ¿Qué franja de precio tiene más éxito?
3. ¿Cómo creció la oferta de juegos y qué tan saturado está el mercado?
4. ¿Traducir un juego se asocia con más éxito? ¿A qué idiomas conviene?
5. ¿Cuántas horas de ingreso cuesta un juego AAA en cada país?
6. ¿Qué descuento haría falta para que el esfuerzo de compra sea igual al de Estados Unidos?

---

## Dataset utilizado

- **Fuente:** [Steam Games Dataset](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) (FronkonGames, Kaggle).
- **Archivo original:** `games.csv` (unos 500 MB). Por su tamaño no se sube al repositorio: se puede descargar de Kaggle o desde el enlace de [`data/raw`](data/raw/README.md).
- **Fecha de captura:** 20 de diciembre de 2026 (última actualización registrada en el dataset).
- **Registros:** 156.468 juegos, sin duplicados.
- **Columnas:** 46 en el archivo original; 48 en el archivo limpio (`steam_juegos_limpio.csv`).

### Variables principales del archivo limpio

| Variable | Descripción |
|---|---|
| `fecha_lanzamiento`, `anio` | Fecha y año de lanzamiento |
| `precio_lista` | Precio sin descuento (USD) |
| `franja_precio` | Gratis, Hasta 4,99, 5 a 9,99, 10 a 19,99, 20 a 39,99, 40 o más |
| `duenos_min`, `duenos_max`, `duenos_medio` | Dueños estimados (rango convertido a números) |
| `exito` | Verdadero si el juego tiene 100.000 dueños estimados o más |
| `segmento` | Free to Play, Indie, AAA (40 USD o más) y AA / otros pagos |
| `Genres`, `Tags` | Géneros y etiquetas de la comunidad |
| `idioma_es`, `idioma_pt_br`, … | Verdadero si el juego está traducido a cada idioma clave |
| `en_oferta`, `descuento_pct` | Si el juego estaba en oferta y con qué descuento |
| `resenas`, `pct_positivas`, `sin_resenas` | Reseñas totales, % positivas y juegos sin reseñas |
| `base_madura` | Verdadero para juegos lanzados hasta 2024 |
| `usa_ia` | Si el juego declara uso de IA generativa |

### Referencia externa: índice Big Mac

Steam no publica precios ni ventas por país, así que la parte de poder adquisitivo necesita un dato de ingreso. Se usa el **PBI per cápita** (columna `GDP_bigmac`, medición de julio de 2026) del [índice Big Mac de The Economist](https://github.com/TheEconomist/big-mac-data), incluido en [`data/raw/big-mac-full-index.csv`](data/raw/big-mac-full-index.csv), porque:

- es una fuente reconocida y abierta, publicada desde 1986, cuyos datos de PBI parten del FMI;
- está pensada para comparar poder adquisitivo con un mismo producto en todos los países, igual que un juego de Steam;
- alcanza con un solo archivo, sin sumar varias fuentes.

El precio del juego sale siempre de Steam: un **AAA de referencia de 59,99 USD** (mediana de los juegos AAA exitosos). El notebook compara los 52 países con dato de PBI; el dashboard de Power BI se enfoca en 14 (Estados Unidos, Europa, Asia y los principales mercados de América Latina).

---

## Metodología

### Limpieza de datos ([`notebooks/limpieza/games.ipynb`](notebooks/limpieza/games.ipynb))

Entrada: `games.csv` (156.468 × 46). Salida: un único archivo limpio, `steam_juegos_limpio.csv` (156.468 × 48). No se elimina ninguna fila: los casos problemáticos se marcan con columnas verdadero/falso.

- **Columnas innecesarias:** se quitan 13 columnas de texto libre, enlaces y contacto (`About the game`, `Screenshots`, `Movies`, `Website`, etc.).
- **Duplicados:** `drop_duplicates(subset='AppID')` → 0 duplicados.
- **Fechas como texto** ("Aug 1, 2023") → `pd.to_datetime()`; se marca `no_lanzado` para fechas posteriores a la captura (1 juego).
- **Dueños como rango de texto** ("20000 - 50000") → tres columnas numéricas.
- **Idiomas como lista escrita en texto** → `n_idiomas` y una columna verdadero/falso por idioma clave.
- **`Discount` inconsistente con `Discount percent`** (6.080 de 32.649 juegos) → se elimina `Discount`.
- **`Price` con el descuento aplicado** → `precio_lista` con el precio sin descuento y franjas con `pd.cut()`.
- **Precios atípicos** (hasta 999,99 USD) → método IQR sobre el logaritmo del precio; se marcan los 9 juegos de más de 200 USD (bromas y software).
- **Nulos:** las columnas de texto pasan a texto vacío; las de precio actualizado (79 % nulas) se dejan nulas para no inventar datos.
- **Juegos sin reseñas** (46,8 %) → se marcan y se define la base madura.
- **`Uses AI` con valores mezclados** → `usa_ia` (verdadero / falso / vacío).

### Definiciones

| Concepto | Definición |
|---|---|
| Éxito | 100.000 dueños estimados o más (límite inferior del rango) |
| Tasa de éxito | % de juegos de un grupo que alcanzan el éxito |
| Base madura | Juegos lanzados hasta 2024 (97.448). Los de 2025 y 2026 todavía no acumularon dueños ni reseñas |
| Horas de ingreso para un AAA | 59,99 USD / (PBI per cápita / 2.080 horas de trabajo al año) |
| Precio equivalente | Precio AAA × (PBI del país / PBI de Estados Unidos) |
| Descuento necesario | 1 − (PBI del país / PBI de Estados Unidos) |

---

## Herramientas utilizadas

- **Python** (pandas, NumPy, Matplotlib, Seaborn) en **Google Colab**: limpieza, exploración, gráficos y validación.
- **Power BI Desktop**: Power Query, modelo de datos, medidas DAX y dashboard.
- **GitHub**: organización, documentación y publicación del proyecto.

---

## Análisis exploratorio en Python ([`notebooks/analisis/analisis_steam_graficos.ipynb`](notebooks/analisis/analisis_steam_graficos.ipynb))

**Gráfico 1. Géneros: competencia frente a tasa de éxito (KPI 1).** Massively Multiplayer tiene la mayor tasa de éxito (21,4 %); Indie y Casual son los más saturados.

![Géneros](notebooks/analisis/graficos/g1_generos.png)

**Gráfico 2. Precio frente a éxito.** La franja de 20 a 39,99 USD tiene la mayor tasa de éxito (25,5 %); la de hasta 4,99 USD, la menor (7,2 %).

![Precio](notebooks/analisis/graficos/g2_precio_exito.png)

**Gráfico 3. Crecimiento de la oferta.** Se pasó de 1.524 juegos en 2014 a 19.961 en 2024 (×13); en 2025 y 2026 casi ningún juego tiene reseñas todavía.

![Oferta anual](notebooks/analisis/graficos/g3_oferta_anual.png)

**Gráfico 4. Idiomas (KPI 2).** Con traducción al español, la tasa de éxito pasa de 5,3 % a 20,2 %; en los 8 idiomas, entre 2 y 4 veces más.

![Idiomas](notebooks/analisis/graficos/g4_idiomas.png)

**Gráfico 5. Horas de ingreso para comprar un AAA (KPI 3).** Compara los 52 países del índice: 1,4 h en Estados Unidos, 9,8 h en Argentina y 45,7 h en Pakistán.

![Horas AAA](notebooks/analisis/graficos/g5_horas_aaa.png)

*Fuente de las figuras: elaboración propia con datos de FronkonGames (2026); la figura 5 también con datos de The Economist (2026).*

---

## Modelo de datos (Power BI)

Power BI carga **dos archivos**: `steam_juegos_limpio.csv` ([`data/processed`](data/processed/README.md)) y `big-mac-full-index.csv` ([`data/raw`](data/raw/big-mac-full-index.csv)). El resto de las tablas se arma en Power Query:

- `juegos`: los 156.468 juegos del archivo limpio, con una columna `orden_franja` para ordenar las franjas de precio.
- `generos`: una fila por juego y género (columna `Genres` dividida por comas; juegos hasta 2024).
- `idiomas`: una fila por juego e idioma (columnas `idioma_*` con *Anular dinamización*).
- `paises`: los 14 países de referencia, filtrados de la medición más reciente del índice Big Mac.

**Relaciones:** `generos` → `juegos` (varios a uno, filtro en una sola dirección), para saber si cada juego de un género fue exitoso. `idiomas` y `paises` funcionan como tablas independientes.

**Medidas principales:** tasa de éxito, % sin reseñas, tasa de éxito por género, género con más éxito, tasa de éxito por idioma, éxito con y sin español, precio AAA de referencia, descuento promedio en ofertas y horas de ingreso para Argentina y Estados Unidos.

**Columnas calculadas en `paises`:** horas de ingreso para un AAA, % del ingreso mensual, precio equivalente, descuento necesario, % del catálogo accesible y color de cada barra.

---

## Dashboard

El dashboard ([`dashboard/dashboard.pbix`](dashboard/dashboard.pbix)) tiene **tres páginas, seis gráficos, ocho tarjetas de KPIs y segmentaciones** por año, segmento, franja de precio y oferta. Los gráficos se armaron en Power BI a partir de los mismos datos que el notebook, para poder filtrarlos de forma interactiva.

**Página 1 · Qué juego y a qué precio**
- Tarjetas: género con mayor tasa de éxito, su tasa y la tasa general.
- Géneros: competencia frente a tasa de éxito (dispersión, escala logarítmica).
- Tasa de éxito por franja de precio (columnas).

![Página 1](dashboard/pagina1.png)

**Página 2 · Mercado e idiomas**
- Tarjetas: éxito con y sin traducción al español.
- Juegos publicados por año y % sin reseñas (columnas y línea).
- Éxito con y sin traducción por idioma (barras agrupadas).

![Página 2](dashboard/pagina2.png)

**Página 3 · Precio por país**
- Tarjetas: horas de ingreso para un AAA en Estados Unidos y en Argentina, y precio de referencia.
- Horas de ingreso para comprar un AAA por país (barras).
- Descuento necesario por país frente al descuento promedio de las ofertas de Steam (barras con línea de referencia).

![Página 3](dashboard/pagina3.png)

---

## KPIs

| KPI | Valor | Decisión que orienta |
|---|---|---|
| 1. Género con mayor tasa de éxito | Massively Multiplayer: 21,4 % (general: 8,8 %) | Qué tipo de juego desarrollar |
| 2. Éxito con traducción al español | 20,2 % con español frente a 5,3 % sin español | Si conviene localizar para América Latina y España |
| 3. Horas de ingreso para comprar un AAA | 1,4 h en EE. UU. frente a 9,8 h en Argentina | Si conviene precio regional o moneda local |

Se usa la **tasa** de éxito y no el total de dueños, para comparar grupos de distinto tamaño de forma justa.

---

## Resultados principales

| Indicador | Valor |
|---|---|
| Juegos analizados | 156.468 |
| Juegos en la base madura (hasta 2024) | 97.448 |
| Tasa de éxito general | 8,8 % |
| Juegos sin reseñas | 46,8 % |
| Franja de precio con más éxito | 20 a 39,99 USD (25,5 %) |
| Descuento promedio de las ofertas | 61,5 % |
| Argentina: precio equivalente de un AAA | 8,51 USD |
| Argentina: descuento necesario | 85,8 % |
| Argentina: catálogo pago accesible con el mismo esfuerzo | 76,8 % |

- **Tipo de juego:** los géneros multijugador, RPG y estrategia superan la tasa general; Indie (65.141 juegos) y Casual (40.029) tienen mucha competencia y menos éxito.
- **Precio:** lo más barato no es lo que más vende; la franja de 20 a 39,99 USD tiene 3,5 veces más éxito que la de hasta 4,99 USD.
- **Idioma:** solo el 23,5 % de los juegos está en español, y los traducidos tienen entre 2 y 4 veces más éxito.
- **Precio por país:** un AAA cuesta unas 7 veces más esfuerzo en Argentina que en Estados Unidos. Ni las ofertas cierran la brecha: haría falta un 85,8 % de descuento y las ofertas promedian 61,5 %.
- **Competencia:** la oferta crece cada año, así que diferenciarse pesa cada vez más.

---

## Validación

Cada indicador del dashboard se comparó con el mismo cálculo en Python sobre `steam_juegos_limpio.csv`.

| Indicador | Power BI | Python |
|---|---|---|
| Tasa de éxito general (base madura) | 8,81 % | 8,81 % |
| Género con mayor tasa de éxito | Massively Multiplayer, 21,42 % | Massively Multiplayer, 21,42 % |
| Tasa de éxito, franja 20 a 39,99 USD | 25,5 % | 25,51 % |
| % de juegos sin reseñas | 46,83 % | 46,83 % |
| Éxito con / sin traducción al español | 20,24 % / 5,29 % | 20,24 % / 5,29 % |
| Precio AAA de referencia | 59,99 USD | 59,99 USD |
| Horas de ingreso para un AAA: EE. UU. / Argentina | 1,39 / 9,78 | 1,39 / 9,78 |
| Descuento promedio en ofertas | 61,49 % | 61,49 % |
| Argentina: precio equivalente / descuento necesario / catálogo accesible | 8,51 / 85,82 % / 76,82 % | 8,51 / 85,82 % / 76,82 % |

---

## Limitaciones

- **Dueños estimados, no ventas:** Steam no publica ventas; los dueños vienen en rangos amplios y se usa el límite inferior.
- **Asociación, no causa:** que los juegos traducidos o en oferta tengan más éxito no prueba que traducir o rebajar cause el éxito; los juegos grandes hacen ambas cosas más seguido.
- **PBI per cápita, no salario:** las horas de ingreso aproximan el poder adquisitivo promedio, no el salario real de los jugadores.
- **Sin precios por país:** se compara un precio único en dólares; no se usan los precios regionales reales de cada juego.
- **Juegos recientes:** los lanzamientos de 2025 y 2026 quedan fuera del análisis de éxito porque todavía no tienen datos suficientes.

---

## Estructura del proyecto

```
├── README.md
├── data/
│   ├── raw/
│   │   ├── README.md                   (enlace al dataset original sin limpiar)
│   │   └── big-mac-full-index.csv      (índice Big Mac, The Economist)
│   └── processed/
│       ├── README.md                   (enlace alternativo al dataset limpio)
│       └── steam_juegos_limpio.zip     (CSV limpio comprimido, 156.468 × 48)
├── notebooks/
│   ├── limpieza/
│   │   ├── README.md
│   │   └── games.ipynb                 (limpieza de datos)
│   └── analisis/
│       ├── analisis_steam_graficos.ipynb   (análisis exploratorio y KPIs)
│       └── graficos/                   (g1 a g5, gráficos de Python en PNG)
└── dashboard/
    ├── README.md
    ├── dashboard.pbix                  (dashboard de Power BI)
    └── pagina1.png · pagina2.png · pagina3.png   (capturas)
```

## Archivos principales

- [Notebook de limpieza](notebooks/limpieza/games.ipynb)
- [Notebook de análisis y gráficos](notebooks/analisis/analisis_steam_graficos.ipynb)
- [Dashboard de Power BI](dashboard/dashboard.pbix)
- [Dataset limpio (comprimido)](data/processed/steam_juegos_limpio.zip)
- [Índice Big Mac](data/raw/big-mac-full-index.csv)
- [Dataset original (Kaggle)](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset)

## Cómo reproducir

1. Descargar `games.csv` de [Kaggle](https://www.kaggle.com/datasets/fronkongames/steam-games-dataset) y subirlo a `MyDrive/Steam Games Dataset/` en Google Drive, junto con `big-mac-full-index.csv`.
2. Abrir [`notebooks/limpieza/games.ipynb`](notebooks/limpieza/games.ipynb) en Google Colab y ejecutar todo → genera `steam_juegos_limpio.csv`.
3. Abrir [`notebooks/analisis/analisis_steam_graficos.ipynb`](notebooks/analisis/analisis_steam_graficos.ipynb) y ejecutar todo → genera los gráficos.
4. Abrir [`dashboard/dashboard.pbix`](dashboard/dashboard.pbix) y, si cambió la ubicación de los archivos, actualizar la ruta en **Transform data > Data source settings > Change Source**.

---

## Referencias

- FronkonGames. (2026). *Steam Games Dataset* [Conjunto de datos]. Kaggle. https://www.kaggle.com/datasets/fronkongames/steam-games-dataset
- The Economist. (2026). *The Big Mac index* [Conjunto de datos]. GitHub. https://github.com/TheEconomist/big-mac-data
- Hunter, J. D. (2007). Matplotlib: A 2D graphics environment. *Computing in Science & Engineering, 9*(3), 90–95. https://doi.org/10.1109/MCSE.2007.55
- Waskom, M. L. (2021). seaborn: Statistical data visualization. *Journal of Open Source Software, 6*(60), 3021. https://doi.org/10.21105/joss.03021

---

## Autoría

© 2026 · Proyecto realizado por Franco Uriel Castro · Curso Herramientas básicas para el Análisis de Datos, Centro de e-Learning UTN BA.
Fuentes de los datos: FronkonGames (Steam Games Dataset) y The Economist (The Big Mac index).
