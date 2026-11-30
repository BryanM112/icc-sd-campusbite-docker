# ADR-005: Proxy como único ingreso y redes privadas

**Estado:** Propuesto para revisión del equipo.  
**Participantes:** equipo CampusBite.  
**Fecha:** 29/11/2026.

## Contexto

La aplicación necesita una URL única y los servicios internos usan REST, TCP, XML-RPC y WebSocket. Publicar cada puerto facilitaría pruebas locales, pero permitiría saltarse el proxy y expondría dependencias internas.

## Decisión

Publicar únicamente Nginx (`WEB_PORT`, por defecto 8080). Nginx enruta `/api/` a API y `/ws/pedidos/` a notificaciones. Nginx se conecta a `frontend` y `backend`; los servicios y PostgreSQL se conectan a `backend`, configurada como `internal: true`. No se mapean puertos host para API, PostgreSQL, caja, cocina ni notificaciones.

## Alternativas consideradas

- **Publicar todos los puertos:** simplifica diagnósticos, pero amplía innecesariamente la superficie accesible.
- **Una sola red:** reduce configuración, pero cualquier contenedor conectado podría acceder a todos los servicios.
- **Nginx con frontend/backend:** mantiene un único ingreso y da conectividad interna solo a los componentes que la necesitan.

## Consecuencias

- El navegador utiliza mismo origen para REST y WebSocket.
- Los puertos internos solo existen en la red Docker; para inspección se usan `docker compose exec`/logs.
- Nginx es puente entre redes. Su caída interrumpe el acceso externo, aunque los servicios internos sigan vivos.
- La topología es apropiada para el laboratorio local, no sustituye controles de autenticación o TLS en producción.

## Escenarios de calidad

**Seguridad de red:** una conexión desde el host a `localhost:5432`, `:9001`, `:9002` y `:9003` no debe establecerse.  
**Disponibilidad de acceso:** una petición al puerto publicado debe alcanzar el servicio correcto a través de Nginx.

## Validación

El registro de comandos, resultados y salidas se mantiene en `docs/pruebas/dockerizacion/README.md`.
