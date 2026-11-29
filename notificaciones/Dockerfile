FROM python:3.12.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV WS_PORT=9003

WORKDIR /app

RUN groupadd --system campusbite \
    && useradd --system --gid campusbite campusbite

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=campusbite:campusbite notificaciones/ ./notificaciones/

USER campusbite

EXPOSE 9003

CMD ["sh", "-c", "exec python -m uvicorn notificaciones.main:app --host 0.0.0.0 --port \"$WS_PORT\""]