# DEVICE LAB

Многостраничный статический сайт для GitHub Pages на HTML, CSS и ES modules без сборщика.

- `index.html` — editorial-главная.
- `pages/` — каталог, подборки, карточка приложения, корзина, заказы.
- `assets/css/` — токены, базовые стили, layout, компоненты и страницы.
- `assets/js/core/` — данные и состояние.
- `assets/js/components/` — общие элементы.
- `assets/js/pages/` — логика отдельных страниц.
- `assets/data/apps.json` — каталог приложений.
- `legacy.html` — прежний поток заказов, оплаты, Telegram и статусов на время миграции.
- `manifests/` — существующие OTA-манифесты, сохраняются без изменений.

## Добавление приложения
Добавьте объект с полями `id`, `name`, `category`, `description`, `domain`, `icon` в `assets/data/apps.json`. Каталог и карточка приложения подхватят его автоматически.

## Корзина и оформление
Новый каталог использует совместимый localStorage-ключ `device_lab_customer_state_v2` и поле `cart`. Переход к оформлению передаёт пользователя в `legacy.html?page=checkoutPage`, где пока сохранены Cloudflare Worker API, Telegram WebApp, платёжные реквизиты, статусы и polling. История открывается через `legacy.html?page=ordersPage`.

Для локального запуска используйте HTTP-сервер (например, `python -m http.server 8000`), так как проект использует ES modules.