FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY client.py .

RUN useradd --no-create-home --shell /bin/false appuser
USER appuser

CMD ["python3", "client.py"]
