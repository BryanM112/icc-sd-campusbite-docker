# Decisiones de arquitectura (ADR)

Formato: contexto, decisión, alternativas, consecuencias y validación, siguiendo la estructura usada en la Práctica 01. El equipo debe revisar y asumir estas decisiones antes de la defensa.

## Decisiones

| ADR | Decisión | Escenarios de calidad relacionados |
|---|---|---|
| [ADR-001](1-api-rest-pedidos.md) | REST como interfaz de pedidos | Interoperabilidad, disponibilidad de atención |
| [ADR-002](2-xml-rpc-cocina.md) | XML-RPC para cocina | Concurrencia, fiabilidad |
| [ADR-003](3-sockets-tcp-caja.md) | TCP para caja | Integridad, fiabilidad |
| [ADR-004](ADR-004-postgresql.md) | Estado persistente en PostgreSQL | Persistencia, recuperación, idempotencia entre réplicas |
| [ADR-005](ADR-005-redes-proxy.md) | Nginx como único ingreso y redes separadas | Seguridad de red, mantenibilidad |
| [ADR-006](ADR-006-escalabilidad.md) | Escalado limitado por proceso y protocolo | Disponibilidad, consistencia, capacidad |

El diagrama y los puertos publicados están en [despliegue](../arquitectura/despliegue.md). Las validaciones están en [evidencias](../pruebas/dockerizacion/README.md).
