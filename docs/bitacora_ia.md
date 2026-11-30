# Bitácora de uso de IA

Este documento registra las consultas y el trabajo realizado con apoyo de herramientas de inteligencia artificial durante la práctica de Sistemas Distribuidos. El equipo es responsable de revisar y validar las decisiones y el código antes de integrarlos.

## Registro de intervenciones

| Fecha | Integrante | Herramienta de IA | Consulta realizada | Respuesta recibida | Decisión del equipo | Archivos o fragmentos afectados |
|---|---|---|---|---|---|---|
| 2026-11-12 | Codex | Codex | Preparar la estructura inicial, revisar `.gitignore`, dependencias y documentación; registrar esta intervención sin implementar los servicios. | Se revisó el estado del repositorio y se prepararon README, dependencias y documentación inicial; los cuatro mecanismos siguen pendientes. | Pendiente de revisión por el equipo antes del primer commit. | `README.md`, `requirements.txt`, `docs/arquitectura/README.md`, `docs/adr/README.md`, `docs/pruebas/README.md`, `docs/bitacora_ia.md` |
| 2026-11-14 | Mateo | ChatGPT | Apoyo para diseñar e implementar el módulo REST, pruebas y documentación. | Se proporcionaron explicaciones, propuestas de código, procedimientos de configuración y casos de prueba. También se analizaron y corrigieron errores encontrados durante el desarrollo. | El integrante revisó e incorporó las propuestas, ejecutó las pruebas localmente y comprobó los resultados. Se reportaron 29 pruebas PASSED. La integración real con los servicios externos permanece pendiente. | `api/main.py`, `api/modelos.py`, `api/almacen.py`, `api/configuracion.py`, `api/servicios.py`, `api/coordinador.py`, `api/notificaciones_cliente.py`, `pruebas/`, `docs/arquitectura/api-rest.md`, `docs/pruebas/README.md` |
| 2026-11-15 | Sebastián | ChatGPT | Consulta sobre el manejo de concurrencia e idempotencia en la librería xmlrpc.server de Python, manteniendo el estándar de UUIDs. | Documentación técnica resumida sobre el manejo de estados y excepciones en XML-RPC. | Se construyó la lógica del servidor RPC aplicando las prácticas recomendadas. Se pasaron 17 pruebas locales del módulo. | `cocina/servidor_rpc.py`, `cocina/cliente_rpc.py`, `pruebas/test_rpc_cocina.py` |
| 2026-11-15 | Sebastián | ChatGPT | Depuración de un error ModuleNotFoundError con FastAPI/Pydantic al ejecutar las pruebas en pytest en entorno Windows. | Diagnóstico del aislamiento del entorno virtual e instrucciones para regenerar el .venv. | Se purgó y reconfiguró el entorno virtual local. Las 46 pruebas generales ejecutaron exitosamente. | Entorno virtual local `.venv/`, guía para realización de pruebas del proyecto. |
| 2026-11-15 | Josué | ChatGPT | Revisar las ramas y usar el mensaje REST existente como referencia para proponer el protocolo TCP, sus validaciones y casos de prueba. | Codex preparó una primera propuesta para `protocolo.py`, `comprobantes.py`, `servidor_tcp.py`. | La propuesta usa el formato que construye `api/servicios.py`. | `docs/arquitectura/contratos-comunicacion.md`, `docs/arquitectura/tcp-caja.md`, `docs/pruebas/tcp-2026-11-15.md` |
| 2026-11-15 | Bryan | ChatGPT | Solicitar orientación para implementar el servicio WebSocket y comunicarlo con la API REST del sistema de cafetería. | Se proporcionaron explicaciones y propuestas de código para conexiones por UUID. | El integrante adaptó la implementación a los contratos de comunicación del proyecto. | `notificaciones/main.py`, `web/index.html` |
| 2026-11-15 | Bryan | ChatGPT | Consultar cómo manejar las desconexiones de estudiantes y recuperar el estado de los pedidos. | Se propuso almacenar el último evento y consultar la API REST cuando el servidor WebSocket pierde la información en memoria. | Se implementó la recuperación del estado y se verificó que un pedido podía volver a mostrar el estado del pedido después de reiniciar WebSocket. | `notificaciones/main.py` |




## Registro de intervenciones — Práctica de Dockerización

| Fecha | Integrante | Herramienta | Consulta realizada | Respuesta recibida | Decisión y resultado | Archivos afectados |
|---|---|---|---|---|---|---|
| 2026-11-28 | Bryan | ChatGPT | Configuración de Docker Compose, Nginx, redes y healthchecks. | Utilizar redes privadas, variables de entorno y un proxy inverso como único punto de entrada. | Se comprobó la comunicación entre los cuatro mecanismos y el aislamiento de los servicios internos. | `docker-compose.yml`, `.env.example`, `web/nginx.conf`, `web/app.js`. |
| 2026-11-28 | Bryan | ChatGPT | Escalabilidad de REST y almacenamiento en memoria. | Levantar dos réplicas y consultar repetidamente el mismo pedido. | Se obtuvieron 10 respuestas HTTP 200 y 10 respuestas HTTP 404, justificando la necesidad de una base de datos compartida. | `docker-compose.yml`, evidencias de escalabilidad. |
| 2026-11-28 | Bryan | ChatGPT | Pruebas de tolerancia a fallos y recuperación automática. | Se propuso utilizar `kill -9 1`, posteriormente `docker kill` y finalmente una señal SIGTERM desde el contenedor. | Las dos primeras recomendaciones no funcionaron como se esperaba. Con SIGTERM se comprobó el reinicio automático. También se verificó el comportamiento ante la caída y recuperación de caja TCP. | Evidencias de tolerancia a fallos. |
| 2026-11-30 | Bryan | ChatGPT | Validación final del sistema con PostgreSQL. | Comprobar persistencia, consultas entre réplicas, aislamiento y recuperación automática. | Se verificaron siete contenedores saludables, diez consultas exitosas, conservación de pedidos después de eliminar los contenedores y reinicio automático de REST. | Evidencias finales y documentación de pruebas. |
| 2026-11-30 | Josué | ChatGPT| Dudas sobre cómo compartir los pedidos entre las réplicas REST y conservarlos en PostgreSQL. | Orientación sobre la persistencia compartida y cómo comprobarla después de bajar y levantar los contenedores. | Revisé la propuesta y se comprobó que los pedidos seguían disponibles entre réplicas  `down` y `up`.  | `api/almacen.py`, `docker-compose.yml`.
| 2026-11-29 | Josué | Codex | Consulté cómo guardar los pedidos en PostgreSQL y compartirlos entre las réplicas REST. También pedí orientación para comprobar que los datos persistieran al detener y volver a levantar los contenedores. | Recibí sugerencias sobre la conexión de la API con PostgreSQL, el uso de un volumen persistente y la validación de las consultas e idempotencia entre réplicas. | Revisé la propuesta y participé en la validación local del despliegue. Las consultas al pedido funcionaron desde las dos réplicas, repetir la solicitud con la misma clave devolvió el pedido existente y los datos siguieron disponibles después de `docker compose down` y `up`. Al detener una réplica, la otra continuó respondiendo a través de Nginx. | `api/almacen.py`, `api/main.py`, `docker-compose.yml`, `docs/pruebas/dockerizacion/README.md`. |
| 2026-11-29 | Josué | ChatGPT| Consulté cómo guardar los pedidos en PostgreSQL y compartirlos entre las réplicas REST. También pedí orientación para comprobar que los datos persistieran al detener y volver a levantar los contenedores. | Recibí sugerencias sobre la conexión de la API con PostgreSQL, el uso de un volumen persistente y la validación de las consultas e idempotencia entre réplicas. | Revisé la propuesta y participé en la validación local del despliegue. Las consultas al pedido funcionaron desde las dos réplicas, repetir la solicitud con la misma clave devolvió el pedido existente y los datos siguieron disponibles después de `docker compose down` y `up`. Al detener una réplica, la otra continuó respondiendo a través de Nginx. | `api/almacen.py`, `api/main.py`, `docker-compose.yml`, `docs/pruebas/dockerizacion/README.md`. |

q

### Limitaciones del uso de IA

Las recomendaciones iniciales para comprobar el reinicio automático no produjeron los resultados esperados. El procedimiento fue corregido y validado experimentalmente.

Las propuestas de la IA fueron revisadas y comprobadas mediante pruebas locales antes de incorporarlas al proyecto. Las decisiones arquitectónicas son responsabilidad del equipo.



## Consideraciones sobre el uso de IA

- Apoyo de desarrollo: Usamos la IA para aclarar dudas, preparar código y documentación. Cada integrante debe revisar lo que afecta a su módulo antes de integrarlo.

- Pruebas en local: Se registran los resultados observados y quién ejecutó cada comando. Las pruebas de componentes no sustituyen una prueba de integración con los cuatro servicios activos.

- Arquitectura: El equipo acuerda los contratos y valida las decisiones. Las propuestas y el código preparados con IA quedan sujetos a esa revisión.

