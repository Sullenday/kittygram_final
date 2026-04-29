FROM python:3.9

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

COPY requirements.txt .
RUN pip install --no-cache-dir --upgrade pip \
    && pip install --no-cache-dir -r requirements.txt

COPY . .

CMD ["sh", "-c", "python manage.py migrate && python manage.py collectstatic --noinput && mkdir -p /backend_static/static && cp -r /app/collected_static/. /backend_static/static/ && gunicorn kittygram_backend.wsgi:application --bind 0.0.0.0:8000"]
