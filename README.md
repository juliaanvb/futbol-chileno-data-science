# Campeonato Nacional de Chile 2026: localía, forma reciente y predicción de resultados

Análisis de datos y modelamiento predictivo de la temporada 2026 de la Primera División de Chile. Responde dos preguntas: si existe una ventaja de localía medible y si es posible predecir el resultado de un partido a partir de la forma reciente de los equipos, sin usar información que no estaría disponible antes del partido.

Trabajo final del curso Introducción a Data Science de la Universidad Católica del Norte, realizado por Benjamín Olmedo y Julián Vargas.

![Evolución de puntos](figs/05_evolucion_puntos.png)

## Qué incluye

- Limpieza y preparación de datos de partidos obtenidos de Transfermarkt.
- Análisis exploratorio: distribución de goles, ventaja de localía y rendimiento por equipo.
- Ingeniería de variables de forma reciente, construidas sin fuga de información.
- Clasificación del resultado del partido con Regresión Logística y Random Forest, con optimización de hiperparámetros.
- Dashboard interactivo en Plotly con evolución de puntos, tabla dinámica y goles a favor contra goles en contra.
- Proyección de la tabla final mediante una simulación Monte Carlo de 20.000 temporadas basada en un modelo de Poisson.

## Resultados principales

- La ventaja de localía es real: 48,3% de victorias locales contra 30,0% de visita, y el local anota en promedio 0,5 goles más por partido.
- Los modelos superan al baseline en F1-macro, 0,30 a 0,34 contra 0,19 a 0,21, pero predecir un partido puntual sigue siendo difícil por la alta varianza de la liga.

## Estructura

| Ruta | Contenido |
|---|---|
| `TrabajoFinal.ipynb` | Notebook con el análisis completo |
| `data/` | Datos de los partidos en CSV |
| `figs/` | Gráficos estáticos y dashboards interactivos en HTML |

## Cómo ejecutarlo

```bash
pip install -r requirements.txt
jupyter notebook TrabajoFinal.ipynb
```

Los dashboards interactivos se abren directamente en el navegador desde `figs/dash_*.html`.
