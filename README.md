# Predicción del tiempo de la próxima vuelta (F1)

Modelo que, durante una carrera de Fórmula 1, predice cuánto tardará un piloto en dar su **próxima vuelta**,
usando solo información disponible antes de que empiece esa vuelta. Datos de la API pública
[OpenF1](https://openf1.org): temporadas 2025 y 2026, 47 carreras.

## Resultados

Evaluado en las **10 últimas carreras**, que el modelo no ha visto ni para entrenar ni para elegir su configuración:

| Método | Error medio absoluto |
|---|---|
| Repetir el tiempo de la última vuelta | 0,516 s |
| Media de las 3 últimas vueltas | 0,562 s |
| Modelo inicial | 0,469 s |
| **Modelo final** | **0,463 s** |

El modelo final reduce un **10 %** el error frente a repetir la última vuelta. La mediana del error es de unos 0,27 s.

![Ejemplo de predicción](docs/img/ejemplo_prediccion.png)

## Qué hace el modelo

- **Objetivo:** el cociente entre el tiempo de la próxima vuelta y el de la última vuelta limpia del mismo stint.
  Así el modelo aprende *cambios* de ritmo y no tiene que memorizar lo rápido que es cada circuito.
- **Algoritmo:** `HistGradientBoostingRegressor` de scikit-learn, con pérdida de error absoluto, para que las vueltas raras pesen menos.
- **Variables**, todas conocidas antes de empezar la vuelta:
  - Ritmo reciente del piloto: últimas vueltas del stint y su tendencia.
  - Ritmo del pelotón: mediana de las vueltas que han terminado los demás pilotos en los últimos 120 s.
  - Neumáticos: compuesto, vueltas de uso, número de stint.
  - Progreso de la carrera, es decir, cuánto combustible queda.
  - Tráfico: posición, distancia al coche de delante y al de detrás, y cómo cambia esa distancia.
  - Sectores de la vuelta anterior, comparados con lo habitual del piloto en ese stint.
  - Equipo y lluvia.

### Cómo se evita hacer trampa

- **Sin fugas de información:** no se usan los sectores ni las velocidades de la propia vuelta, porque los sectores suman exactamente el tiempo de vuelta. El ritmo del pelotón solo usa vueltas que *ya han terminado* cuando empieza la vuelta que se predice.
- **Validación temporal:** se entrena con el pasado y se evalúa con el futuro, nunca mezclando carreras.
- **Configuración elegida sin mirar el test:** las 10 últimas carreras de entrenamiento sirven de validación.

![Curva de aprendizaje](docs/img/curva_aprendizaje.png)

En el modelo inicial el error de test empeora al añadir árboles, porque sobreajusta. Con árboles más simples
y sin las variables de clima ni de circuito, el modelo final se mantiene estable.

## Limpieza de datos

De 53.172 vueltas se conservan 45.218 (85 %). Se quitan:

- la vuelta 1
- las vueltas de entrada y salida de boxes
- las vueltas sin tiempo
- las vueltas con **safety car, virtual safety car o bandera roja**, detectadas con los mensajes de dirección de carrera (`race_control`)
- las vueltas más de un 15 % más lentas de lo normal para ese piloto

## Conclusiones

- **El circuito explica el 96 % de la variación** del tiempo de vuelta. Por eso el modelo predice el cambio respecto a la vuelta anterior.
- Lo que más ayuda a predecir es **el ritmo del resto de pilotos** (las condiciones de la pista cambian para todos) y **el tráfico**.
- El clima (temperatura, viento, humedad) **no aporta** una vez se conoce el ritmo reciente: ese ritmo ya lo refleja.
- **El error que queda viene sobre todo de vueltas imprevisibles**: el 10 % de las peores vueltas acumula el 41 % del error. Son errores del piloto, adelantamientos o tráfico que aparece durante la vuelta. Ningún dato previo puede anticiparlas, así que no se espera bajar mucho más sin información nueva.

## Estructura

```
notebooks/
  01_descarga_datos      descarga de OpenF1: vueltas, stints, clima, race_control, intervals, position
  02_preprocesamiento    limpieza y filtrado de vueltas
  03_eda                 análisis exploratorio
  04_modelo              variables, entrenamiento, evaluación e importancia de variables
data/raw/                datos tal cual salen de la API (no versionados)
data/processed/          datos limpios (no versionados)
cache/                   caché HTTP de OpenF1 (no versionada)
models/                  modelo entrenado (no versionado)
docs/img/                gráficas del README
```

## Puesta en marcha

```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Ejecuta los notebooks en orden desde la carpeta `notebooks/`. La primera descarga tarda bastante por el
límite de peticiones de OpenF1. Después todo sale de la caché.
