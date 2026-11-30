# ADR-004: Persistencia compartida de pedidos en PostgreSQL

**Estado:** Propuesto para revisión del equipo.  
**Participantes:** equipo CampusBite.  
**Fecha:** 29/11/2026.

## Contexto

Las réplicas REST guardaban pedidos y claves idempotentes en diccionarios locales. Una consulta que llegaba a otra réplica devolvía 404, y reiniciar el servicio borraba los pedidos. El escenario de calidad exige que el estado sobreviva a reinicios y sea visible desde cualquier réplica.

## Decisión

Usar PostgreSQL 17.6 en un contenedor propio, con volumen nombrado `postgres_data`. Cada pedido y su clave de idempotencia se guardan en una tabla compartida; el estado del pedido se actualiza allí. `DB_HOST`, `DB_PORT`, `DB_NAME`, `DB_USER` y `DB_PASSWORD` configuran la conexión de la API; `POSTGRES_*` inicializa el contenedor.

## Alternativas consideradas

- **Memoria por réplica:** sencilla, pero diverge entre réplicas y se pierde al reiniciar.
- **SQLite en archivo:** persistente si se monta volumen, pero compartir un archivo local entre procesos/contenedores no proporciona el mismo servicio de base central y concurrencia.
- **PostgreSQL:** servicio independiente, transacciones y restricciones únicas para idempotencia; añade un contenedor y requiere credenciales/volumen.

## Consecuencias

- Las réplicas leen y actualizan el mismo pedido. La restricción `UNIQUE` sobre la clave de idempotencia coordina solicitudes concurrentes.
- `docker compose down` mantiene los datos en `postgres_data`; `down -v` los elimina.
- PostgreSQL no es accesible desde el host porque no publica puertos.
- El esquema se crea al arrancar API; el endpoint de salud de API indica proceso disponible, mientras Compose espera el healthcheck de PostgreSQL antes de iniciar.
- El procesamiento en segundo plano sigue en memoria. Un pedido que se detenga entre persistencia y finalización conserva su último estado, pero no hay una cola durable que garantice reanudarlo.

## Escenarios de calidad

1. **Persistencia:** después de crear un pedido y ejecutar `docker compose down` seguido de `up`, GET por su UUID devuelve el pedido.
2. **Consistencia entre réplicas:** crear en una instancia y consultar por otra devuelve el mismo pedido; repetir la clave devuelve el original y no duplica.
3. **Recuperación:** al reiniciar API se conserva el pedido, aunque el avance de una tarea en vuelo puede quedar interrumpido.

## Validación

En la ejecución registrada en `docs/pruebas/dockerizacion/README.md`, el mismo UUID devolvió HTTP 200 después de `docker compose down` y `docker compose up -d`. También se leyó el pedido por ambas réplicas durante veinte consultas. El equipo debe repetir y guardar capturas en un clon limpio.
