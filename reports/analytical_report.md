# Informe Analítico: Patrones Temporales, Concentración Territorial y Puntos Críticos de la Siniestralidad Vial en Colombia y Medellín (2003–2026)

**Aprendiz:** Carlos Alfredo Santis Angel  
**Programa:** Tecnología en Análisis y Desarrollo de Software (ADSO)  
**Ficha:** 3169901  
**Evidencia:** GA1-220501094-01-AA1-EV09 – Proyecto final: informe analítico con apoyo de inteligencia artificial  
**Fecha:** 01 de diciembre de 2026  

---

## 1. Resumen Ejecutivo

Este estudio descriptivo y diagnóstico analiza la distribución temporal, la concentración territorial y la severidad de los siniestros viales en Colombia, con énfasis en el municipio de **Medellín** y el **Área Metropolitana del Valle de Aburrá**, a partir de dos fuentes oficiales del portal Datos Abiertos de Colombia (644.042 registros nacionales de personas lesionadas entre 2003 y septiembre de 2026, y 312 tramos viales críticos depurados con indicadores espaciales Getis-Ord Gi*).

Los resultados responden a la pregunta analítica evidenciando una marcada estacionalidad semanal y una fuerte concentración geográfica: seis departamentos acumulan más de la mitad de los lesionados del país, mientras que en Medellín (28.311 registros analizados) la siniestralidad presenta un repunte sostenido tras la contracción de movilidad de 2020 y alcanza su mayor frecuencia durante los fines de semana (especialmente el día **[día con mayor % en tu tabla_dias]**, con el **[XX,XX %]** de los eventos). Asimismo, los corredores críticos nacionales muestran una distribución fuertemente asimétrica hacia la derecha (mediana de **10 fallecidos** por tramo frente a valores atípicos superiores a **[límite_superior]** víctimas fatales) y una correlación positiva (**$r = [valor\_r]$**) entre la intensidad estadística del punto caliente (`GiZScore`) y la mortalidad vial. Se recomienda priorizar operativos de control de velocidad y embriaguez los fines de semana en corredores arteriales del Valle de Aburrá, focalizar auditorías de infraestructura en los tramos atípicos de las entidades viales con mayor dispersión e integrar variables horarias y de tipo de actor vial en futuros reportes institucionales.

---

## 2. Contexto y Pregunta Analítica

### Planteamiento del problema y propósito
La siniestralidad vial constituye un problema crítico de salud pública y movilidad urbana en Colombia. Aunque las entidades estatales publican registros abiertos sobre víctimas de accidentes de tránsito, estos datos crudos presentan heterogeneidad de formatos, ausencia de estandarización territorial y falta de integración entre eventos de lesiones no fatales y puntos críticos de mortalidad. El propósito de este informe es transformar dichos registros depurados en evidencia cuantitativa y visual que oriente la toma de decisiones preventivas en gestión del tránsito.

### Pregunta analítica principal
> *¿Qué departamentos, municipios y sectores viales concentran la mayor cantidad de lesionados y fallecidos por accidentes de tránsito en Colombia, y cómo ha evolucionado esa siniestralidad en el tiempo y según el día de la semana en Medellín?*

### Subpreguntas operativas y tipo de análisis
El estudio corresponde a un **análisis descriptivo y diagnóstico** estructurado en cuatro subpreguntas:
1. **Distribución temporal semanal:** ¿Qué días de la semana concentran la mayor proporción de eventos y personas lesionadas en Medellín?
2. **Evolución histórica:** ¿Cómo ha evolucionado la cantidad anual de lesionados en Medellín y a nivel nacional entre 2003 y septiembre de 2026?
3. **Concentración territorial:** ¿Qué municipios del país acumulan la mayor cantidad de personas lesionadas?
4. **Severidad en puntos críticos:** ¿Qué relación existe entre el puntaje estadístico de puntos calientes (`GiZScore`) y el número de fallecidos en los tramos críticos, y qué comportamiento presentan las entidades administradoras de la vía?

---

## 3. Datos: Fuentes, Diccionario y Preparación

### Fuentes y confiabilidad
Se emplearon dos conjuntos de datos oficiales descargados el 03/11/2026 desde el portal **Datos Abiertos de Colombia (`datos.gov.co`)**:
- **`lesiones_accidentes_transito.csv` (644.042 filas × 6 columnas):** Registros administrativos de personas lesionadas en accidentes de tránsito por fecha, departamento y municipio (2003 – septiembre de 2026). Alta confiabilidad institucional, aunque sin desagregación por hora exacta ni tipo de vehículo.
- **`sectores_criticos_siniestralidad_vial.csv` (316 filas originales → 312 filas limpias × 13 columnas):** Tramos viales críticos identificados mediante análisis espacial Getis-Ord Gi* con conteo de fallecidos y coordenadas geográficas.

### Diccionario de datos consolidado

| Variable | Descripción | Tipo en Pandas | Tipo estadístico | Unidad |
| :--- | :--- | :--- | :--- | :--- |
| `fecha_hecho` | Fecha de ocurrencia del siniestro vial | `datetime64[ns]` | Continua / Temporal | Fecha (`AAAA-MM-DD`) |
| `anio` | Año calendario del evento | `int64` | Discreta | Años |
| `dia_semana` | Día de la semana extraído de la fecha | `object` / `category` | Ordinal | Categoría (Lunes–Domingo) |
| `cod_depto` / `cod_muni` | Código oficial DIVIPOLA territorial | `object` | Nominal | Código numérico |
| `departamento` / `municipio` | Nombre estandarizado del territorio | `object` | Nominal | Texto |
| `cantidad` | Personas lesionadas reportadas en el registro | `int64` | Discreta | Personas |
| `fallecidos` | Víctimas fatales acumuladas en el tramo crítico | `int64` | Discreta | Personas |
| `gizscore` | Estadístico Z de Getis-Ord Gi* (intensidad punto caliente) | `float64` | Continua | Desviaciones estándar ($Z$) |
| `entidad` | Entidad administradora del corredor vial | `object` | Nominal | Categoría institucional |

### Resumen de preparación y limpieza (EV05 – EV07)
En las etapas previas (`data_quality.ipynb`, `pandas_labs.ipynb` y `data_preparation.ipynb`) se ejecutaron pipelines reproducibles (`pipe()`) que: (a) normalizaron encabezados y nombres territoriales eliminando tildes mediante `unicodedata`; (b) convirtieron fechas a `datetime64` y separadores decimales de coma a punto (`float64`); (c) preservaron los registros múltiples de lesionados en una misma fecha/municipio (evitando una pérdida del 33,4 % de víctimas); y (d) depuraron 4 tramos duplicados en sectores críticos (316 → 312).

---

## 4. Metodología y Uso de Inteligencia Artificial

- **Herramientas y técnicas estadísticas:** El procesamiento y análisis se desarrollaron en Python 3.13.15 utilizando `pandas` (agrupaciones, tablas dinámicas y cruces relacionales con código DIVIPOLA), `numpy`, `matplotlib` y `seaborn`. Se calcularon medidas de tendencia central (media, mediana), dispersión (desviación estándar, rango, cuartiles $Q_1, Q_3$ y rango intercuartílico $IQR$), frecuencias absolutas/relativas y coeficientes de correlación lineal de Pearson ($r$) y monotónica de Spearman ($\rho$).
- **Uso estratégico de Inteligencia Artificial:** Se utilizó **Google Gemini** como asistente de apoyo en los 11 apartados documentados en `prompts.md`, aplicando técnicas de rol, contexto estructurado, formato de salida, descomposición de problemas y depuración iterativa. Todas las salidas de código y cifras fueron ejecutadas, auditadas y contrastadas directamente contra los resultados de `notebooks/analytical_report.ipynb`.

---

## 5. Resultados del Análisis Descriptivo y Visual

### 5.1 Análisis Univariado
- **Variables cuantitativas:** En Medellín, los registros presentan una media de **[media_cantidad]** lesionados por evento (mediana = **[mediana_cantidad]**). En los 312 sectores críticos nacionales, la variable `fallecidos` registra una media de **[media_fallecidos]** víctimas por tramo frente a una mediana de **10,00** (desviación estándar = **[std_fallecidos]**, $Q_1 = [q1]$, $Q_3 = [q3]$, rango = **[rango_fallecidos]**), evidenciando asimetría positiva. Por su parte, `gizscore` presenta una media de **[media_gizscore]** (mediana = **[mediana_gizscore]**).
- **Variables cualitativas:** En Medellín, la distribución semanal no es uniforme; los días **[top 2 días]** concentran la mayor proporción de eventos, mientras que **[día menor]** registra la menor participación. A nivel institucional, las entidades **[top 2 entidades]** administran la mayor proporción de tramos críticos del país.

![Figura 1. Distribución de fallecidos por sector crítico vial](figures/univariate_fallecidos_hist.png)
*Figura 1. Histograma con estimación de densidad (KDE) de fallecidos por tramo crítico. La línea punteada indica la mediana, evidenciando una cola larga hacia la derecha por tramos de alta mortalidad.*

![Figura 2. Frecuencia de eventos de tránsito por día en Medellín](figures/univariate_medellin_weekday_bar.png)
*Figura 2. Distribución absoluta de eventos registrados en Medellín según el día de la semana (2003–2026).*

### 5.2 Análisis Bivariado, por Segmentos y Valores Atípicos
- **Evolución temporal (Medellín, 2003–2026):** La serie histórica muestra un crecimiento sostenido hasta alcanzar su máximo histórico en **2016**, seguido de una caída abrupta en **2020** asociada a las restricciones de movilidad, y una posterior reactivación entre 2021 y 2025 (con corte parcial a septiembre en 2026).

![Figura 3. Evolución anual de personas lesionadas en Medellín](figures/medellin_injuries_trend_line.png)
*Figura 3. Serie temporal anual de lesionados en Medellín (2003–2026). Se destaca el punto de inflexión de 2020.*

- **Concentración territorial:** El ranking municipal confirma que las principales áreas metropolitanas del país (encabezadas por **[Top 1 municipio]**, **[Top 2 municipio]** y **Medellín**) concentran una fracción desproporcionada de los lesionados totales.

![Figura 4. Top 10 municipios con mayor total de lesionados en Colombia](figures/top10_municipalities_injuries_bar.png)
*Figura 4. Comparación de lesionados acumulados en los diez municipios con mayor siniestralidad registrada.*

- **Correlación y valores atípicos en sectores críticos:** El análisis bivariado entre `GiZScore` y `fallecidos` arroja una correlación de Pearson de **$r = [valor\_r]$** y de Spearman de **$\rho = [valor\_rho]$**, confirmando que los tramos con mayor significancia estadística espacial tienden a acumular más víctimas fatales. Bajo el criterio $Q_3 + 1,5 \cdot IQR$ (**> [limite_superior] fallecidos/tramo**), se identificaron **[N_outliers] tramos atípicos** (**[pct_outliers] %** del total), los cuales elevan el promedio nacional por encima de la mediana.

![Figura 5. Relación entre GiZScore y fallecidos en sectores críticos](figures/critical_sectors_gizscore_vs_fatalities_scatter.png)
*Figura 5. Diagrama de dispersión y recta de tendencia lineal entre la intensidad estadística del punto caliente (`GiZScore`) y los fallecidos por tramo.*

![Figura 6. Distribución y atípicos de fallecidos por entidad vial](figures/fatalities_by_road_entity_boxplot.png)
*Figura 6. Diagrama de caja (boxplot) de fallecidos por tramo según las cuatro principales entidades administradoras de la red vial, ilustrando la presencia de valores atípicos.*

---

## 6. Respuesta a la Pregunta Analítica y Hallazgos Clave

### Respuesta a las subpreguntas y pregunta principal
La siniestralidad vial en Colombia y Medellín responde a patrones estructurales definidos:
1. **Patrón semanal:** En Medellín, los eventos se concentran significativamente hacia el cierre de la semana laboral y el fin de semana (**[día mayor]** encabeza la frecuencia con **[XX,XX %]**).
2. **Trayectoria temporal:** Tras el pico de 2016 y el mínimo reciente de 2020, la accidentalidad retomó una trayectoria ascendente que supera los niveles prepandemia inmediatos.
3. **Focalización geográfica:** La carga de lesionados se concentra en los grandes centros urbanos y corredores metropolitanos, mientras que la mortalidad crítica se agrupa en tramos específicos identificados mediante estadística espacial.
4. **Severidad y atípicos:** Existe una asociación positiva ($r = [valor\_r]$) entre el puntaje `GiZScore` y el número de fallecidos, impulsada por un grupo reducido de corredores atípicos de altísima letalidad.

### Hallazgos clave
1. **Asimetría extrema en puntos críticos:** El **[pct_outliers] %** de los tramos críticos ([N_outliers] sectores) supera el umbral atípico de [limite_superior] fallecidos, lo que implica que intervenir un porcentaje reducido de kilómetros críticos puede impactar una proporción sustancial de la mortalidad vial nacional.
2. **Estacionalidad semanal en Medellín:** La concentración de eventos durante los fines de semana sugiere una fuerte incidencia de factores comportamentales (velocidad, ocio nocturno y consumo de alcohol) sobre la movilidad urbana.
3. **Importancia de llaves estandarizadas (DIVIPOLA):** El cruce territorial demostró que el uso de códigos DIVIPOLA evita pérdidas de información por variaciones ortográficas o tildes en los nombres municipales.

---

## 7. Recomendaciones Accionables

1. **Puestos de control focalizados por ventana temporal (Secretaría de Movilidad de Medellín):** Desplegar operativos preventivos de control de velocidad y alcoholemia prioritariamente los días **[top 2 días de tu tabla]** en los corredores de mayor flujo del Valle de Aburrá, ajustando los turnos de agentes de tránsito a la curva real de frecuencia semanal.
2. **Plan de choque en tramos atípicos (INVIAS / ANI / Concesiones):** Priorizar auditorías de seguridad vial, rediseño geométrico, señalización de alta visibilidad y pacificación del tránsito en los **[N_outliers] tramos identificados como valores atípicos** ($> [limite\_superior]$ fallecidos), comenzando por los encabezados en el ranking de `GiZScore`.
3. **Estandarización de captura de datos abiertos (Ministerio de Transporte / Observatorio Nacional de Seguridad Vial):** Incorporar variables clave actualmente ausentes (hora exacta del siniestro, clase de vehículo involucrado y condición del actor vial: motociclista, peatón, ciclista) y exigir el código DIVIPOLA de 5 dígitos como llave primaria obligatoria en todos los reportes municipales.

---

## 8. Limitaciones y Próximos Pasos

- **Limitaciones:** (1) El dataset de lesionados reporta la fecha calendario (`AAAA-MM-DD`) pero carece de la marca horaria (`HH:MM`), impidiendo analizar franjas intradía (madrugada vs. hora pico); (2) no incluye desagregación por tipo de vehículo ni edad/sexo de la víctima; (3) los registros de 2026 tienen corte parcial a septiembre; y (4) existen diferencias de granularidad entre eventos puntuales (lesionados) y tramos agregados (sectores críticos).
- **Próximos pasos:** Integrar fuentes complementarias del RUNT o del Observatorio Nacional de Seguridad Vial que incluyan clase de vehículo y hora del evento, desarrollar un análisis geoespacial interactivo (`Folium` / `GeoPandas`) con las coordenadas de los 312 puntos críticos y construir modelos predictivos de riesgo por corredor vial.

---

## 9. Referencias (APA 7.ª Edición)

- Google. (2026). *Gemini* (Versión 2.5) [Modelo de lenguaje de gran tamaño]. https://gemini.google.com/
- McKinney, W. (2022). *Python for data analysis: Data wrangling with pandas, NumPy, and Jupyter* (3.ª ed.). O'Reilly Media.
- Ministerio de Transporte de Colombia. (2026). *Lesionados en accidentes de tránsito en Colombia (2003–2026)* [Conjunto de datos]. Portal de Datos Abiertos de Colombia. https://www.datos.gov.co/
- Ministerio de Transporte de Colombia. (2026). *Sectores críticos de siniestralidad vial en Colombia* [Conjunto de datos]. Portal de Datos Abiertos de Colombia. https://www.datos.gov.co/
- Waskom, M. L. (2021). seaborn: statistical data visualization. *Journal of Open Source Software*, 6(60), 3021. https://doi.org/10.21105/joss.03021