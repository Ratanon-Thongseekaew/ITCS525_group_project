FROM python:3.12-slim

WORKDIR /app

COPY pyproject.toml alembic.ini seed.py ./
COPY app ./app
COPY alembic ./alembic

RUN mkdir -p /app/uploads && pip install --no-cache-dir .

EXPOSE 8000

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]