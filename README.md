# Maintenance Page для dapi сервисов

Простая maintenance page для отображения во время технических работ на сервисах dapi (kiiiosk.store, merchantly и других).

[![License](https://img.shields.io/badge/license-MIT-green)](LICENSE)

## Структура

```
.
├── app/
│   ├── Dockerfile          # Nginx-based контейнер
│   ├── Makefile            # Команды для сборки и деплоя
│   ├── index.html          # Страница maintenance
│   └── .dockerignore
├── screenshots/            # Скриншоты UI
└── README.md
```

## Использование

### Локальное тестирование

```bash
cd app

# Билд образа с дефолтными контактами
make build

# Билд с кастомными контактами
make build SUPPORT_EMAIL=help@example.com SUPPORT_TELEGRAM=https://t.me/example_support

# Запуск локально
make test

# Открыть в браузере
open http://localhost:28080

# Остановка
make test-stop
```

### Публикация в Selectel

```bash
cd app

# Вход в Selectel (если ещё не залогинен)
make login

# Создать релиз с дефолтными контактами
make release VERSION=1.0.0

# Создать релиз с кастомными контактами
make release VERSION=1.0.1 SUPPORT_EMAIL=help@myshop.com SUPPORT_TELEGRAM=https://t.me/myshop_support

# Сборка и публикация по версионному тегу
make build-push VERSION=1.0.2
```

Обе команды публикуют указанный тег в `cr.selcloud.ru/brandymint/maintenance-page`. Команда `release` также обновляет `latest`. Версия для режима техработ задаётся в `~/code/brandymint/infra/releases/maintenance.yaml.gotmpl`.

### Интеграция с Helmfile

См. [BrandyMint/infra#10](https://github.com/BrandyMint/infra/issues/10) для полной конфигурации интеграции с Kubernetes и ingress-nginx.

## Настройка

### Кастомизация контактов при билде

Контакты поддержки можно указать через переменные окружения при сборке образа:

```bash
# Через Makefile
make build SUPPORT_EMAIL=help@example.com SUPPORT_TELEGRAM=https://t.me/example_bot

# Напрямую через docker build
docker build \
  --build-arg SUPPORT_EMAIL=help@example.com \
  --build-arg SUPPORT_TELEGRAM=https://t.me/example_bot \
  -t maintenance-page:custom .
```

**Дефолтные значения:**
- `SUPPORT_EMAIL` = `support@kiiiosk.store`
- `SUPPORT_TELEGRAM` = `https://t.me/kiiiosk_support_ru`

### Другие элементы

Страница поддерживает следующие элементы, которые можно изменить в `index.html`:

- **Логотип**: `.logo` - название компании
- **Сообщение**: `.message` - основное сообщение для пользователей
- **Статус работ**: `.status-text` - детали о текущем статусе
- **Цветовая схема**: CSS градиенты в `body` и `.logo`

## Особенности

- ✅ Responsive дизайн (адаптация под мобильные устройства)
- ✅ Современный UI с градиентами и анимациями
- ✅ Автоматическое обновление времени (каждую минуту)
- ✅ Spinner для индикации работ
- ✅ Контакты для связи (email, Telegram)
- ✅ Single-file HTML (все стили и скрипты внутри)
- ✅ Health check endpoint для Kubernetes
- ✅ Минимальный размер образа (~40MB на alpine)

## Кастомизация

### Изменить цветовую схему

```css
/* В index.html, секция <style> */
body {
    background: linear-gradient(135deg, #YOUR_COLOR_1 0%, #YOUR_COLOR_2 100%);
}
```

### Добавить логотип (изображение)

Замените:
```html
<div class="logo">kiiiosk</div>
```

На:
```html
<img src="/logo.png" alt="kiiiosk" class="logo-image">
```

И добавьте `logo.png` в Dockerfile:
```dockerfile
COPY index.html /usr/share/nginx/html/index.html
COPY logo.png /usr/share/nginx/html/logo.png
```

## Лицензия

MIT
