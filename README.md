# Simulación de la Championship 2026

Notebook reproducible para proyectar la clasificación final a partir de la tabla
actual (`data/ranking_2026.csv`), los resultados y calendario real
(`data/fixtures_2026.csv`) y las estadísticas históricas (`data/stats_*.csv`).
Simula 10.000 temporadas y 50.000 marcadores para cada partido de la siguiente
jornada, y genera:

- `docs/championship_points_mean.png`: gráfico de puntos esperados e intervalo
  P10–P90.
- `docs/next_matchday_predictions.png`: gráfico publicable con los marcadores
  más probables y probabilidades 1X2 de la siguiente jornada.
- `docs/index.html`: página publicable con el gráfico y las probabilidades de
  ascenso, play-offs y descenso.

## Ejecución

Instala las dependencias de `requirements.txt`, abre
`championship_2026_simulation.ipynb` en Jupyter o VS Code y ejecuta las celdas
en orden. El notebook permite cambiar la semilla y el número de simulaciones.
Al volver a ejecutarlo, actualiza ambos ficheros de `docs/`.

El modelo valida los resultados del calendario frente a la clasificación actual,
usa los partidos pendientes reales y suaviza las tasas de ataque y defensa con
la media goleadora histórica. Los marcadores se simulan con Poisson y las
probabilidades son estimaciones, no resultados garantizados.