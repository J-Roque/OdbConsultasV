# Changelog

Formato basado en [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y
[versionado semantico](https://semver.org/lang/es/).

## [Sin publicar]

## [0.3.1] - 2026-12-13

### Cambiado
- README rediseñado: portada con banner, tabla de las siete fuentes, guía de inicio, ejemplo de respuesta de la API y diagrama de funcionamiento.

### Corregido
- Documentacion de arquitectura: las siete fuentes (3 implementadas, 4 parciales) en el texto y el diagrama.
- Documentacion de la API: `source` admite las siete fuentes y la tabla de `data` incluye SUTRAN, SAT, ATU y Callao.
- Documentacion de Scrapling y arquitectura: se listan los conectores de SUTRAN, SAT, ATU y Callao y se corrige que SUNARP "no hace OCR" (usa RapidOCR).
- Documentacion de MTC: valores reales de `capture.method` (`stealth_ocr` con `attempts`, `browser_api`, `browser_dom`).
- README: estado del SAT Lima, estructura de archivos y ejemplos de CLI de las fuentes parciales.
- SECURITY y CONTRIBUTING: excepcion `OBD_DEBUG_DIR`, limpieza completa de `.cache/` y pasos de version.
- `.env.example`: se agrega `OBD_PROXY_ROTATION` y `OBD_DEBUG_DIR` menciona tambien al Callao.
- Descripcion del campo `data` en OpenAPI: incluye SatData, AtuData y CallaoData.
- README y PLAN: se retiran PNP / DIROVE y SUNAT (no se van a implementar) y los estados "Excluido" y "Requiere datos adicionales".

## [0.3.0] - 2026-11-23

### Agregado
- Fuente `sat` (SAT de Lima, orden de captura) en modo stealth: sesion HTTP,
  captcha de imagen con OCR local y reintentos. Experimental (`implemented=false`):
  el parser es provisional hasta validarlo con una respuesta real.
- SUTRAN funciona en modo stealth: el conector pulsa Consultar y deja que el
  sitio obtenga su token de Turnstile (antes lo esperaba antes de pulsar y nunca
  llegaba). Validado con consultas reales sin documentos; sigue experimental
  hasta ver un caso con documentos.
- Fuente `atu` (infracciones de transporte de Lima y Callao) en modo stealth:
  el navegador busca por placa y lee la tabla o el aviso de la pasarela (la API
  del portal responde cifrada). Validada sin infracciones; experimental
  (`implemented=false`) hasta ver un caso con infracciones.
- Fuente `callao` (papeletas de transito del Callao) en modo stealth: sesion
  HTTP, captcha de 3 caracteres con OCR local y reintentos. Validada sin
  papeletas; experimental (`implemented=false`) hasta ver un caso con papeletas.
- `OBD_DEBUG_DIR` guarda el HTML crudo de la respuesta del SAT y del Callao para ajustar el parser.
- `docs/COBERTURA-APP.md`: fuentes que necesita la app ObdScanner y diferencias de contrato.

## [0.2.0] - 2026-11-23

### Seguridad
- La API exige `OBD_API_TOKEN` siempre (minimo 32 caracteres); sin token valido
  `/v1/*` responde 503 en vez de quedar abierta.
- Token comparado en tiempo constante.
- Limite de peticiones por IP (`OBD_API_RATE_LIMIT`) y de consultas simultaneas
  (`OBD_API_MAX_ACTIVE_JOBS`); responden 429 con `Retry-After`.
- `/docs`, `/redoc` y `/openapi.json` ocultos salvo `OBD_API_DOCS=1`.
- `POST /v1/queries/assisted` deshabilitado salvo `OBD_API_ASSISTED=1`.
- Cabeceras `Cache-Control: no-store`, `nosniff`, `no-referrer`; sin cabecera `Server`.
- Escaner de secretos en hook `pre-commit` y en CI (mas gitleaks).

### Agregado
- `obd-consultas token` genera un token aleatorio.
- `serve` lee `.env` (`--env-file`) y acepta `--ssl-certfile`/`--ssl-keyfile`.
- `.env.example`, `.gitattributes`, hooks en `.githooks/`, CI, plantilla de PR y Dependabot.
- `SECURITY.md`, `CHANGELOG.md` y Git Flow detallado en `CONTRIBUTING.md`.

### Cambiado
- SUTRAN marcado como experimental (`implemented=false`): el portal exige un
  token Turnstile que aun no se obtiene de forma desatendida.
- **Incompatible:** clientes de la API deben enviar `X-OBD-Token` tambien en loopback.

### Refactor
- `QueryService.run(source, plate, mode)` es la unica puerta de consulta; la CLI y la
  API ya no eligen conectores con `if source == ...`.
- Modos registrados en `bootstrap.RUNNERS` por `(fuente, modo)` con import diferido.
- Codigo comun de los conectores en `infrastructure/connector_common.py`
  (antes duplicado en SOAT, SUNARP, SUTRAN y MTC).
- `ruff` y `mypy` configurados en `pyproject.toml` y ejecutados en CI.

### Cambiado (API)
- Contrato tipado de `data` por fuente (`contracts.py`), publicado en `/openapi.json`
  y verificado en tests; `propietarios.valor` de SUNARP documentado como lista.
- `/v1/sources` incluye `modes` por fuente.
- Fuente no admitida en un modo: 422 con la lista de fuentes validas.
- `browser` en `/v1/queries/assisted` restringido a `msedge`, `chrome` o `chromium`.
- `create_app()` ya no acepta `stealth_runner`/`assisted_runner`: se inyecta un `QueryService`.

### Eliminado
- `SECURITY-REVIEW.md`, reemplazado por `SECURITY.md`.

## [0.1.0] - 2026-11-23

### Agregado
- Base del proyecto: conectores SOAT, SUNARP (TIVE + OCR), MTC (OCR de captcha)
  y SUTRAN experimental; CLI, API local con trabajos asincronos y documentacion por fuente.
