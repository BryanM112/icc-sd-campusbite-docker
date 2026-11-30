# Despliegue de CampusBite

```mermaid
flowchart LR
  browser[Cliente / navegador]
  subgraph frontend[Red frontend: bridge]
    proxy[web: Nginx :8080]
  end
  subgraph backend[Red backend: bridge internal]
    api1[api réplica 1 :8000]
    api2[api réplica 2 :8000]
    ws[notificaciones :9003]
    caja[caja TCP :9001]
    cocina[cocina XML-RPC :9002]
    db[(PostgreSQL :5432)]
  end
  volume[(Volumen nombrado postgres_data)]
  browser -->|localhost: WEB_PORT publicado| proxy
  proxy -->|/api/*| api1
  proxy -->|/api/*| api2
  proxy -->|/ws/pedidos/*| ws
  api1 -->|TCP| caja
  api2 -->|TCP| caja
  api1 -->|XML-RPC HTTP| cocina
  api2 -->|XML-RPC HTTP| cocina
  api1 -->|SQL| db
  api2 -->|SQL| db
  api1 -->|WebSocket interno| ws
  api2 -->|WebSocket interno| ws
  db --- volume
```

**Puertos publicados en el host:** solo `${WEB_PORT:-8080}` hacia Nginx. Los puertos 8000, 5432, 9001, 9002 y 9003 no tienen `ports`; solo son accesibles dentro de `backend`. Nginx pertenece a ambas redes para hacer de puente. El navegador usa la ruta de proxy para REST y WebSocket.

**Persistencia:** el volumen Docker `postgres_data` se monta en `/var/lib/postgresql/data`. `docker compose down` lo conserva; `docker compose down -v` lo elimina deliberadamente.

**Escalado:** Compose inicia dos réplicas API por defecto. Los servicios de caja, cocina y notificaciones tienen una sola instancia. No se presupone que estos últimos sean escalables horizontalmente con su estado actual en memoria.
