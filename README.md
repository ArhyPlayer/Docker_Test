# Docker Test Application

Простое Flask приложение для тестирования развертывания в Docker контейнерах с Nginx frontend.

## 🚀 Быстрый запуск

```bash
# Клонируйте репозиторий и перейдите в директорию
cd test_docker

# Запустите приложение
docker-compose up --build
```

Приложение будет доступно по адресам:
- Frontend (Nginx): http://localhost
- Backend API: http://localhost:5001

## 📋 API Endpoints

### Основные эндпоинты
- `GET /` - Главная информация о контейнере
- `GET /health` - Проверка здоровья приложения
- `GET /info` - Детальная системная информация

### Математические операции
- `GET /multiply/<a>/<b>` - Умножение чисел
- `GET /divide/<a>/<b>` - Деление чисел

## 🏗️ Архитектура

Проект состоит из двух сервисов:

### Backend (Flask)
- Python 3.11 slim образ
- Flask веб-фреймворк
- Безопасный запуск от непривилегированного пользователя
- Healthcheck для мониторинга состояния

### Frontend (Nginx)
- Nginx Alpine образ
- Статические файлы HTML/CSS/JS
- Проксирование API запросов на backend
- CORS настройки для кросс-доменных запросов

## 🛠️ Разработка

### Локальный запуск без Docker

```bash
# Создайте виртуальное окружение
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или venv\Scripts\activate  # Windows

# Установите зависимости
pip install -r requirements.txt

# Запустите приложение
python app.py
```

## 📁 Структура проекта

```
test_docker/
├── app.py                 # Flask приложение
├── requirements.txt       # Python зависимости
├── Dockerfile            # Docker образ для backend
├── docker-compose.yml    # Конфигурация сервисов
├── .dockerignore         # Исключения для Docker контекста
├── frontend/
│   ├── index.html        # Веб-интерфейс с API тестами
│   └── nginx.conf        # Nginx конфигурация с прокси
└── README.md             # Этот файл
```

## 🔧 Настройка

### Переменные окружения
- `PORT` - Порт для Flask приложения (по умолчанию 5000)
- `FLASK_ENV` - Окружение Flask (development/production)

### Порты
- **Frontend**: порт 80 (внешний) → 80 (внутренний)
- **Backend**: порт 5001 (внешний) → 5000 (внутренний)

### Docker Compose
Сервисы автоматически перезапускаются при сбое и имеют healthcheck'и для мониторинга.

## 🧪 Тестирование

Откройте http://localhost в браузере для тестирования всех функций через веб-интерфейс.

Или используйте curl для тестирования API:
```bash
# Проверка здоровья
curl http://localhost:5001/health

# Системная информация
curl http://localhost:5001/info

# Математические операции
curl http://localhost:5001/multiply/10/5
curl http://localhost:5001/divide/20/4
```

### Управление контейнерами
```bash
# Проверить статус контейнеров
docker-compose ps

# Посмотреть логи
docker-compose logs

# Посмотреть логи конкретного сервиса
docker-compose logs backend
docker-compose logs frontend

# Остановить контейнеры
docker-compose down

# Перезапустить с пересборкой
docker-compose up --build --force-recreate
```

## 🔧 Troubleshooting

### Проблемы с портами
Если порт 5000 занят другим процессом:
```bash
# Найти процесс, занимающий порт 5000
lsof -i :5000

# Остановить процесс (замените PID на реальный)
kill -9 <PID>
```

Если хотите использовать другой порт, измените в `docker-compose.yml`:
```yaml
ports:
  - "5002:5000"  # Измените внешний порт
```

### Очистка Docker
```bash
# Остановить все контейнеры
docker-compose down

# Удалить образы и volumes
docker-compose down --volumes --rmi all

# Очистить неиспользуемые ресурсы
docker system prune -a
```

### Проверка доступности портов
```bash
# Проверить, свободен ли порт
netstat -tlnp | grep :5001

# Или использовать ss
ss -tlnp | grep :5001
```
