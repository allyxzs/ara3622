# Costa y puertos · Calculadora de rumbo y puntos · ARA 3622

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Calcula rumbos para tramos costeros desde tus desplazamientos norte/este: distancia, rumbo verdadero y magnético, conteo de pasos.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Calcula rumbos para tramos costeros desde tus desplazamientos norte/este: distancia, rumbo verdadero y magnético, conteo de pasos. La demo es offline y determinista: misma entrada, misma salida, siempre.

- El rumbo se mide en sentido horario desde el norte: 0 norte, 90 este, 180 sur, 270 oeste.
- Rumbo magnético = rumbo verdadero menos la declinación (declinación este positiva).
- La declinación cambia con el lugar y el año: escribe el valor local actual del margen de tu mapa.
- El conteo de pasos funciona cuando calibras tu paso en terreno conocido.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:36220> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Desplazamiento norte (km)** = `24.0`
- **Desplazamiento este (km)** = `18.0`
- **Declinación magnética (grados, este +)** = `14.0`
- **Longitud del paso (m)** = `0.75`

Salidas:

- **Distancia en línea recta (km)**: `30.0`
- **Rumbo verdadero (grados)**: `36.87`
- **Rumbo magnético (grados)**: `22.87`
- **Pasos para recorrerla**: `40000.0`

```console
$ ./bin/ara3622 demo
Coast & Harbors Bearing & Waypoint Calculator
{"agent": "ara3622", "name": "Coast & Harbors Bearing & Waypoint Calculator", "inputs": [24.0, 18.0, 14.0, 0.75], "result": [30.0, 36.87, 22.87, 40000.0]}
$ ./bin/ara3622 calculate 24.0 18.0 14.0 0.75 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3622","port":36220}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Ayuda de planificación, no navegación: este agente no tiene mapa externo, GPS ni datos en vivo: cada distancia, escala, desplazamiento y declinación es un número que escribes de tu mapa o plan. La matemática de ruta, rumbo y esfuerzo es exacta para el modelo declarado (desplazamientos locales planos, esfuerzo tipo Naismith), pero el terreno real, el clima, los cierres y tu condición deciden el día. Lleva siempre mapa y brújula reales y revisa fuentes oficiales antes de ir.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (36xx · Maps, Territories & Orientation).
