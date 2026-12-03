# Simulación de la Championship 2026

Notebook reproducible para proyectar la clasificación final a partir de la tabla
actual (`data/ranking_2026.csv`), los resultados y calendario real
(`data/fixtures_2026.csv`) y las estadísticas históricas (`data/stats_*.csv`).
Simula 10.000 temporadas y 50.000 partidos por cada pronóstico de jornada, y
genera:

- `docs/championship_points_mean.png`: gráfico de puntos esperados e intervalo
  P10–P90.
- `docs/next_matchday_predictions.png`: gráfico publicable con xG y
  probabilidades de victoria local, empate y victoria visitante, sin marcadores.
- `docs/index.html`: página publicable con el gráfico y las probabilidades de
  ascenso directo (1.º–2.º), acceso directo a play-off (3.º–4.º), clasificación
  a play-off (5.º–8.º) y descenso (22.º–24.º).

## Ejecución

Instala las dependencias de `requirements.txt`, abre
`championship_2026_simulation.ipynb` en Jupyter o VS Code y ejecuta las celdas
en orden. El notebook permite cambiar la semilla y el número de simulaciones.
Al volver a ejecutarlo, actualiza ambos ficheros de `docs/`.

El modelo valida los resultados del calendario frente a la clasificación actual,
usa los partidos pendientes reales y suaviza las tasas de ataque y defensa con
la media goleadora histórica. Las probabilidades son estimaciones, no resultados
garantizados.