FROM python:3.12-slim

# Prevent .pyc files, ensure logs appear immediately in Docker
ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1

WORKDIR /app

# confluent-kafka needs librdkafka C library
# PyMuPDF needs libmupdf system deps
RUN apt-get update && apt-get install -y --no-install-recommends \
  librdkafka-dev \
  libmupdf-dev \
  gcc \
  && rm -rf /var/lib/apt/lists/*

# Install Python deps (cacheable layer)
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# Copy source
COPY . .

# Non-root user
RUN useradd -m worker
USER worker

# PID 1 with exec form — receives SIGTERM for graceful shutdown
ENTRYPOINT ["python", "-u", "worker.py"]