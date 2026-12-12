# Predicción de tiempo de vuelta (F1)

Modelo para predecir el tiempo de vuelta en carrera a partir de datos de [OpenF1](https://openf1.org)
(vueltas, neumáticos, paradas y clima). OpenF1 tiene datos desde 2023.

## Estructura

```
cache/            caché HTTP de OpenF1 (no versionada)
data/raw/         datos tal cual salen de la API (laps.parquet)
data/processed/   datos limpios para el modelo
notebooks/        01 descarga · 02 preprocesamiento · 03 EDA · 04 modelo
src/              funciones reutilizables
models/           modelos entrenados (no versionados)
```

## Puesta en marcha

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Ejecuta los notebooks desde la carpeta `notebooks/`, en orden.
