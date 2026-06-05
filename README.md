# Data Systems Course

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
