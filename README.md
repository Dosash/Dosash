<div align="center">

# Привет, я Дима 👋

**Dosash** — self-hoster и автор небольших полезных приложений.
Пишу то, чем пользуюсь сам: переводчики, Telegram-боты, домашний сервер и маленькие веб-утилиты.

[![dosash.ru](https://img.shields.io/badge/dosash.ru-0b0f19?style=for-the-badge&logo=googlechrome&logoColor=00e5ff)](https://dosash.ru)
[![Twitch](https://img.shields.io/badge/Twitch-9146FF?style=for-the-badge&logo=twitch&logoColor=white)](https://twitch.tv/dosash)
[![Kick](https://img.shields.io/badge/Kick-53FC18?style=for-the-badge&logo=kick&logoColor=black)](https://kick.com/dosash1)
[![YouTube](https://img.shields.io/badge/YouTube-FF0000?style=for-the-badge&logo=youtube&logoColor=white)](https://youtube.com/@dosash)
[![Discord](https://img.shields.io/badge/RedImpact-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discord.gg/WubwwU2bpM)

</div>

## 🚀 Проекты

<table>
<tr>
<td colspan="2" valign="top">

### 💬 [TG Panel — веб-панель для нескольких Telegram-аккаунтов](https://github.com/Dosash/web_panel_acc)
Все ваши Telegram-аккаунты в одном окне браузера: загружаете папку `tdata`, и диалоги собираются в общий список с цветными метками. Переписка с медиа, каналы и группы с управлением админами, профиль, сеансы, мини-приложения ботов, режим «невидимки» и уведомления в реальном времени. Внутри уже есть боты постинга и рекламы, сессии хранятся зашифрованными. Запуск одной командой в Docker или [программой для Windows, Linux и macOS](https://github.com/Dosash/web_panel_acc/releases).

`Python` · `FastAPI` · `Telethon` · `SQLite` · `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🌙 [Lunaris Dock](https://github.com/Dosash/lunaris-dock)
Панель запуска и меню приложений для Windows 11. Перетащите ярлык на панель, чтобы закрепить его, или найдите программу через поиск. Приложения можно разложить по папкам и выбрать, на каких мониторах показывать панель.

`C#` · `.NET Framework` · [Скачать для Windows 11 x64](https://github.com/Dosash/lunaris-dock/releases/latest)

</td>
<td width="50%" valign="top">

### 🖥️ [PVE Desk](https://github.com/Dosash/pve-desk)
Клиент Proxmox VE для Windows. В одном окне видно, как загружен сервер и сколько места осталось в хранилищах. Отсюда же можно перезапустить виртуальную машину, создать LXC-контейнер и открыть его консоль.

`Electron` · `Proxmox VE` · [Скачать для Windows x64](https://github.com/Dosash/pve-desk/releases/latest)

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🍎 [Slovo — переводчик для macOS](https://github.com/Dosash/Translator-for-macOS)
Переводчик в строке меню: онлайн через Google без API-ключей или полностью офлайн через Apple Translation. Горячие клавиши, 12 языков, стеклянные темы.

`Swift` · `Apple Translation` · [useslovo.ru](https://useslovo.ru/)

</td>
<td width="50%" valign="top">

### 🪟 [Переводчик для Windows](https://github.com/Dosash/Translator-for-Windows)
Порт для Windows в трее: офлайн-перевод моделями Opus-MT через ONNX Runtime и перевод прямо с экрана через встроенный OCR.

`C#` · `ONNX Runtime` · `Inno Setup`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 📢 [Бот продажи рекламы в Telegram-каналах](https://github.com/Dosash/ads-channel-bot)
Сам продаёт рекламу в ваших каналах: каталог с ценами, подписчиками и ERR, выбор даты и часа, модерация поста, оплата через Telegram Stars, CryptoBot или xRocket и автопубликация в оплаченное время. Плюс веб-панель администратора, RU/EN и запуск одной командой в Docker.

`Python` · `aiogram 3` · `aiohttp` · `SQLite` · `Docker`

</td>
<td width="50%" valign="top">

### 🗓 [Бот публикации постов в Telegram-каналы](https://github.com/Dosash/post_channel_bot)
Приватный бот и веб-панель для своих каналов: Markdown, фото, видео и альбомы, цветные кнопки-ссылки, отложенная публикация и контент-план с расписанием слотов для каждого канала. Папки каналов, статистика подписчиков и запуск одной командой в Docker.

`Python` · `aiogram 3` · `aiohttp` · `SQLite` · `Docker`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🏠 [pi-home-panel](https://github.com/Dosash/pi-home-panel)
Домашний сервер на Raspberry Pi 4: веб-панель с камерой и записью по движению, Wi-Fi-точка, BLE- и Zigbee-датчики, AdGuard Home, Home Assistant и резервный интернет через LTE.

`Python` · `Home Assistant` · `Zigbee2MQTT`

</td>
<td width="50%" valign="top">

### 🛒 [KupimVmeste](https://github.com/Dosash/KupimVmeste)
Приватный Telegram-бот для общего списка покупок: количество, категории, бюджет, шаблоны и напоминания. SQLite и self-hosted на systemd.

`Python` · `python-telegram-bot` · `SQLite`

</td>
</tr>
<tr>
<td width="50%" valign="top">

### 🍽️ [Рулетка мытья посуды](https://github.com/Dosash/dish-roulette)
Кто сегодня моет посуду? Один HTML-файл без зависимостей, честный жребий через `crypto.getRandomValues`.

`HTML` · `JS` · [▶ открыть](https://dosash.github.io/dish-roulette/)

</td>
<td width="50%" valign="top">

### ✉️ [Telegram Post Sender](https://github.com/Dosash/Telegram-Post-Sender-No-Backend-)
Локальная страница для отправки постов в Telegram-каналы через бота, без сервера. Есть и [версия с несколькими ботами](https://github.com/Dosash/WebPostTelegram).

`HTML` · `JS` · `Telegram Bot API`

</td>
</tr>
</table>

**Ещё в [этом репозитории](#-об-этом-репозитории):** [прошивка роутера TP-Link EC220-G5](projects/tp-link-ec220-g5/) · [Minecraft-сервер ATM10 в Docker](projects/minecraft-server-atm10/) · [n8n](projects/linux/n8n.md) и [Twenty CRM](projects/linux/twenty.md) · [RMZS](https://github.com/Dosash/rmzs), фан-сайт RedImpact

> **🔓 Всё под MIT.** Свои проекты стараюсь выпускать под лицензией MIT: берите, пользуйтесь, меняйте. Мне не жалко, а ещё я считаю, что если проект написан не лично моими руками, он должен быть бесплатным и для всех.

## 🛠️ С чем работаю

<p>
  <img src="https://skillicons.dev/icons?i=swift,cs,py,ts,js,html,css,nodejs,sqlite&theme=dark" alt="Языки и инструменты" />
  <br />
  <img src="https://skillicons.dev/icons?i=docker,linux,debian,raspberrypi,githubactions,apple,windows&theme=dark" alt="Инфраструктура" />
</p>

## 🎮 Вне кода

- Раньше стримил на [Twitch](https://twitch.tv/dosash) и [Kick](https://kick.com/dosash1), но выбрал личную жизнь, а не стримы. Записи остались на [YouTube](https://www.youtube.com/@dosash/streams)
- 50+ пройденных игр
- Собираю и настраиваю серверы дома: роутеры и self-hosted сервисы

## 🙏 Благодарности

Спасибо [Anthropic](https://www.anthropic.com) за [Claude Code](https://claude.com/claude-code) и [OpenAI](https://openai.com) за [ChatGPT](https://chatgpt.com) и [Codex](https://openai.com/codex/). Благодаря им я могу делать программы и для себя, и для всех, кому они пригодятся.

## 💖 Поддержать

Если проекты пригодились: [CloudTips](https://pay.cloudtips.ru/p/894f4248) (карта) или [Telegram-кошелёк](https://t.me/send?start=IVoQmPAfgWnM) (крипта).

---

<details>
<summary><b>📁 Об этом репозитории</b></summary>

<br />

Этот репозиторий одновременно и профиль, и сайт [dosash.ru](https://dosash.ru): GitHub Pages публикует его из ветки `main` (домен задан в `CNAME`).

**Сайт**

- `index.html` — главная страница: проекты, почему MIT, вне кода, ссылки
- `socials.html` — все ссылки в одном месте
- `telegram_post.html` — отправка постов в Telegram-каналы без бэкенда
- `404.html` — страница ошибки
- `style.css`, `app.js`, `favicon.svg`, `og-image.png` — стили, скрипты, иконка и превью для ссылок
- `assets/projects/` — иконки и скриншоты приложений для карточек проектов

**Папки**

- [`projects/`](projects/) — роутеры, Minecraft-сервер, боты, self-hosted сервисы
- [`gaming/`](gaming/) — игровые заметки и конфиги
- [`content/`](content/) — материалы для блога и каналов
- [`resources/`](resources/) — закладки и полезные ресурсы
- [`books/`](books/) — книги и цитаты
- [`stream/`](stream/) — ассеты для OBS: фон, LUT, маски

Лицензия MIT, см. [LICENSE](LICENSE). При использовании материалов буду рад ссылке на [dosash.ru](https://dosash.ru).

</details>
