# Tareas 1, 2 y 3 — MA3402 Estadística

Grupo: Miguel Astudillo-Nyx Butelmann-Benjamin Bravo-Gonzalo Castro

## Descripción
La tarea 3 consiste en aplicar herramientas de la estadística Bayesiana y Machine Learning al analisis de datos, en particular, para analizar datos sobre parametros fisicoquímicos y de calidad en vino, usando un dataset público. 

## Estructura
- `data/`: datos crudos y procesados
- `notebooks/`: los notebooks de cada tarea (uno por parte)
- `src/`: funciones auxiliares reutilizadas entre notebooks
- `results/`: gráficos y outputs generados

## Cómo ejecutar
1. Crear entorno virtual: `python -m venv venv`
2. Activar: `venv\Scripts\activate` (Windows) o `source venv/bin/activate` (Mac/Linux)
3. Instalar dependencias: `pip install -r requirements.txt`
4. Abrir los notebooks en `notebooks/` y ejecutar en orden

## Semilla
Se utiliza `np.random.default_rng(SEMILLA)` con semilla fija = 223 para reproducibilidad
