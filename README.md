# Predicción del tiempo de la próxima vuelta (F1)

Modelo que, durante una carrera de Fórmula 1, predice cuánto tardará un piloto en dar su **próxima vuelta**,
usando solo información disponible antes de que empiece esa vuelta. Datos de la API pública
[OpenF1](https://openf1.org): temporadas 2025 y 2026, 47 carreras.

## Resultados

Evaluado en las **10 últimas carreras**, que no se usan ni para entrenar ni en la búsqueda de configuración:

| Método | Error medio absoluto |
|---|---|
| Repetir el tiempo de la última vuelta | 0,516 s |
| Media de las 3 últimas vueltas | 0,562 s |
| Modelo inicial | 0,471 s |
| **Modelo final** | **0,463 s** |

El modelo final reduce un **10 %** el error frente a repetir la última vuelta. La mediana del error es de unos 0,25 s.

Cómo leer estas cifras:

- **Frente a repetir la última vuelta la mejora es sólida:** entre 0,033 y 0,071 s (intervalo del 95 %, remuestreando carreras).
- **Frente al modelo inicial no es concluyente:** 0,008 s, con un intervalo de −0,003 a +0,018 s.
- **Solo valen para vueltas limpias.** Antes de una vuelta no se sabe si habrá safety car, parada o un incidente, y esas vueltas se han quitado de los datos.
- **Con lluvia el resultado no es concluyente:** en el test el error es de 0,85 s, frente a 0,80 s si se repite la última vuelta, pero casi todas esas vueltas son de una sola carrera (Interlagos 2026).

![Ejemplo de predicción](docs/img/ejemplo_prediccion.png)

## Qué hace el modelo

- **Objetivo:** el cociente entre el tiempo de la próxima vuelta y el de la última vuelta limpia del mismo stint.
  Así el modelo aprende *cambios* de ritmo y no tiene que memorizar lo rápido que es cada circuito.
- **Algoritmo:** `HistGradientBoostingRegressor` de scikit-learn, con pérdida de error absoluto, para que las vueltas raras pesen menos.
- **Variables**, todas conocidas antes de empezar la vuelta:
  - Ritmo reciente del piloto: últimas vueltas del stint, relativas a la última, y su tendencia.
  - Ritmo del pelotón: mediana de las vueltas que han terminado los demás pilotos en los últimos 120 s.
  - Neumáticos: compuesto, vueltas de uso, número de stint.
  - Progreso de la carrera, es decir, cuánto combustible queda.
  - Tráfico: posición, distancia al coche de delante y al de detrás, y cómo cambia esa distancia.
  - Sectores de la vuelta anterior, comparados con lo habitual del piloto en ese stint.
  - Equipo y lluvia.

### Cómo se evita hacer trampa

- **Sin fugas de información:** no se usan los sectores ni las velocidades de la propia vuelta, porque los sectores suman exactamente el tiempo de vuelta. El ritmo del pelotón solo usa vueltas que *ya han terminado* cuando empieza la vuelta que se predice.
- **Validación temporal:** se entrena con el pasado y se evalúa con el futuro, nunca mezclando carreras.
- **Búsqueda de configuración sin el test:** 3 cortes temporales dentro de las carreras de entrenamiento; en cada uno se entrena con el pasado y se valida en las 6 carreras siguientes.
- **Aviso:** el test sí se consultó durante el desarrollo. La próxima prueba limpia serán las carreras de 2027.

![Curva de aprendizaje](docs/img/curva_aprendizaje.png)

En el modelo inicial el error de validación empeora al añadir árboles, porque sobreajusta. El modelo final
optimiza el error absoluto y no usa clima, circuito ni la última vuelta en segundos, y se mantiene estable.

## Limpieza de datos

De 53.172 vueltas se conservan 45.211 (85 %). Se quitan:

- la vuelta 1
- las vueltas de entrada y salida de boxes
- las vueltas sin tiempo
- las vueltas con **safety car, virtual safety car o bandera roja**, detectadas con los mensajes de dirección de carrera (`race_control`)
- las vueltas más de un 15 % más lentas que la mediana de su carrera (calculada aparte para seco y lluvia)

## Conclusiones

- **El circuito explica el 96 % de la variación** del tiempo de vuelta. Por eso el modelo predice el cambio respecto a la vuelta anterior.
- Lo que más ayuda a predecir es **el ritmo del resto de pilotos** (las condiciones de la pista cambian para todos) y **el tráfico**.
- El clima (temperatura, viento, humedad) **no aporta** una vez se conoce el ritmo reciente: ese ritmo ya lo refleja.
- **El error que queda viene sobre todo de vueltas imprevisibles**: el 10 % de las peores vueltas acumula el 43 % del error. Son errores del piloto, adelantamientos o tráfico que aparece durante la vuelta. Ningún dato previo puede anticiparlas, así que no se espera bajar mucho más sin información nueva.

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
