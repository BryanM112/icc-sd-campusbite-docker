FROM python:3.12.12-slim

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

RUN groupadd --system campusbite \
    && useradd --system --gid campusbite campusbite

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY --chown=campusbite:campusbite api/ ./api/

USER campusbite

EXPOSE 8000

CMD ["sh", "-c", "exec python -m uvicorn api.main:app --host 0.0.0.0 --port \"${API_PORT:-8000}\""]