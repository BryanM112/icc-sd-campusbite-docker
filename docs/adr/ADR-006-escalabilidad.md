# ADR-006: Escalabilidad según el estado de cada mecanismo

**Estado:** Propuesto para revisión del equipo.  
**Participantes:** equipo CampusBite.  
**Fecha:** 29/11/2026.

## Contexto

REST se ejecuta en varias réplicas detrás de Nginx. El sistema también usa TCP hacia caja, XML-RPC hacia cocina y WebSockets para notificaciones. Cada uno conserva parte de su coordinación en memoria.

## Decisión

Escalar API REST con dos réplicas porque los pedidos/idempotencia se comparten mediante PostgreSQL. Mantener una instancia de caja, cocina y notificaciones en esta entrega. No declarar esos servicios horizontalmente escalables sin mover su idempotencia/estado a un almacén compartido y verificar afinidad de conexiones WebSocket.

## Alternativas consideradas

- **Una réplica de todo:** elimina inconsistencias locales, pero no demuestra tolerancia de API ni aprovecha REST sin estado local de pedidos.
- **Escalar todos los servicios:** aumenta capacidad, pero caja y cocina deduplican en memoria; dos instancias podrían procesar dos veces el mismo identificador. WebSocket mantiene conexiones/eventos en una instancia y no hay pub/sub compartido.
- **Escalar solo API:** es la opción seleccionada tras compartir el estado persistente de pedidos.

## Consecuencias

- Los GET y las claves de idempotencia funcionan entre réplicas, ya que consultan PostgreSQL.
- FastAPI `BackgroundTasks` no es una cola distribuida. Una réplica caída puede interrumpir una tarea que coordinaba TCP/RPC; el pedido mantiene el último estado confirmado en PostgreSQL.
- Las claves de operación de caja y de cocina siguen en memoria; se dejan como una instancia cada una para evitar duplicación por balanceo.
- El WebSocket se deja como una réplica: aumentar instancias requeriría compartir eventos y resolver el enrutamiento de conexiones activas.

## Escenarios de calidad

**Disponibilidad REST:** al detener una réplica, Nginx continúa usando la saludable.  
**Consistencia:** un pedido creado por una réplica se consulta desde la otra.  
**Fiabilidad de pedido en vuelo:** al detener la réplica que ejecuta la tarea, puede quedar un estado intermedio; esta limitación debe medirse y explicarse.

## Validación

En una ejecución con PostgreSQL, veinte consultas devolvieron 200 con `X-Backend` mostrando las IP de ambas réplicas. Al detener una API, veinte lecturas siguieron respondiendo 200 y un POST nuevo respondió 202 desde la instancia superviviente. La prueba de caída abrupta y reinicio automático quedó pendiente porque Docker Desktop perdió el pipe del motor. Ver `docs/pruebas/dockerizacion/README.md` y repetir desde clon limpio.
