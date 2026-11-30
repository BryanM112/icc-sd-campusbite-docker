# CampusBite

Sistema distribuido de pedidos de cafetería. La web entra por Nginx, que enruta REST a dos o más réplicas de FastAPI y WebSockets al servicio de notificaciones. La API coordina caja TCP y cocina XML-RPC; PostgreSQL conserva pedidos e idempotencia.

## Requisitos

- Docker Desktop actualizado con Docker Compose v2.
- Git.

## Arranque

Desde la raíz del clon, ejecuta un único comando:

```bash
docker compose up --build -d
```

Compose usa valores locales de demostración si no existe `.env`. Para personalizar puertos, réplicas o credenciales, copia `.env.example` a `.env` y edítalo antes del arranque. `.env` está excluido de Git.

Abre <http://localhost:8080>. Es el único puerto publicado; API, PostgreSQL, caja, cocina y notificaciones permanecen en la red interna. Las rutas `/api/...` y `/ws/pedidos/...` pasan por Nginx.

## Operación

```bash
docker compose ps
docker compose logs -f
docker compose down
```

`docker compose down` conserva el volumen `postgres_data`; los pedidos permanecen después de volver a levantar. Para borrar expresamente los datos de demostración: `docker compose down -v`.

Escalar la API (Compose recrea el servicio con el número solicitado):

```bash
docker compose up -d --scale api=3
```

## Arquitectura y validación

- [Diagrama de despliegue](docs/arquitectura/despliegue.md)
- [ADR de despliegue](docs/adr/README.md)
- [Evidencias y procedimiento de validación](docs/pruebas/dockerizacion/README.md)
- [Bitácora de uso de IA](docs/bitacora_ia.md)

Cada servicio propio tiene Dockerfile, imagen base con versión fija, usuario no root y `.dockerignore`. Las réplicas REST comparten PostgreSQL. La disponibilidad de las conexiones se expresa con healthchecks, `depends_on: condition: service_healthy` y `restart: unless-stopped`.

La solución conserva una limitación del diseño de la práctica: el procesamiento en segundo plano de FastAPI y los registros/idempotencia de caja, cocina y eventos WebSocket siguen siendo locales a cada proceso. PostgreSQL persiste el estado del pedido, pero no convierte los mecanismos de comunicación en una cola durable. Revisar el ADR de escalabilidad y las evidencias antes de una defensa.

## Pruebas locales

```bash
python -m pytest pruebas/ -v
```

Las pruebas de módulo pueden ejecutarse sin Docker y usan el almacenamiento en memoria si `DATABASE_URL` no está definido. El despliegue Compose configura PostgreSQL automáticamente.
