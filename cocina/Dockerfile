FROM python:3.12.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV RPC_HOST=0.0.0.0
ENV RPC_PORT=9002
ENV RPC_SEGUNDOS=2

WORKDIR /app

RUN groupadd --system campusbite \
    && useradd --system --gid campusbite campusbite

COPY --chown=campusbite:campusbite cocina/ ./cocina/

USER campusbite

EXPOSE 9002

CMD ["sh", "-c", "exec python -m cocina.servidor_rpc --host \"$RPC_HOST\" --puerto \"$RPC_PORT\" --segundos \"$RPC_SEGUNDOS\""]