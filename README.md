Ось повний вміст для вставки у твій `.md`-файл — у тому ж форматі, що й приклад, який ти навів 👇
(просто скопіюй усе це в `README_DOCKER.md`)

---

## 🐳 Практичне заняття — Робота з Dockerfile та Docker Compose

### 🎯 Мета

Навчитися працювати з директивами **Dockerfile** і запускати **багатосервісний застосунок (Flask + Redis)** за допомогою **Docker Compose**.
⏱ Тривалість — ~90 хв.

---

## ⚙️ Підготовка

1. Встановлено **Docker Desktop**
2. Створено теку **hello-docker**
3. У теці мають бути файли:

   - `app.py`
   - `requirements.txt`
   - `Dockerfile`
   - `docker-compose.yml`

---

## 💻 Крок 1 — Код застосунку

```python
from flask import Flask
import redis, os

app = Flask(__name__)
redis_client = redis.StrictRedis(host='redis', port=6379, decode_responses=True)

@app.route('/')
def hello():
    count = redis_client.incr('hits')
    return f"Hello from Docker! This page has been viewed {count} times."

if __name__ == '__main__':
    port = int(os.environ.get('APP_PORT', 5000))
    app.run(host='0.0.0.0', port=port)
```

`requirements.txt`:

```
flask==3.1.0
redis==7.0.1
```

---

## 🧱 Крок 2 — Dockerfile

```Dockerfile
FROM python:3.9
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
COPY app.py .
RUN pip install -r requirements.txt
EXPOSE 5000
CMD ["python", "app.py"]
```

---

## 🧩 Крок 3 — Docker Compose

```yaml
version: "3.8"
services:
  web:
    build: .
    ports:
      - "5000:5000"
    environment:
      - APP_PORT=5000
    depends_on:
      - redis
  redis:
    image: redis:7
```

---

## 🚀 Крок 4 — Запуск через Compose

```bash
docker compose up --build
```

Відкрити в браузері: **[http://localhost:5000](http://localhost:5000)**
Після кожного оновлення сторінки лічильник у Redis збільшується.

---

## 🧹 Крок 5 — Зупинка та очищення

```bash
docker compose down
```

---

## ✅ Очікуваний результат

- Працюючий Flask + Redis у Docker Compose
- Коректний Dockerfile з усіма директивами
- Лічильник переглядів збільшується при кожному запиті
  ![Скріншот із браузера з лічильником](./img/image.png)

---

# 🧾 Висновки

Після виконання практичного завдання я навчився:

- створювати Dockerfile для Python-застосунків;
- розгортати багатосервісні додатки через Docker Compose;
- використовувати змінні оточення та мережеву взаємодію між контейнерами;
- керувати життєвим циклом контейнерів (`up`, `down`, `build`).

---

# 👨‍💻 Автор

**Зотов А.О.**
_Практичне заняття — Робота з Dockerfile та Docker Compose_

---
