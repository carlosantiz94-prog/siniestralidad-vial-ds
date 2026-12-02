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
## Apartado 5: Análisis Bivariado y por Segmentos

### Prompt 5.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Rol, Contexto estructurado, Descomposición de tareas, Restricciones de métricas.
- **Objetivo del prompt:** Programar las agrupaciones temporales y territoriales, la tabla dinámica y el análisis de correlación y valores atípicos mediante rango intercuartílico ($IQR$).
- **Prompt completo y literal:**
  > "Como analista de datos en Python, escribe el código para el Momento 5 en `notebooks/analytical_report.ipynb`. Calcula: (1) evolución anual de eventos y lesionados en Medellín (`groupby` y `agg`); (2) top 10 municipios con mayor cantidad de lesionados cruzando `df_lesiones` y `df_sectores`; (3) tabla dinámica (`pivot_table`) de lesionados en Medellín por día de la semana y año desde 2022; (4) correlación de Pearson y Spearman entre `gizscore` y `fallecidos`; y (5) detección de valores atípicos en `fallecidos` usando el criterio $Q_3 + 1.5 \cdot IQR$."
- **Evidencia del resultado:** Celda 4 de `notebooks/analytical_report.ipynb` y commit `feat: add bivariate and segment analysis`.
- **Verificación y ajustes:** Se ajustó el cruce de `top_municipios` agrupando directamente desde `df_lesiones` y `df_sectores` para evitar dependencias con los nombres de columnas heredados de `municipality_analysis.csv`, y se verificó el cálculo de correlación instalando `scipy` en `.venv`.

---

## Apartado 6: Visualización de Datos

### Prompt 6.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Formato de salida, Contexto estructurado, Restricciones visuales.
- **Objetivo del prompt:** Generar y exportar 4 visualizaciones bivariadas y segmentadas (líneas, barras horizontales, dispersión con regresión y boxplot) en alta resolución hacia `reports/figures/`.
- **Prompt completo y literal:**
  > "Escribe el código en Matplotlib y Seaborn para generar y guardar con `plt.savefig(..., dpi=300)` en `reports/figures/` cuatro gráficas con nombres en inglés, título descriptivo, etiquetas de ejes con unidades y leyenda: (1) gráfico de líneas de evolución anual en Medellín con marca vertical en 2020; (2) barras horizontales del top 10 municipios con más lesionados; (3) diagrama de dispersión con recta de regresión (`regplot`) entre `gizscore` y `fallecidos`; y (4) boxplot de fallecidos por tramo según las 4 principales entidades administradoras de la vía."
- **Evidencia del resultado:** Celda 5 de `notebooks/analytical_report.ipynb`, archivos en `reports/figures/` y commit `feat: export report figures`.
- **Verificación y ajustes:** Se inspeccionaron visualmente los 6 archivos `.png` generados en `reports/figures/` verificando legibilidad, ausencia de etiquetas superpuestas y correspondencia con las tablas numéricas.

---

## Apartado 7: Hallazgos, Respuesta a la Pregunta y Recomendaciones

### Prompt 7.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Contexto estructurado, Autoverificación, Restricciones anti-alucinación.
- **Objetivo del prompt:** Estructurar la síntesis de hallazgos clave, respuesta a las subpreguntas y recomendaciones accionables basadas exclusivamente en las salidas reales del notebook.
- **Prompt completo y literal:**
  > "Con base en los resultados obtenidos en `notebooks/analytical_report.ipynb` (asimetria positiva en fallecidos por sector crítico con mediana de 10, concentración semanal en fines de semana en Medellín, repunte posterior a 2020 y correlación positiva entre GiZScore y fallecidos), redacta la respuesta a las 4 subpreguntas, 3 hallazgos clave con su evidencia y 3 recomendaciones accionables para autoridades de tránsito, sin inventar cifras no calculadas."
- **Evidencia del resultado:** Secciones 6 y 7 de `reports/analytical_report.md` y `reports/analytical_report.pdf`.
- **Verificación y ajustes:** Se contrastó cada cifra citada en los hallazgos contra las tablas impresas en el notebook (`tabla_cuantitativa`, `tabla_dias`, `outliers_sectores`) antes de exportar el informe.

---

## Apartado 8: Redacción del Informe Analítico

### Prompt 8.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Rol, Formato de salida (estructura de 10 secciones), Encadenamiento de prompts.
- **Objetivo del prompt:** Redactar el documento técnico y ejecutivo completo en `reports/analytical_report.md` integrando las figuras exportadas y referencias en APA 7.ª edición.
- **Prompt completo y literal:**
  > "Actúa como consultor senior en analítica de datos. Redacta en Markdown el informe analítico completo para `reports/analytical_report.md` siguiendo las 10 secciones exigidas por la guía EV09 (portada, resumen ejecutivo, contexto y subpreguntas, datos y diccionario, metodología y uso de IA, resultados univariados y bivariados con las rutas relativas `figures/*.png`, respuesta y hallazgos, recomendaciones, limitaciones y referencias en APA 7.ª edición)."
- **Evidencia del resultado:** `reports/analytical_report.md`, `reports/analytical_report.pdf` y commit `docs: add analytical report`.
- **Verificación y ajustes:** Se verificó la renderización correcta de todas las imágenes en la vista previa de VS Code y se exportó el documento final a PDF mediante la extensión Markdown PDF.

---

## Apartado 9: Versionamiento y Documentación (`README.md`)

### Prompt 9.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Refinamiento iterativo, Contexto estructurado, Formato de salida.
- **Objetivo del prompt:** Mantener actualizado el archivo `README.md` con la evolución de las evidencias EV05–EV09, la estructura final del repositorio y los comandos de reproducción.
- **Prompt completo y literal:**
  > "Actualiza mi `README.md` manteniendo la tabla de actividades e historial de EV05 a EV07 e integrando la entrega final EV09 (`prompts.md`, `notebooks/analytical_report.ipynb`, `reports/analytical_report.md`, `reports/analytical_report.pdf` y `reports/figures/`), junto con las instrucciones completas para clonar, activar `.venv` y reproducir el proyecto."
- **Evidencia del resultado:** Archivo `README.md` en la raíz del repositorio y commit `docs: update README with results and run instructions`.
- **Verificación y ajustes:** Se revisó que todos los enlaces relativos dentro de `README.md` apuntaran a archivos reales del repositorio.

---

## Apartado 10: Preparación de Sustentación

### Prompt 10.1
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Rol, Formato de salida, Síntesis ejecutiva.
- **Objetivo del prompt:** Organizar un guion estructurado de 8 a 10 minutos para sustentar el proyecto, los hallazgos y el uso crítico de la IA ante el instructor.
- **Prompt completo y literal:**
  > "Elabora un guion de sustentación de 8 a 10 minutos dividido en 5 bloques (problema y pregunta, preparación de datos, 3 visualizaciones clave, respuesta y recomendaciones, y demostración de refinamiento y verificación en `prompts.md`) para presentar mi proyecto `siniestralidad-vial-ds`."
- **Evidencia del resultado:** Estructura de presentación utilizada en el Momento 9 (Sustentación).
- **Verificación y ajustes:** Se ajustaron los tiempos de exposición para priorizar la interpretación de las gráficas y la explicación técnica del código.

---

## Apartado 11: Depuración Adicional (Momento 5)

### Prompt 11.2
- **Herramienta y Modelo:** Google Gemini (Gemini 2.5)
- **Técnicas de prompting aplicadas:** Diagnóstico con mensaje de error literal, Restricciones de esquema.
- **Objetivo del prompt:** Corregir los errores `KeyError: 'gizscore'`, `KeyError: 'total_lesionados'`, `ModuleNotFoundError: No module named 'scipy'` y `NameError: name 'df_anual' is not defined` durante la ejecución de `analytical_report.ipynb`.
- **Prompt completo y literal:**
  > "Al ejecutar Run All en mi notebook aparecieron errores de nombres de columnas (`KeyError: 'gizscore'` y `KeyError: 'total_lesionados'`) y falta de librería `scipy` para Spearman. ¿Cómo normalizo los encabezados de `df_sectores`, calculo el top municipal directamente desde `df_lesiones` y habilito Spearman en `.venv`?"
- **Evidencia del resultado:** Ejecución limpia (`Run All`) sin errores de principio a fin en `notebooks/analytical_report.ipynb`.
- **Verificación y ajustes:** Se normalizaron los encabezados en la Celda 1, se instaló `scipy` actualizando `requirements.txt` y se verificó la ejecución completa del cuaderno.

---

## Sección 12: Cierre y Reflexión Final sobre el Uso de IA

### 12.1 Matriz de técnicas utilizadas por apartado

| Apartado | Rol | Contexto estructurado | Formato de salida | Restricciones | Descomposición | Paso a paso | Refinamiento iterativo | Autoverificación |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| 1. Planteamiento | X | X | | X | X | | | |
| 2. Diccionario | | X | X | X | | | | |
| 3. Carga y validación | | X | | | | | X | |
| 4. Análisis univariado | X | X | X | | | X | | |
| 5. Análisis bivariado | X | X | | X | X | | | |
| 6. Visualización | | X | X | X | | | | |
| 7. Hallazgos | | X | | X | | | | X |
| 8. Informe analítico | X | | X | | | X | | |
| 9. Versionamiento | | X | X | | | | X | |
| 10. Sustentación | X | | X | | | | | |
| 11. Depuración | | X | | X | | | X | |

### 12.2 Errores de la IA detectados y corregidos
1. **Asunción de nombres de archivos y columnas heredadas:** En los primeros bloques sugeridos, la IA asumió nombres estandarizados en minúsculas (`gizscore`, `total_lesionados` y `medellin_lesiones_clean.csv`) que diferían de los encabezados reales guardados en `data/processed/` durante la EV06/EV07. Se detectaron mediante los `KeyError` y `FileNotFoundError` al ejecutar el código y se corrigieron inspeccionando `df.columns` y ajustando las rutas reales.
2. **Dependencia implícita de `scipy`:** Pandas requirió `scipy` para ejecutar `method="spearman"`, dependencia que no estaba declarada inicialmente en `requirements.txt`. Se instaló en `.venv` y se actualizó el archivo de dependencias.

### 12.3 Reflexión final
El uso estratégico de asistentes de inteligencia artificial aceleró significativamente la estructuración del código en Pandas/Seaborn, la depuración de errores y la organización editorial del informe técnico. Sin embargo, la experiencia confirmó que la IA no reemplaza el criterio analítico ni la auditoría de datos: cada fragmento de código debió ejecutarse, cada esquema de columnas verificarse contra los archivos reales y cada cifra del informe contrastarse manualmente con las salidas del notebook para garantizar rigor y reproducibilidad.

### 12.4 Declaración de uso responsable
Declaro que durante el desarrollo de esta evidencia se utilizaron únicamente conjuntos de datos públicos y abiertos provenientes del portal oficial Datos Abiertos de Colombia (`datos.gov.co`), sin exposición de información personal, sensible ni confidencial. Todo el código, las visualizaciones y las conclusiones presentadas en el repositorio fueron ejecutados, verificados y comprendidos por el autor, quien asume plena responsabilidad técnica sobre los resultados entregados.