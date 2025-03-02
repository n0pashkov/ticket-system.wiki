# Установка и настройка

В этом разделе описаны шаги по установке и настройке системы заявок на ремонт техники.

## Системные требования

- Python 3.9 или выше
- pip (менеджер пакетов Python)
- Git
- SQLite (для разработки) или PostgreSQL (для продакшена)

## Установка для разработки

### 1. Клонирование репозитория

```bash
git clone https://github.com/n0pashkov/ticket-system.git
cd ticket-system
```

### 2. Создание виртуального окружения

#### Для Windows:

```bash
python -m venv venv
.\venv\Scripts\activate
```

#### Для Linux/Mac:

```bash
python -m venv venv
source venv/bin/activate
```

### 3. Установка зависимостей

```bash
pip install -r requirements.txt
```

### 4. Настройка переменных окружения

Создайте файл `.env` в корневой директории проекта со следующим содержимым:

```
SECRET_KEY=your_secret_key_here
DATABASE_URL=sqlite:///./ticket_system.db
```

Для генерации случайного секретного ключа можно использовать:

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

### 5. Инициализация базы данных

```bash
# Применение миграций
alembic upgrade head

# Создание начальных данных (первый администратор)
python -m app.initial_data
```

### 6. Запуск приложения

```bash
uvicorn app.main:app --reload
```

После запуска приложение будет доступно по адресу: http://localhost:8000

## Установка для продакшена

### 1. Настройка PostgreSQL

Установите PostgreSQL и создайте базу данных:

```bash
sudo apt-get update
sudo apt-get install postgresql postgresql-contrib
sudo -u postgres psql
```

В консоли PostgreSQL:

```sql
CREATE DATABASE ticket_system;
CREATE USER ticket_user WITH PASSWORD 'your_password';
GRANT ALL PRIVILEGES ON DATABASE ticket_system TO ticket_user;
\q
```

### 2. Настройка приложения

Клонируйте репозиторий и установите зависимости как описано выше, затем создайте файл `.env` с настройками для продакшена:

```
SECRET_KEY=your_secure_secret_key
DATABASE_URL=postgresql://ticket_user:your_password@localhost/ticket_system
```

### 3. Настройка Gunicorn и Nginx

Установите Gunicorn:

```bash
pip install gunicorn
```

Создайте файл службы systemd `/etc/systemd/system/ticket-system.service`:

```ini
[Unit]
Description=Ticket System Service
After=network.target

[Service]
User=your_user
Group=your_group
WorkingDirectory=/path/to/ticket-system
Environment="PATH=/path/to/ticket-system/venv/bin"
EnvironmentFile=/path/to/ticket-system/.env
ExecStart=/path/to/ticket-system/venv/bin/gunicorn -w 4 -k uvicorn.workers.UvicornWorker app.main:app --bind 0.0.0.0:8000

[Install]
WantedBy=multi-user.target
```

Установите и настройте Nginx:

```bash
sudo apt-get install nginx
```

Создайте файл конфигурации Nginx `/etc/nginx/sites-available/ticket-system`:

```nginx
server {
    listen 80;
    server_name your_domain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }

    location /static {
        alias /path/to/ticket-system/static;
    }
}
```

Активируйте конфигурацию и перезапустите Nginx:

```bash
sudo ln -s /etc/nginx/sites-available/ticket-system /etc/nginx/sites-enabled/
sudo systemctl restart nginx
```

### 4. Запуск службы

```bash
sudo systemctl start ticket-system
sudo systemctl enable ticket-system
```

## Обновление системы

Для обновления системы до последней версии:

```bash
cd /path/to/ticket-system
git pull
source venv/bin/activate
pip install -r requirements.txt
alembic upgrade head
sudo systemctl restart ticket-system
```

## Резервное копирование

### Для SQLite:

```bash
cp ticket_system.db ticket_system_backup_$(date +%Y%m%d).db
```

### Для PostgreSQL:

```bash
pg_dump -U ticket_user -d ticket_system > ticket_system_backup_$(date +%Y%m%d).sql
```