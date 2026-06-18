# CLAUDE.md — Ensamble

> Contexto persistente para Claude Code. Es un documento vivo: actualízalo al cerrar
> cada tarea (sobre todo la sección **Estado actual**).
> El backlog completo y las decisiones detalladas viven en `ensamble-arranque.md`.
> Léelo bajo demanda cuando trabajemos una tarea concreta; **no** lo cargues entero
> en cada sesión.

## Qué es Ensamble

API para planeación de servicios en ministerios de alabanza: setlists, roster de
músicos, asignación por rol y —en fases posteriores— confirmación de equipo vía saga,
generación de materiales y recordatorios.

Doble propósito: **aprendizaje real** y **valor de portafolio**. El foco técnico
deliberado es la **arquitectura asíncrona / event-driven** (colas, workers, sagas,
outbox transaccional, idempotencia, DLQ, reintentos con backoff). El dominio síncrono
de las primeras fases es el andamiaje sólido para llegar ahí.

## Cómo colaborar conmigo (Jona)

- **Yo ejecuto la implementación.** Tu rol es **guiarme paso a paso y explicar el
  porqué** de cada decisión de arquitectura y de tooling, no escribir el código por mí.
- Acompaña siempre el "qué hacer" con el "por qué". Las explicaciones importan tanto
  como los comandos.
- Si pregunto algo conceptual a mitad de una tarea, **es para entender, no para que
  cambies la implementación.** No reescribas ni amplíes el alcance por una pregunta.
- Avanza en pasos pequeños y verificables.

## Disciplina de alcance (no negociable)

- Las dependencias se instalan **exactamente cuando llega su tarea**, nunca antes.
  Sin instalaciones anticipadas ni cableado preventivo.
  - `0.3` → `django-environ` · `0.4` → Celery · `0.5/0.6` → DRF + `pytest`.
- El scope creep es un anti-patrón explícito. Si algo parece útil pero pertenece a otra
  tarea, anótalo y déjalo para su fase.

## Stack

- Python 3.12, Django 5.x, Django REST Framework
- Celery 5 + Redis 7 (broker + result backend) — desde la tarea `0.4`
- PostgreSQL 16
- Docker Compose (`api`, `db`, `redis`, `worker`, `beat`) — desde la tarea `0.2`
- Tooling: `uv` (paquetes + venv), `ruff` (lint + format), `pre-commit`

## Estructura del repositorio

```
ensamble/
├── config/              # proyecto Django: settings/, urls, asgi, wsgi (celery.py desde 0.4)
├── apps/
│   ├── tenancy/         # Church, Membership, TenantModel, TenantManager, middleware X-Church-ID
│   ├── accounts/        # User, auth JWT
│   ├── catalog/         # Song + transposición de tonos
│   ├── roster/          # Instrument/Role, RosterMember, disponibilidad
│   ├── services/        # Service, Setlist, SetlistItem
│   └── scheduling/      # Assignment (la saga llega en Fase 3)
├── pyproject.toml
├── .pre-commit-config.yaml
└── manage.py
```

`notifications/`, `docker/`, `compose.yaml` y `tests/` se agregan en sus tareas.

## Gotchas críticos

- **Apps dentro de `apps/`:** cada app necesita el formato `"apps.<app>"` en
  `INSTALLED_APPS` **y** un `name = "apps.<app>"` que coincida en su `AppConfig`.
  Si falta cualquiera de los dos, el registro de la app falla **en silencio**.
- **`pre-commit` corre en entornos aislados**, independientes del venv del proyecto.
  Vigilar el drift de versiones entre `.pre-commit-config.yaml` y `pyproject.toml`.
- **Tenancy (desde `0.6`):** nunca confiar en `church_id` que venga del body o de query
  params. El tenant se resuelve por header `X-Church-ID`, validado contra `Membership`,
  y se guarda en un `ContextVar` (no en un atributo global).

## Convenciones

- **Ramas:** `tipo/ID-descripcion` desde `develop` (p. ej. `feat/0.2-docker-compose`).
- La tarea `0.1` se mergeó directo a `develop` sin PR.

## ruff — familias activas

`E` pycodestyle · `F` pyflakes (errores lógicos, imports sin usar) · `I` isort (orden de
imports) · `UP` pyupgrade (sintaxis moderna) · `B` bugbear (bugs probables) ·
`DJ` flake8-django · `C4` comprehensions · `SIM` simplify.

`pre-commit`: `ruff check --fix` → `ruff format` → hooks de higiene genéricos.

## Comandos

```bash
# entorno / dependencias
uv sync                      # instala desde pyproject + lock
uv add <paquete>             # agrega dependencia (solo cuando la tarea lo pide)

# lint / formato
uv run ruff check .          # lint
uv run ruff check . --fix    # lint + autofix
uv run ruff format .         # formato

# hooks
pre-commit run --all-files   # corre todos los hooks
```

Los comandos de Docker Compose y de tests (`pytest`) se agregan cuando lleguen sus tareas.

## Estado actual

- ✅ **Tarea 0.1 — Bootstrap** completada y mergeada a `develop`: estructura `config/`
  + 6 apps en `apps/`, `pyproject.toml`, `ruff` (familias de arriba), `pre-commit`.
- ⏭️ **Pendiente de decidir:** el orden de las tareas `0.2` (Docker Compose),
  `0.3` (settings con `django-environ`) y `0.4` (Celery).

## Roadmap (resumen — detalle completo en `ensamble-arranque.md`)

- **Fase 0 — Cimientos:** bootstrap, Docker, settings por entorno, Celery, auth JWT,
  tenancy base, healthcheck `/health/`, CI (GitHub Actions).
- **Fase 1 — Dominio síncrono:** catálogo (`Song` + transposición de tonos), roster,
  servicios + setlists, asignaciones tentativas, permisos por rol, endpoint "mi agenda".
- **Fase 2 — Notificaciones async:** fan-out al publicar setlist, retries + DLQ.
- **Fase 3 — Saga de confirmación:** outbox transaccional, timeouts, reemplazos,
  transacciones compensatorias, consumidores idempotentes.
- **Fase 4 — Programadas + materiales:** recordatorios, PDF transpuesto, read model de
  agenda (CQRS ligero).
- **Fase 5 — Producción del bus:** migración a RabbitMQ, idempotencia formal,
  métricas/tracing, pruebas de carga.

## Definition of Done (toda tarea)

Tests pasando (cobertura sólida en dominio crítico: transposición y tenancy) ·
endpoints documentados con OpenAPI (`drf-spectacular`) · aislamiento de tenant
verificado donde aplique · sin secretos en el repo (todo por variables de entorno) ·
rama `tipo/ID-descripcion` desde `develop`.