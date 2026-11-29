FROM python:3.12.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV TCP_HOST=0.0.0.0
ENV TCP_PORT=9001

WORKDIR /app

RUN groupadd --system campusbite \
    && useradd --system --gid campusbite campusbite

COPY --chown=campusbite:campusbite caja_facturacion/ ./caja_facturacion/

USER campusbite

EXPOSE 9001

CMD ["python", "-m", "caja_facturacion.servidor_tcp"]