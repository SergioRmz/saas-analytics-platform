# SaaS Analytics Platform

PostgreSQL-based analytics platform for a SaaS-style business. The project models, stores, queries,
validates, optimizes, documents, and explains business data with SQL, data engineering practices,
and responsible AI-assisted development.

The repository is intended to read as a technical portfolio project: business context, data model
decisions, metric definitions, validation steps, performance evidence, and AI usage must be
documented as capabilities are added.

## Base de datos local

El proyecto incluye una base PostgreSQL para desarrollo local usando Docker Compose.

- Imagen: `postgres:18.4`
- Servicio: `postgres`
- Host local: `127.0.0.1`
- Puerto: `5432`
- Base de datos por defecto: `data_systems`
- Configuracion local: `.env`
- Plantilla de configuracion: `.env.example`

Levantar la base:

```bash
docker compose up -d postgres
```

Verificar el estado:

```bash
docker compose ps
```

Detener los servicios:

```bash
docker compose down
```

Los datos se guardan en el volumen Docker `postgres_data`. Para borrar tambien los datos locales:

```bash
docker compose down -v
```

## Credenciales

Las credenciales reales estan en `.env`, que esta ignorado por Git. No subas ese archivo al repositorio.

## Desarrollo guiado por especificaciones

El proyecto usa GitHub Spec Kit con OpenCode para trabajar con especificaciones antes de implementar cambios no triviales.

- Guia del flujo: `docs/spec-driven-development.md`
- Constitucion del proyecto: `.specify/memory/constitution.md`
- Decisiones tecnicas: `docs/decisions/`
- Definiciones de metricas: `docs/metrics/`
- Registro de trabajo asistido por IA: `docs/ai_logs/`
- Comandos OpenCode: `/speckit.constitution`, `/speckit.specify`, `/speckit.clarify`, `/speckit.plan`, `/speckit.tasks`, `/speckit.analyze`, `/speckit.implement`
- Convencion de ramas: `###-nombre-de-feature` usando numeracion secuencial, por ejemplo `001-add-revenue-metrics`

Antes de abrir un PR, referencia el directorio `specs/[###-feature-name]/`, documenta comandos de verificacion y completa la plantilla de pull request en `.github/PULL_REQUEST_TEMPLATE.md`.
