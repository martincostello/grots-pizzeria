FROM python:3.15.2-slim@sha256:08a4c22c92b79ec821a7ad49768480039ee5b7accac3955228e75366e30abc8e

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PORT=8083 \
    OTEL_SERVICE_NAME=grots-checkout \
    OTEL_SEMCONV_STABILITY_OPT_IN=http \
    OTEL_PYTHON_LOGGING_AUTO_INSTRUMENTATION_ENABLED=true \
    OTEL_PYTHON_FASTAPI_EXCLUDED_URLS=healthz \
    OTEL_EXPERIMENTAL_RESOURCE_DETECTORS=containerid,host,os,otel,process,service_instance \
    OTEL_PYTHON_SYSTEM_METRICS_EXCLUDED_METRICS="system.*,process.runtime.*,process.context_switches,process.cpu.utilization,process.disk.io,process.open_file_descriptor.count,cpython.*"

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app ./app

RUN useradd --system --no-create-home grot
USER grot

EXPOSE 8083

CMD ["sh", "-c", "exec opentelemetry-instrument uvicorn app.main:app --host 0.0.0.0 --port ${PORT}"]
