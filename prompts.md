# Bitácora de Ingeniería de Prompts – Proyecto Final (EV09)

- **Proyecto:** Análisis de la Siniestralidad Vial en Colombia y Medellín
- **Aprendiz:** Carlos Alfredo Santis Angel
- **Programa / Ficha:** Tecnología en Análisis y Desarrollo de Software (ADSO) – Ficha 3169901
- **Actividad:** GA1-220501094-01-AA1-EV09
- **Fecha:** 01 de diciembre de 2026
- **Asistentes de IA utilizados:** Google Gemini (Modelo Gemini 2.5 Pro / Flash)

## Apartado 1: Planteamiento y Subpreguntas Analíticas

### Prompt 1.1
- **Herramienta y Modelo:** Google Gemini (Gemini)
- **Técnicas de prompting aplicadas:** Rol, Contexto estructurado, Descomposición de problemas, Restricciones.
- **Objetivo del prompt:** Dividir la pregunta analítica general de la EV02 en subpreguntas operativas medibles con las variables reales disponibles en `data/processed/`.
- **Prompt completo y literal:**
  > "Actúa como un analista de datos senior. Tengo los datasets limpios de siniestralidad vial en Colombia (`lesiones_accidentes_transito.csv` y `sectores_criticos_siniestralidad_vial.csv`) preparados en la EV07. Divide mi pregunta analítica general sobre concentración territorial y temporal de accidentes en 4 subpreguntas específicas que puedan responderse directamente con mis columnas disponibles (fecha, día de la semana, departamento, municipio, cantidad de lesionados, fallecidos y GiZScore), sin inventar variables que no existan en el dataset."
- **Evidencia del resultado:** Sección de subpreguntas en `notebooks/analytical_report.ipynb` (Encabezado Momento 2) y Sección 3 de `reports/analytical_report.md`.
- **Verificación y ajustes:** Se contrastaron las 4 subpreguntas contra el esquema real de `data/processed/` para confirmar que ninguna dependiera de variables ausentes como tipo de vehículo u hora exacta del siniestro.

---

## Apartado 2: Diccionario de Datos

### Prompt 2.1
- **Herramienta y Modelo:** Google Gemini (Gemini)
- **Técnicas de prompting aplicadas:** Formato de salida (tabla Markdown), Contexto estructurado, Restricciones de esquema.
- **Objetivo del prompt:** Estructurar el diccionario técnico de variables combinando tipos de datos en Pandas y clasificación estadística formal.
- **Prompt completo y literal:**
  > "Genera una tabla en formato Markdown para el diccionario de datos de mis tablas procesadas (`municipality_analysis.csv`, `sectores_clean.csv` y el detalle de Medellín). Incluye exactamente estas 5 columnas: variable, descripción, tipo de dato en Pandas, tipo de variable estadística (nominal, ordinal, discreta o continua) y unidad. Usa exclusivamente las columnas reales del proyecto: fecha_hecho, anio, dia_semana, cod_depto, cod_muni, departamento, municipio, cantidad, fallecidos y gizscore."
- **Evidencia del resultado:** Tabla de diccionario de datos en `notebooks/analytical_report.ipynb` (Momento 2) y commit `feat: add data dictionary and load processed data`.
- **Verificación y ajustes:** Se verificaron los tipos de datos (`datetime64[ns]`, `int64`, `float64`, `object`) ejecutando `df.dtypes` en la primera celda del notebook para asegurar coincidencia exacta.

---

## Apartado 3: Carga y Validación de Datos

### Prompt 3.1
- **Herramienta y Modelo:** Google Gemini (Gemini)
- **Técnicas de prompting aplicadas:** Contexto estructurado, Refinamiento iterativo, Manejo de rutas relativas.
- **Objetivo del prompt:** Generar el script de carga inicial en `notebooks/analytical_report.ipynb` usando rutas relativas (`pathlib.Path`) y conservando los ceros iniciales en códigos DIVIPOLA.
- **Prompt completo y literal:**
  > "Escribe la primera celda de código en Python para `notebooks/analytical_report.ipynb` usando `pathlib.Path` con rutas relativas hacia `data/processed/` y `data/raw/`. Necesito cargar `municipality_analysis.csv`, `sectores_clean.csv`, `lesiones_by_year.csv` y filtrar Medellín (`cod_muni == 5001`) desde `lesiones_accidentes_transito.csv` extrayendo el día de la semana en español. Incluye validación de carga con `shape` y `dtypes`, leyendo los códigos DIVIPOLA como texto (`str`)."
- **Evidencia del resultado:** Celda 1 de `notebooks/analytical_report.ipynb` y commit `feat: add data dictionary and load processed data`.
- **Verificación y ajustes:** Se ajustó la lista de archivos de entrada tras revisar el directorio real `data/processed/` en VS Code (reemplazando `medellin_lesiones_clean.csv` por el filtro directo sobre `lesiones_accidentes_transito.csv`) y se confirmó que `df_medellin.shape` cargara los registros esperados sin nulos.

---

## Apartado 4: Análisis Univariado

### Prompt 4.1
- **Herramienta y Modelo:** Google Gemini (Gemini)
- **Técnicas de prompting aplicadas:** Rol, Contexto estructurado, Paso a paso, Formato de salida.
- **Objetivo del prompt:** Calcular medidas de tendencia central, dispersión, frecuencias absolutas/relativas y exportar las primeras visualizaciones univariadas hacia `reports/figures/`.
- **Prompt completo y literal:**
  > "Como analista de datos en Python, escribe el código para el análisis univariado en `notebooks/analytical_report.ipynb`. Primero, crea una función que calcule conteo, media, mediana, desviación estándar, mínimo, Q1, Q3, máximo y rango para las variables cuantitativas `cantidad` (Medellín), `fallecidos` y `gizscore` (sectores críticos). Segundo, calcula frecuencias absolutas y relativas (`value_counts(normalize=True)`) para `dia_semana` y `entidad`. Tercero, genera y guarda con `plt.savefig()` en `reports/figures/` un histograma con KDE para `fallecidos` y un gráfico de barras ordenado de lunes a domingo para eventos en Medellín, con títulos, etiquetas con unidad y leyenda."
- **Evidencia del resultado:** Celdas 2 y 3 de `notebooks/analytical_report.ipynb`, archivos `reports/figures/univariate_fallecidos_hist.png`, `reports/figures/univariate_medellin_weekday_bar.png` y commit `feat: add univariate analysis`.
- **Verificación y ajustes:** Se ejecutaron las celdas en Jupyter verificando que la suma de porcentajes de frecuencias relativas diera 100%, que los días de la semana mantuvieran el orden cronológico (`reindex(orden_dias)`) y que las imágenes `.png` se guardaran correctamente en `reports/figures/`.

---

## Apartado 11: Depuración y Resolución de Errores

### Prompt 11.1
- **Herramienta y Modelo:** Google Gemini (Gemini)
- **Técnicas de prompting aplicadas:** Diagnóstico con mensaje de error literal, Contexto de entorno (VS Code / Jupyter).
- **Objetivo del prompt:** Resolver el error `NameError: name 'null' is not defined` ocurrido al ejecutar `notebooks/analytical_report.ipynb` en VS Code.
- **Prompt completo y literal:**
  > "Al ejecutar mi celda en VS Code me salió este error en la pestaña Output: `File "...\notebooks\analytical_report.ipynb", line 5, in <module> "execution_count": null, NameError: name 'null' is not defined`. ¿Por qué ocurre este error y cómo lo soluciono?"
- **Evidencia del resultado:** Ejecución exitosa de la Celda 1 dentro del kernel `.venv (3.13.15)` de `notebooks/analytical_report.ipynb`.
- **Verificación y ajustes:** Se identificó que VS Code estaba ejecutando el archivo `.ipynb` como script plano de Python (Code Runner) leyendo el JSON interno del cuaderno en lugar del kernel de Jupyter. Se corrigió ejecutando directamente con `Shift + Enter` sobre la celda activa dentro del editor de notebooks.