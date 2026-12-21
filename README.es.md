# Círculos · Cazador de patrones · ARA 3336

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

<img src="assets/logo.svg" width="84" align="right" alt="logo">

**Descubre el patrón en círculos desde tres valores y predice un término lejano.** Crystal, local-first, trilingual (EN/PT/ES).

## Qué hace

Descubre el patrón en círculos desde tres valores y predice un término lejano. La demo es offline y determinista: misma entrada, misma salida, siempre.

- Tres valores caben en muchos patrones; el cuadrático es la apuesta honesta más simple.
- Si el crecimiento del salto es cero, es una sucesión aritmética simple.
- Predice lejos y prueba con un cuarto valor real antes de creer.
- Los patrones naturales aproximan; rara vez obedecen exacto.

![Captura de la interfaz](assets/print.png)

## Cómo ejecutarlo

Necesitas [Crystal](https://crystal-lang.org/install/) 1.10+ (sin shards, solo stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Luego abre <http://127.0.0.1:33360> — EN by default, PT/ES in the selector (preference saved).

## Ejemplo real (demo determinista)

Entradas (see `exemplo/entrada.json`):

- **Primer valor** = `7.0`
- **Segundo valor** = `10.14159`
- **Tercer valor** = `16.42477`
- **Predecir término nº** = `12.0`

Salidas:

- **Término previsto**: `214.34`
- **Primer salto**: `3.14`
- **Crecimiento del salto**: `3.14`
- **Salto promedio**: `4.71`

```console
$ ./bin/ara3336 demo
Circles Pattern Finder
{"agent": "ara3336", "name": "Circles Pattern Finder", "inputs": [7.0, 10.14159, 16.42477, 12.0], "result": [214.34, 3.14, 3.14, 4.71]}
$ ./bin/ara3336 calculate 7.0 10.14159 16.42477 12.0 3
```

![Cifra principal por variante](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Trilingual web UI |
| `GET /api/health` | `{"ok":true,"agent":"ara3336","port":33360}` |
| `GET /api/demo` | Deterministic demo as JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitectura

Programa Crystal único: núcleo de cálculo puro, CLI y `HTTP::Server` de la stdlib solo en `127.0.0.1`. La página trilingüe (EN por defecto, PT, ES, preferencia guardada en `localStorage`) va incrustada en el binario; la misma fórmula corre en el navegador, la CLI y `POST /api/calculate`, y las specs fijan los tres a los mismos números.

## Privacidad

Local y privado: sin cuenta, sin nube, sin telemetría, sin peticiones externas. Tus números nunca salen de esta máquina.

## Límites honestos

Es una ayuda lúdica de aprendizaje: las fórmulas son exactas para el modelo mostrado (pasos aritméticos, ajuste cuadrático de patrón, geometría de cuadrado/círculo), pero los patrones reales pueden romper el modelo. La probabilidad aquí es para dados, monedas y juego en clase: nunca consejo de apuestas. Verifica los resultados sorprendentes a mano; ahí está el aprendizaje.

## Pruebas

`make check` corre `crystal tool format --check`, `crystal spec` (matemática del núcleo, variante, validación, página trilingüe, READMEs enlazados, gráfico determinista), la demo, diff del gráfico y build limpio.

## Licencia

MIT © 2026 allyxzs. Part of the ARA family (33xx · Living Math & Patterns).
