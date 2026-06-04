# QA Capture Portfolio Page

Одностраничная portfolio-страница проекта **QA Capture** для публикации через GitHub Pages.

Страница описывает текущую v1: Python + Tkinter + Playwright desktop-приложение с локальным HTML-отчётом, Network/Console/Storage/Cookies, скриншотами, видео, фильтрами и ZIP-архивом.

Эта папка содержит только публичные материалы:

```text
index.html
styles.css
script.js
docs/screenshots/main-app-window.png
README.md
```

Исходный код desktop-приложения сюда не входит.

---

# Как создать отдельный публичный репозиторий

1. Открыть GitHub.
2. Нажать `New repository`.
3. Название, например:

```text
qa-capture-portfolio
```

4. Выбрать `Public`.
5. Не добавлять README, `.gitignore` и license на этапе создания.
6. Создать репозиторий.

---

# Как залить страницу в новый репозиторий

В терминале перейти в эту папку:

```bash
cd portfolio-page
```

И выполнить:

```bash
git init
git branch -M main
git add .
git commit -m "Add QA Capture portfolio page"
git remote add origin https://github.com/<username>/qa-capture-portfolio.git
git push -u origin main
```

`<username>` нужно заменить на свой GitHub username.

---

# Как включить GitHub Pages

1. Открыть репозиторий `qa-capture-portfolio` на GitHub.
2. Перейти в `Settings`.
3. В левом меню открыть `Pages`.
4. В блоке `Build and deployment` выбрать:

```text
Source: Deploy from a branch
```

5. Выбрать:

```text
Branch: main
Folder: /root
```

6. Нажать `Save`.

Через несколько минут GitHub покажет ссылку на страницу:

```text
https://<username>.github.io/qa-capture-portfolio/
```

---

# Что заменить перед публикацией

В `index.html` нужно заменить:

```html
<meta property="og:url" content="https://your-github-username.github.io/qa-capture/">
```

на реальную ссылку GitHub Pages:

```html
<meta property="og:url" content="https://<username>.github.io/qa-capture-portfolio/">
```

Контакты уже указаны:

```text
Telegram: @dashapotapova29
Email: darya.potapova12@yandex.ru
```

Если основной репозиторий QA Capture позже станет публичным, можно добавить ссылку на него в секцию `Контакты`.

---

# Важно про безопасность

Не добавляйте в публичный portfolio repo реальные HTML-отчёты без проверки.

`report.html` может содержать:

* URL тестируемого сайта;
* network-запросы;
* headers;
* cookies;
* storage;
* request/response body preview;
* screenshots;
* video;
* другие данные тестовой сессии.

Для портфолио лучше использовать безопасные скриншоты или demo-report без чувствительных данных.
