# Evidencia de despliegue

## Estado de ejecución

Las capturas `01` a `09` y los archivos `.txt` ya presentes en esta carpeta corresponden al despliegue inicial **sin PostgreSQL**. Son evidencia útil del comportamiento anterior (en particular, 404 alternos al balancear pedidos en memoria), pero no demuestran persistencia ni deben presentarse como validación de esta versión.

En esta sesión `docker compose config --quiet` terminó correctamente y el stack se construyó y levantó. El resumen de resultados observados está en la tabla al final. La prueba de muerte abrupta/auto reinicio no se completó: Docker Desktop perdió el pipe del motor durante ese escenario y no volvió a iniciarlo al relanzar la aplicación.

## Repetición requerida con Docker Desktop activo

Desde un clon limpio, guarden salidas/capturas con fecha, anonimicen datos personales y anoten el comando exacto y el resultado. No inventen resultados. El puerto host se lee de `.env` o vale 8080.

### 1. Arranque limpio y salud

```powershell
docker compose down -v
docker compose up --build -d
docker compose ps
docker compose logs --no-color --tail 100
```

Esperado: `db`, `caja`, `cocina`, `notificaciones`, `api` (dos réplicas) y `web` saludables; la única publicación de puerto es `WEB_PORT` en `web`.

### 2. API escalada comparte datos

Crear un pedido desde `http://localhost:8080` o POST a `/api/pedidos` con cabecera única `Idempotency-Key` y cuerpo, por ejemplo:

```json
{"estudiante_id":"evidencia","items":[{"producto_id":"CAF-001","cantidad":1}],"observaciones":"prueba de despliegue"}
```

Guardar `pedido_id` de la respuesta. Repetir varias veces `GET /api/pedidos/<UUID>` y registrar cabecera `X-Backend` de Nginx; cuando cambie la réplica, el resultado debe seguir siendo 200 y el pedido el mismo. Repetir el POST con la misma clave y mismo cuerpo; esperar el pedido original (200), no otro pedido. No usar tráfico paralelo con la misma clave como único control.

### 3. Persistencia tras detener y levantar

```powershell
docker compose down
docker compose up -d
```

Repetir el GET del UUID guardado. Esperado: 200 y pedido existente. `down` no debe llevar `-v`. Para aislar la prueba de datos previos, arrancar primero con `down -v`.

### 4. Servicio interno inaccesible desde el host

```powershell
Test-NetConnection localhost -Port 5432
Test-NetConnection localhost -Port 9001
Test-NetConnection localhost -Port 9002
Test-NetConnection localhost -Port 9003
docker compose ps
```

Esperado: `TcpTestSucceeded: False` para los cuatro puertos y solo `WEB_PORT` publicado por Compose. Si algún programa ajeno escucha en esos puertos, registrar el PID/causa y verificar publicación usando `docker compose port` antes de concluir.

### 5. Detener una API mientras llegan pedidos

En una terminal, detener una réplica y observar las solicitudes mediante el proxy; luego consultar el UUID:

```powershell
$api = docker compose ps -q api | Select-Object -First 1
docker stop $api
```

Los nombres reales se obtienen con `docker compose ps`. Registrar respuestas HTTP y `X-Backend` mientras se crean pedidos. Nginx debería continuar enviando a la réplica saludable. Como el trabajo usa `BackgroundTasks`, un pedido cuya réplica se detenga durante la coordinación puede quedarse en un estado intermedio aunque el pedido siga persistido. Anotar precisamente ese resultado. Después:

```powershell
docker start $api
```

### Registro de resultados

| Fecha/hora | Integrante | Comando/escenario | Resultado observado | Evidencia guardada |
|---|---|---|---|---|
| 2026-11-29 | Codex con solicitudes locales | Build, arranque y salud | Build OK; los 7 contenedores quedaron saludables. `docker compose ps` mostró únicamente `web` publicado en `8080`. | Terminal de sesión; repetir/capturar desde clon limpio |
| 2026-11-29 | Codex | Pedido en dos réplicas | POST 202. Veinte GET respondieron 200 y `X-Backend` mostró las dos IP (`172.19.0.6:8000`, `172.19.0.7:8000`). POST con la misma clave y cuerpo respondió 200. UUID: `ab17ad54-2a40-449d-b94e-359960874148`. | Salida de sesión; repetir/capturar |
| 2026-11-29 | Codex | Persistencia | Después de `docker compose down` y `docker compose up -d`, GET del UUID guardado respondió 200. El volumen `postgres_data` se conservó. | Salida de sesión; repetir/capturar |
| 2026-11-29 | Codex | Aislamiento | `docker inspect` mostró `HostPort=null` para API, caja, cocina, DB y notificaciones; solo web enlazó `8080`. `Test-NetConnection` indicó 9001–9003 inaccesibles. En 5432 indicó accesible desde el host, pero el contenedor DB no tiene publicación; revisar qué servicio local preexistente escucha allí antes de usar ese puerto como evidencia. | Salida de sesión; repetir/capturar |
| 2026-11-29 | Codex | Detener una API mientras se consulta/crea | Detuve una réplica por ID de contenedor: 20 GET siguieron en 200 y una nueva creación respondió 202 por el proxy con `X-Backend` de la réplica superviviente. La llamada `docker compose stop api-1` del borrador inicial falló porque Compose recibe nombre de servicio; el procedimiento quedó corregido para detener por ID. | Salida de sesión; repetir/capturar |
| 2026-11-29 | Codex | Recuperación automática tras `kill` | No completada: el pipe `dockerDesktopLinuxEngine` desapareció durante el intento de matar la réplica; Docker Desktop se cerró y no pudo relanzarse desde la sesión. La política `unless-stopped` está configurada, pero falta comprobarla con el motor estable. | Salida de sesión; repetir con Docker Desktop estable |

No adjuntar aquí una captura de ejemplo como resultado medido. Incluir capturas de terminal/proxy y pedido persistido cuando el equipo repita la prueba.
