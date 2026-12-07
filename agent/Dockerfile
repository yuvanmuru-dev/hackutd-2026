# Titan brain for a public demo host. Build from the REPO ROOT, not agent/:
#   docker build -f agent/Dockerfile -t titan-brain .
# The brain reads contracts/schema.json and contracts/fixtures/ two levels above core/, so both folders must sit side by side.
FROM python:3.12-slim

ENV PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1 \
    MOCK=1 \
    FORWARDED_ALLOW_IPS=* \
    PORT=8000

WORKDIR /app
COPY agent/requirements.txt agent/requirements.txt
RUN pip install --no-cache-dir -r agent/requirements.txt

COPY contracts/ contracts/
COPY agent/ agent/

WORKDIR /app/agent
EXPOSE 8000
# One worker on purpose: cases and protections live in process memory, and the dashboard stream is server-sent events.
CMD ["sh", "-c", "exec uvicorn server:app --host 0.0.0.0 --port ${PORT} --workers 1 --proxy-headers"]
