
# NVIDIA, Nasdaq-100 y SOX: Análisis Econométrico de Rendimientos Financieros

## Descripción del proyecto

Este proyecto analiza la relación entre los rendimientos de NVIDIA Corporation (NVDA), el índice Nasdaq-100 y el índice de semiconductores PHLX Semiconductor Sector Index (SOX), mediante modelos de regresión lineal simple y múltiple.

El estudio busca identificar la sensibilidad de NVIDIA ante los movimientos del mercado tecnológico y del sector de semiconductores, así como evaluar la significancia estadística y la validez econométrica de los modelos estimados.

## Objetivos

- Analizar el comportamiento histórico de los rendimientos financieros.
- Estimar modelos mediante Mínimos Cuadrados Ordinarios (MCO).
- Evaluar la exposición de NVIDIA al mercado tecnológico y al sector de semiconductores.
- Comparar la capacidad explicativa de diferentes especificaciones econométricas.
- Analizar la significancia individual y conjunta de las variables.
- Evaluar los supuestos del modelo de regresión lineal.

## Datos

| Característica | Descripción |
|---|---|
| Periodo | Noviembre 2021 - Octubre 2026 |
| Frecuencia | Semanal |
| Observaciones | 260 |
| Variable dependiente | Rendimientos de NVIDIA (NVDA) |
| Variables independientes | Nasdaq-100 y SOX |
| Transformación | Rendimientos logarítmicos |

Se utilizan rendimientos logarítmicos en lugar de precios para reducir el riesgo de regresiones espurias asociadas con series financieras en niveles.

## Metodología

Se estimaron tres especificaciones econométricas:

- Modelo A: NVIDIA y Nasdaq-100.
- Modelo B: NVIDIA y SOX.
- Modelo C: NVIDIA, Nasdaq-100 y SOX.

El análisis incluye:

- Estadística descriptiva.
- Matrices de correlación.
- Regresión lineal simple y múltiple.
- Pruebas de significancia individual (t-Student).
- Pruebas de significancia conjunta (F-Fisher).
- Coeficiente de determinación (R²).
- Factor de inflación de la varianza (VIF).
- Prueba de Breusch-Pagan.
- Estadístico Durbin-Watson.
- Prueba de Breusch-Godfrey.
- Prueba de Jarque-Bera.

## Principales resultados

El modelo de regresión múltiple presenta los siguientes resultados:

| Indicador | Resultado |
|---|---:|
| R² | 65.70% |
| Coeficiente Nasdaq-100 | 0.2245 |
| Coeficiente SOX | 0.8852 |
| VIF | 4.3269 |
| Durbin-Watson | 1.8848 |

Los resultados muestran una asociación positiva y estadísticamente significativa entre los rendimientos de NVIDIA y ambos índices.

El índice SOX presenta una mayor sensibilidad estimada, lo que destaca la relevancia del sector de semiconductores para explicar el comportamiento de NVIDIA durante el periodo analizado.

Los resultados representan asociaciones estadísticas y no implican necesariamente relaciones causales.

## Herramientas utilizadas

- Python
- Pandas
- NumPy
- Statsmodels
- Matplotlib
- Visual Studio Code
- GitHub

## Estructura del repositorio

| Directorio | Contenido |
|---|---|
| codigo/ | Scripts de Python y modelos econométricos |
| datos/ | Bases de datos utilizadas |
| graficas/ | Visualizaciones del análisis financiero |
| resultados/ | Resultados estadísticos y econométricos |

El repositorio también incluye el reporte final y la presentación académica del proyecto.

## Áreas de aplicación

- Econometría financiera
- Equity Research
- Análisis cuantitativo
- Gestión de riesgos
- Mercados financieros
- Análisis del sector de semiconductores

## Autores

- Santiago
- Annuar
- Mauricio

## Información académica

**Universidad Panamericana**

Licenciatura en Finanzas Cuantitativas

Fundamentos de Econometría

Otoño 2026

---

Proyecto desarrollado con fines académicos y de investigación financiera.
