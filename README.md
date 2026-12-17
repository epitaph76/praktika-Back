# Kittygram · практика 4

Сервис позволяет зарегистрироваться и опубликовать карточку кота с фотографией.
В этой работе основная задача — запуск в Docker и автоматизация проверок,
сборки и публикации через GitHub Actions.

## Запуск на Windows

Откройте Docker Desktop и PowerShell в корне проекта. Если файла `.env`
ещё нет, создайте его один раз. Команда требует Python 3.12 и генерирует
случайные значения для двух секретов. Существующий файл она не меняет.

```powershell
if (!(Test-Path .env)) {
    py -3.12 -c "from pathlib import Path; import secrets; Path('.env').write_text(Path('.env.example').read_text().replace('replace-with-random-password',secrets.token_hex(24)).replace('replace-with-random-django-key',secrets.token_hex(40)))"
}
docker compose up -d --build
docker compose ps -a
```

Откройте [Kittygram](http://127.0.0.1:9000/kittygram/), зарегистрируйтесь,
войдите и добавьте кота. Обновите страницу. Для входа в
[админку](http://127.0.0.1:9000/kittygram/admin/) при необходимости создайте
администратора через `docker compose exec backend python manage.py createsuperuser`.

## Что показать на защите

| Сервис | Что делает |
| --- | --- |
| db | PostgreSQL 13 хранит пользователей и карточки в томе pg_data |
| backend | Применяет миграции, собирает статику Django, запускает Gunicorn на 8000 |
| frontend | Компилирует React при сборке образа, при старте копирует файлы в static и завершается с кодом 0 |
| gateway | Nginx принимает запросы на 127.0.0.1:9000, читает static и media, передаёт API и админку в backend |

При загрузке фото Django записывает файл в том `media`, а в PostgreSQL хранит
путь. Когда браузер запрашивает фото, Nginx читает этот же том.
Проверить сохранность данных можно командами `docker compose down` и
`docker compose up -d`. Ключ `-v` при остановке удалит тома с данными.

[Конфигурация Nginx](nginx/nginx.conf) убирает префикс `/kittygram`
перед проксированием. Django использует `FORCE_SCRIPT_NAME`, React —
`PUBLIC_URL` и `basename`, чтобы ссылки оставались внутри проекта.
Например, браузер обращается к `/kittygram/api/cats/`, а Django получает
`/api/cats/`. Доступ к списку требует заголовка `Authorization: Token <значение>`.
Токен выдаёт POST к `/kittygram/api/token/login/` с полями username и password.

## Проверки

```powershell
docker compose exec backend python manage.py test
docker compose exec gateway nginx -t
docker compose logs --tail=30 backend
py -3.12 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r backend/requirements.txt ruff==0.17.7
.\.venv\Scripts\ruff.exe check backend
.\.venv\Scripts\python.exe -m pytest tests/test_files.py -k "not edu_provisioning_id"
Set-Location frontend
npm.cmd ci
npm.cmd test -- --watchAll=false --runInBand
Set-Location ..
```

Последние команды требуют Node.js и npm. Для полной проверки через
`.\.venv\Scripts\python.exe -m pytest` заполните [tests.yml](tests.yml)
реальными значениями. Нужны логины GitHub и Docker Hub, HTTPS-адреса
Kittygram с путём /kittygram и Taski на одном IP, а также идентификатор
выделенного учебного ресурса EDU_PROVISIONING_ID. В шаблоне оставлены
заглушки и локальный адрес. Доступ к внешним сервисам локальные проверки
не подтверждают.

## GitHub Actions

Рабочий файл — [.github/workflows/main.yml](.github/workflows/main.yml).
В корне лежит точная копия для проверки преподавателем. После правок обновите
её командой `Copy-Item .github/workflows/main.yml kittygram_workflow.yml`.

1. В своём форке откройте Settings → Secrets and variables → Actions.
2. В Secrets добавьте DOCKER_USERNAME и DOCKER_PASSWORD (токен Docker Hub
   с правом записи), TELEGRAM_TOKEN и TELEGRAM_TO (ID чата). Для учебных
   проверок нужны три публичных репозитория Docker Hub — kittygram_backend,
   kittygram_frontend и kittygram_gateway. Не добавляйте секреты в Git.
3. При pull request в main запускаются проверки и сборка. При push в main
   или ручном запуске из Actions → Kittygram → Run workflow для ветки main
   после успеха тестов workflow публикует образы с тегами latest и SHA
   коммита. Без данных Docker Hub сборка завершится с предупреждением
   и пропустит публикацию. При наличии обоих секретов Telegram бот сообщит
   о результате. Вкладка Actions показывает результаты каждого шага.

## Необязательный запуск на учебном сервере

Для задания сохранены версии PostgreSQL 13 и Django 5.1. Проект предназначен
для учебного стенда. Перед публичной эксплуатацией обновите обе версии
совместно и проверьте миграцию базы на копии данных.

1. Установите Docker с Compose на сервере. Подготовьте каталог
   `~/kittygram` с отдельным файлом `.env` по шаблону, задайте новые секреты,
   добавьте домен или IP в ALLOWED_HOSTS через запятую без пробелов.
   Сохраните 127.0.0.1 для проверки запуска.
2. В существующий блок server внешнего Nginx, обслуживающий Taski,
   добавьте [маршрут Kittygram](deploy/kittygram.conf). Сохраните настройки
   Taski для остальных путей. Проверьте `sudo nginx -t` перед перезагрузкой
   конфигурации. Для внешних тестов понадобится действующий HTTPS.
3. В GitHub Secrets добавьте HOST, USER, SSH_KEY (ключ деплоя) и
   SSH_KNOWN_HOSTS (проверенная запись ключа сервера). В Variables задайте
   DEPLOY_ENABLED равным true. Без этого переключателя шаг SSH пропускается.
4. Workflow копирует docker-compose.production.yml, скачивает готовые
   образы по SHA коммита, запускает их и проверяет HTTP-ответ.
   Для ручного запуска задайте DOCKER_USERNAME в окружении сервера и
   выполните `docker compose -f docker-compose.production.yml up -d --pull always`.
   Файл production не требует исходного кода на сервере.
