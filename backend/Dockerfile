
FROM python:3.14-slim

WORKDIR /backend

COPY requirements.txt .

RUN pip install --no-cache-dir --upgrade pip

RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 2027

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "2027"]
