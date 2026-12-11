<div align="center">

<img src="docs/assets/banner.svg" alt="OBD Consultas: una placa, siete portales públicos del Perú, una sola API" width="1000">

**Una placa, siete portales, una sola API.**

Backend local en Python que consulta portales públicos del Perú por placa<br />
y devuelve una respuesta JSON tipada, desde la consola o por HTTP.

[![CI](https://github.com/J-Roque/OdbConsultasV/actions/workflows/ci.yml/badge.svg)](https://github.com/J-Roque/OdbConsultasV/actions/workflows/ci.yml)
![Python 3.11+](https://img.shields.io/badge/python-3.11%2B-3776AB?logo=python&logoColor=white)
![FastAPI](https://img.shields.io/badge/API-FastAPI-009688?logo=fastapi&logoColor=white)
![Versión 0.3.0](https://img.shields.io/badge/versi%C3%B3n-0.3.0-blue)

[Qué consulta](#qué-consulta) · [Empezar](#empezar) · [API](#api-local) · [Cómo funciona](#cómo-funciona) · [Documentación](#documentación)

</div>

## Qué hace

Cada entidad publica sus datos en un portal distinto, con su propio formulario y
su propia verificación. OBD Consultas pone un conector delante de cada uno y
entrega siempre el mismo contrato de resultado.

- **Sin intervención.** Navegador sigiloso, HTTP y OCR local según el portal.
- **Todo corre en tu PC.** Los captchas de imagen se leen con OCR local, sin servicios externos de resolución.
- **No inventa respuestas.** Un bloqueo, un error o una página desconocida nunca se informan como «sin resultados».
- **Pensado para una app.** Es el backend previsto para [ObdScanner](docs/COBERTURA-APP.md), con trabajos asíncronos y autenticación por token.

## Qué consulta

| Fuente | `source` | Qué entrega | Estado |
|---|---|---|---|
| APESEG | `soat` | SOAT: vigencia y aseguradora | ✅ Implementado |
| SUNARP | `sunarp` | Propietarios, datos técnicos, tarjeta TIVE y alerta de robo | ✅ Implementado |
| MTC | `mtc` | Revisión técnica y vigencias CITV | ✅ Implementado |
| SUTRAN | `sutran` | Récord de infracciones en carreteras | 🟡 Parcial |
| SAT de Lima | `sat` | Orden de captura | 🟡 Parcial |
| ATU | `atu` | Infracciones de transporte de Lima y Callao | 🟡 Parcial |
| Callao | `callao` | Papeletas de tránsito | 🟡 Parcial |

> **Parcial** significa que la consulta funciona, pero solo se ha validado con
> placas sin resultados. Los campos de un registro encontrado son provisionales.

<details>
<summary><b>Fuentes por validar</b></summary>

<br />

SBS, AAP, INFOGAS / FISE, papeletas del SAT de Lima e historial de SUNARP.
El inventario y el orden sugerido están en [PLAN.md](docs/PLAN.md).

</details>

## Empezar

Necesitas Windows con PowerShell, Python 3.11 o superior y [uv](https://docs.astral.sh/uv/).

```powershell
git clone https://github.com/J-Roque/OdbConsultasV.git
```

```powershell
cd OdbConsultasV
```

```powershell
uv sync --extra dev
```

```powershell
uv run obd-consultas install-browsers
```

Tu primera consulta (cambia `ABC123` por la placa):

```powershell
uv run obd-consultas query soat ABC123 --stealth --timeout 180
```

El comando devuelve JSON y sale con código 1 cuando el resultado no es `success`.

## API local

La API exige token **siempre**, también en `127.0.0.1`. Configúralo una vez:

```powershell
Copy-Item .env.example .env
```

```powershell
uv run obd-consultas token
```

Pega el valor en `OBD_API_TOKEN` dentro de `.env` y arranca el servidor:

```powershell
uv run obd-consultas serve
```

Las consultas reales son trabajos asíncronos: se crea el trabajo y se pregunta
por él hasta que `state` sea `done`.

```powershell
$headers = @{ 'X-OBD-Token' = $env:OBD_API_TOKEN }
$body = @{ source = 'sunarp'; plate = 'ABC123'; timeout = 180 } | ConvertTo-Json
$job = Invoke-RestMethod http://127.0.0.1:8000/v1/queries/stealth -Method Post -Headers $headers -ContentType 'application/json' -Body $body
Invoke-RestMethod "http://127.0.0.1:8000$($job.poll_url)" -Headers $headers
```

> `$env:OBD_API_TOKEN` debe existir en la consola que hace la petición; `serve`
> lee `.env`, pero PowerShell no.

Así se ve un trabajo terminado:

```jsonc
{
  "job_id": "…",
  "state": "done",            // pending → running → done
  "result": {
    "source": "atu",
    "plate": "ABC123",
    "status": "not_found",
    "source_url": "…",
    "message": "La ATU no registra infracciones para esta placa.",
    "data": { },              // según la fuente y el estado
    "queried_at": "…"
  }
}
```

| Método y ruta | Para qué |
|---|---|
| `GET /health` | Saber si el servidor responde (sin token) |
| `GET /v1/sources` | Fuentes y modos disponibles |
| `POST /v1/queries/stealth` | Crear una consulta real |
| `GET /v1/jobs/{job_id}` | Estado y resultado del trabajo |
| `POST /v1/queries` | Solo valida; no consulta portales |
| `POST /v1/queries/assisted` | Navegador visible (requiere `OBD_API_ASSISTED=1`) |

| `status` | Significado |
|---|---|
| `success` | Hay datos |
| `not_found` | El portal confirmó que no hay registros |
| `requires_interaction` | El portal pide una acción manual |
| `unavailable` | El portal no respondió o bloqueó la consulta |
| `parse_error` | La respuesta no tiene el formato esperado |
| `not_implemented` | Fuente sin conector |

Contrato completo, ejemplo en Kotlin y configuración para un teléfono:
[API.md](docs/API.md). Para exponer la API en tu red usa `--host 0.0.0.0` con
`--ssl-certfile` y `--ssl-keyfile`; sin ellos viaja sin cifrar.

## Cómo funciona

```mermaid
flowchart LR
    C["CLI o app"] --> A["API FastAPI<br/>token y límite"]
    A --> S["Servicio de consultas"]
    S --> N["Navegador sigiloso<br/>SOAT · SUNARP · SUTRAN · ATU"]
    S --> H["HTTP + OCR local<br/>MTC · SAT · Callao"]
    N --> P["Portales públicos"]
    H --> P
    P --> R["Resultado tipado"]
```

1. **Pides** una fuente y una placa.
2. **El conector** abre el portal y completa su formulario.
3. **Lee** la respuesta: API del portal, página visible o imagen con OCR.
4. **Recibes** el mismo contrato para todas las fuentes.

## Línea de comandos

```powershell
uv run obd-consultas sources
```

```powershell
uv run obd-consultas query mtc ABC123 --stealth
```

```powershell
uv run obd-consultas inspect soat --list
```

```powershell
uv run obd-consultas extract "https://ejemplo.gob.pe/consulta" portal.md --stealth
```

<details>
<summary><b>Opciones y modo asistido</b></summary>

<br />

- `--show-browser`, `--real-chrome`, `--profile DIR` y `--proxy URL` ajustan el navegador sigiloso.
- Los proxies también se configuran con `OBD_PROXY_URL` u `OBD_PROXY_ROTATION`.
- `--interactive` (solo `soat` y `mtc`) abre un navegador visible para completar la verificación a mano. No guarda cookies ni tokens en disco.
- `extract` sirve para investigar un portal antes de escribir su conector. Ver [Scrapling](docs/SCRAPLING.md).
- `import-soat` normaliza una captura guardada sin hacer una consulta nueva. Ver [SOAT.md](docs/SOAT.md).

</details>

## Documentación

| Tema | Documento |
|---|---|
| Contrato HTTP y uso desde un APK | [API.md](docs/API.md) |
| Decisiones y flujo | [ARQUITECTURA.md](docs/ARQUITECTURA.md) |
| Motor de scraping | [SCRAPLING.md](docs/SCRAPLING.md) |
| Fuentes y hoja de ruta | [PLAN.md](docs/PLAN.md) |
| Cobertura de la app ObdScanner | [COBERTURA-APP.md](docs/COBERTURA-APP.md) |
| Por portal | [SOAT](docs/SOAT.md) · [SUNARP](docs/SUNARP.md) · [MTC](docs/MTC.md) · [SUTRAN](docs/SUTRAN.md) · [SAT](docs/SAT.md) · [ATU](docs/ATU.md) · [Callao](docs/CALLAO.md) |
| Historial de versiones | [CHANGELOG.md](CHANGELOG.md) |

<details>
<summary><b>Estructura del proyecto</b></summary>

<br />

```text
src/obd_consultas/
  api/              Rutas HTTP, OpenAPI, token y límite de peticiones
  application/      Validación y ejecución de consultas
  domain/           Placas, fuentes, estados y contrato de resultado
  providers/        Un parser por fuente y el catálogo
  infrastructure/   Navegadores, HTTP, OCR y extracción
  contracts.py      Forma de `data` por fuente
  cli.py            Comandos de consola
  bootstrap.py      Ensambla servicio y conectores
tests/              Pruebas
scripts/            Escáner de secretos
docs/               Evidencia y contratos
```

</details>

## Contribuir

El repositorio usa Git Flow y pull requests con CI (secretos, lint y pruebas).
Activa los hooks tras clonar:

```powershell
git config core.hooksPath .githooks
```

```powershell
uv run --extra dev python -m unittest discover -s tests -v
```

Convenciones y checklist en [CONTRIBUTING.md](CONTRIBUTING.md). Reporta
vulnerabilidades según [SECURITY.md](SECURITY.md).

## Uso responsable

Proyecto independiente y de uso personal, sin relación con las entidades que
publican los portales. Las respuestas pueden incluir datos personales: consulta
solo con un motivo legítimo, no los publiques y respeta los términos de cada
portal. Ver [SECURITY.md](SECURITY.md).
