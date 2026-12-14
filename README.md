# CUE Digital — el cuaderno de campo

**Cuaderno de campo digital para agricultores de Castilla y León: registra lo que la ley obliga (tratamientos, abonos, análisis) en un lenguaje que se entiende, pensado para quien no sabe de informática.**

<img src="docs/capturas/01-hoy.png" alt="Pantalla de inicio «¿Qué has hecho hoy?»" width="820" />

## Qué es

CUE Digital es el cuaderno de campo que sustituye al papel. Recoge, en un ordenador o en el móvil, lo que el agricultor debe registrar por ley: qué producto ha echado, cuánto abono, qué análisis tiene, qué ha vendido. Los datos se guardan en su propio ordenador (SQLite por defecto), sin servidor ni cuenta en la nube.

Está pensado para un agricultor que no sabe de informática: seis botones en la pantalla de inicio, una pregunta por pantalla, letra grande, sin jerga, y funciona sin cobertura. Es un **prototipo en desarrollo**: funciona en local, pero todavía no manda el cuaderno a la Junta (ver «Estado y límites»).

## Capturas

| Inicio | El cuaderno | Las tierras en el mapa |
|---|---|---|
| <img src="docs/capturas/390-hoy.png" alt="Inicio: seis botones y un botón grande" width="250" /> | <img src="docs/capturas/390-cuaderno.png" alt="El cuaderno con los apuntes" width="250" /> | <img src="docs/capturas/390-tierras.png" alt="Parcela elegida tocándola en el mapa" width="250" /> |

## Qué obliga la ley

| Obligación | Desde |
|---|---|
| Registro de **abonos** | 01/01/2026 |
| **Plan de abonado** | 01/09/2026 |
| Registro **electrónico** de productos aplicados | 01/01/2027 |
| El registro de tratamientos **en papel deja de valer** | 31/12/2026 |

Y lo que **no** obliga (aunque se confunde): mandar el cuaderno a la Junta es **voluntario**, y se puede usar un programa propio que cumpla el anexo II. Todo está comprobado artículo por artículo, con comillas literales y enlaces al BOE, en [`docs/LO_QUE_OBLIGA_LA_LEY.md`](docs/LO_QUE_OBLIGA_LA_LEY.md).

## Arrancar

```bash
cd backend
python -m venv ../.venv
../.venv/Scripts/python.exe -m pip install -r requirements.txt   # Windows
../.venv/Scripts/python.exe -m uvicorn app.main:app --reload
```

- La aplicación: <http://127.0.0.1:8000>
- Documentación de la API: <http://127.0.0.1:8000/docs>

Por defecto usa SQLite (`cuedigital.db`), así que **no hace falta levantar nada más**.

## Qué puedes hacer

- Apuntar **tratamientos, abonos, labores, riegos y cosechas**, con avisos de dosis, plazos y vigencias.
- Traer las **parcelas desde el SIGPAC** por su referencia o tocándolas en el mapa.
- **Traer las tierras del cuaderno de la Junta** (Cuecyl) sin teclearlas.
- Hacer el **plan de abono** del año y ver si se está cumpliendo.
- Guardar los **análisis de laboratorio** y las **facturas** (haciéndoles una foto).
- **Firmar el cuaderno** con AutoFirma y **descargarlo relleno** con las 25 hojas de la Junta.
- **Corregir y anular** cualquier apunte sin que desaparezca el rastro.

El detalle de cada función está en [`docs/MANUAL_DEL_CUADERNO.md`](docs/MANUAL_DEL_CUADERNO.md).

## Pruebas

```bash
cd backend
../.venv/Scripts/python.exe -m pytest          # 5524 tests
node --test "tests_js/*.test.js"               # 1143 tests
../.venv/Scripts/python.exe scripts/humo.py http://127.0.0.1:8000   # recorrido contra un servidor de verdad
```

## Estado y límites

- **Hecho:** registro de tratamientos, abonos, análisis, ventas, plan de abonado, parcelas por SIGPAC, importación del cuaderno de la Junta, lectura de facturas, firma del cuaderno y generación del cuaderno relleno.
- **Pendiente:** el volcado oficial a la Junta por el Interfaz Único de Web Services (IUWS) — lo que falta es el alta oficial y los valores de los catálogos de FEGA, no el programa —, la comprobación criptográfica completa de la firma y probarlo con tres agricultores reales.
- **No verificado:** el cuaderno no se ha presentado ante ninguna administración. Es una herramienta que el agricultor debe validar con su oficina agraria o su asesor.

La lista completa, sección por sección, está en [`docs/LO_QUE_PIDE_LA_JUNTA.md`](docs/LO_QUE_PIDE_LA_JUNTA.md).

## Documentación

- [`docs/MANUAL_DEL_CUADERNO.md`](docs/MANUAL_DEL_CUADERNO.md) — el manual completo, función por función.
- [`docs/LO_QUE_OBLIGA_LA_LEY.md`](docs/LO_QUE_OBLIGA_LA_LEY.md) — qué obliga la ley y qué no, con enlaces al BOE.
- [`docs/LO_QUE_PIDE_LA_JUNTA.md`](docs/LO_QUE_PIDE_LA_JUNTA.md) — lo que falta para cumplir, sección por sección.
- [`docs/`](docs/) — el resto: SIGPAC, IUWS, facturas, React, diseño…

## Licencia

Este repositorio **no tiene fichero `LICENSE`**: no puede darse por licenciado. Si quieres usarlo o reutilizarlo, pregúntale antes al autor.

## Presentación

[Ficha de presentación en el portfolio](https://davidperezvelasco.github.io/proyectos/cue-digital/)
