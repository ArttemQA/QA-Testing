<!-- ===== HERO ===== -->
<div align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:141E30,50:243B55,100:4B79A1&height=190&section=header&text=QA%20Testing%20Portfolio&fontSize=42&fontColor=ffffff&animation=fadeIn&fontAlignY=36&desc=Manual%20QA%20%7C%20API%20Testing%20%7C%20SQL&descAlignY=59&descSize=17" width="100%" alt="QA Testing Portfolio banner" />
  <h2>Привет! Я Артём 👋</h2>
  <p><b>Начинающий QA Engineer</b> · изучаю тестирование и собираю практику в одном месте</p>
  <p>
    <img src="https://img.shields.io/badge/Focus-Manual%20%26%20API%20QA-2563EB?style=for-the-badge" alt="Manual and API QA" />
    <img src="https://img.shields.io/badge/Status-Learning-16A34A?style=for-the-badge" alt="Learning" />
    <img src="https://komarev.com/ghpvc/?username=bobr475&style=for-the-badge&color=64748b&label=PROFILE+VIEWS" alt="Profile views" />
  </p>
</div>

---

## 🧭 Навигация
- [Обо мне](#-обо-мне)
- [Что тестировал](#-что-тестировал)
- [Инструменты](#-инструменты)
- [Структура репозитория](#-структура-репозитория)
- [Как посмотреть результаты](#-как-посмотреть-результаты)
- [Активность GitHub](#-активность-github)

## 👨‍💻 Обо мне

Я развиваюсь в направлении **Manual QA / Junior QA Engineer**. В этом репозитории сохраняю практические задания и примеры того, как подхожу к проверке программного обеспечения: изучаю сценарии, отправляю запросы, проверяю фактические ответы и фиксирую результаты.

**Мой фокус сейчас:**
- функциональное тестирование и тестовая документация;
- тестирование REST API в Postman;
- базовые проверки ответов сервера;
- базовые SQL-запросы и работа с SQLite.

> Моя цель — не просто получить статус <code>200 OK</code>, а проверить, соответствует ли ответ требованиям и ожиданиям.

## 🧪 Что тестировал

### 1. Maps API — Rahul Shetty Academy

Учебный REST API для работы с географическими локациями. Проверял основные CRUD-операции:

| Метод | Сценарий | Что проверял |
|:---:|---|---|
| <code>POST</code> | Добавление локации | Создание записи и получение идентификатора |
| <code>GET</code> | Получение локации | Наличие и корректность данных в JSON |
| <code>PUT</code> | Изменение адреса | Успешное обновление и обработку некорректного ID |
| <code>DELETE</code> | Удаление локации | Удаление существующей и обработку несуществующей записи |

**Дополнительные проверки:**
- позитивные и негативные сценарии;
- HTTP Status Codes и содержимое ответа;
- значения, типы и наличие полей;
- проверки <code>null</code> / <code>not null</code>;
- числовые диапазоны;
- ожидаемые строки и частичное совпадение текста.

### 2. Дополнительная практика API

| Учебный API | Сценарии |
|---|---|
| **Swagger Petstore** | Создание заказа, проверка поля <code>quantity</code>, значения и числового диапазона |
| **Chuck Norris API** | Проверка HTTP-статуса, JSON-ответа и частичного совпадения текста |

Для проверки результатов использовал встроенные возможности Postman: проверял статус-коды, значения полей и содержимое ответов.

### 3. Ручное тестирование и тестовая документация

В отдельных учебных заданиях прорабатывал два функциональных блока:

**Регистрация и авторизация**
- чек-листы;
- тест-кейсы;
- тестовые наборы;
- баг-репорт.

**Написание и отправка сообщений**
- чек-листы;
- тест-кейсы;
- тестовые наборы.

В репозитории сохранены PDF-документы с примерами тестовой документации. Название исходного приложения в материалах не зафиксировано, поэтому здесь описаны именно проверяемые функциональные модули.

### 4. SQL и базы данных

Работал с учебной SQLite-базой автомобилей: создавал таблицу, добавлял записи и проверял выборки.

Практиковал:
- <code>CREATE TABLE</code>, <code>INSERT INTO</code>;
- <code>SELECT</code>, <code>WHERE</code>;
- <code>ORDER BY</code>, <code>LIMIT</code>.

Примеры запросов и результатов находятся в папке [SQL](./SQL/).

## 🧰 Инструменты

<p>
  <img src="https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white" alt="Postman" />
  <img src="https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQLite" />
  <img src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub" />
</p>

| Инструмент | Для чего использовал |
|---|---|
| Postman | Отправка HTTP-запросов, проверка API-ответов и базовые проверки результатов |
| SQLite | Учебная база данных и SQL-запросы |
| DB Browser for SQLite | Создание таблиц и просмотр результатов запросов |
| GitHub | Хранение и демонстрация портфолио |

## 📁 Структура репозитория

| Папка | Что внутри |
|---|---|
| [Документация Регистрации и авторизации](./Документация%20Регистрации%20и%20авторизации/) | PDF: чек-лист, тест-кейсы, тестовый набор и баг-репорт |
| [Документация функционала написания и отправки сообщений](./Документация%20функционала%20написания%20и%20отправки%20сообщений/) | PDF: чек-лист, тест-кейсы и тестовый набор |
| [Коллекция Postman](./Коллекция%20Postman/) | Скриншоты CRUD-запросов к Maps API |
| [Postman тесты](./Postman%20тесты/) | Примеры проверок запросов и результаты во вкладке Test Results |
| [SQL](./SQL/) | Примеры SQL-запросов и результаты выполнения |

## 🔎 Как посмотреть результаты

**Ручное тестирование**
1. Открой одну из папок с документацией.
2. Перейди в PDF с чек-листом, тест-кейсами или тестовым набором.
3. В папке регистрации и авторизации также открой <code>баг-репорт.pdf</code>, чтобы посмотреть пример оформления дефекта.

**API-тестирование**
1. Открой [Коллекция Postman](./Коллекция%20Postman/) и выбери CRUD-сценарий.
2. Посмотри запрос, параметры, тело запроса и ответ сервера на скриншоте.
3. Затем открой [Postman тесты](./Postman%20тесты/) — там видны проверки запросов и результаты во вкладке **Test Results**.

**SQL**
1. Открой [SQL](./SQL/).
2. Посмотри запрос и таблицу с возвращёнными строками на скриншоте.

> **Как читать Test Results:** <code>PASSED</code> означает, что проверка совпала с ожидаемым результатом. <code>FAILED</code> означает, что assertion не совпал с фактическим ответом. Это повод проанализировать данные и ожидания; сам по себе failed assertion ещё не доказывает дефект приложения.

## 📊 Активность на GitHub

<div align="center">

  <img src="https://capsule-render.vercel.app/api?type=rect&color=0:141E30,50:243B55,100:4B79A1&height=95&section=header&text=МОЯ%20АКТИВНОСТЬ&fontSize=28&fontColor=ffffff&animation=fadeIn&fontAlignY=55" width="100%" alt="Моя активность на GitHub" />

  <br/>

  <img src="https://github-readme-stats.vercel.app/api?username=bobr475&show_icons=true&include_all_commits=true&hide_border=true&theme=tokyonight&locale=ru" alt="Статистика GitHub на русском языке" />

  <br/>

  <img width="100%" src="https://github-readme-activity-graph.vercel.app/graph?username=bobr475&custom_title=Активность%20за%20последние%2031%20день&theme=tokyo-night&hide_border=true&area=true&radius=10&height=300" alt="График активности GitHub за последние 31 день" />

</div>

📌 **Что отображается:**
- 📈 **Статистика профиля** — общие показатели активности GitHub.
- 🗓️ **График вкладов** — изменения активности за последние 31 день.
- 🔄 **Автоматическое обновление** — карточки получают данные из GitHub через внешние сервисы; обновление может происходить с задержкой из-за кэширования.

## 📬 Контакты

<div align="center">

  <h3>💬 Будем на связи!</h3>
  <p>Ищу возможность начать карьеру в QA и открыт к предложениям о работе на позицию Junior QA.<br/>Буду рад обратной связи и знакомству! 🤝</p>

  <a href="https://t.me/Iroslavlove">
    <img src="https://img.shields.io/badge/Telegram-%40Iroslavlove-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Написать в Telegram" />
  </a>
  &nbsp;
  <a href="mailto:pabgmobael32@gmail.com">
    <img src="https://img.shields.io/badge/Email-%20Написать-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Написать на email" />
  </a>

  <p>📨 <b>Telegram</b> — для быстрого общения</p>
  <p>✉️ <b>Email</b> — для предложений и подробных вопросов</p>
  <p>🚀 Открыт к новым знакомствам, обратной связи и предложениям по Junior QA.</p>

</div>

---

## 🎯 Что дальше

Планирую расширять портфолио: добавлять новые тест-кейсы и баг-репорты, сохранять Postman-коллекции в импортируемом JSON-формате и углублять практику API и SQL.

---

<div align="center">
  **Спасибо, что заглянули в мой репозиторий!**

  <a href="https://github.com/bobr475?tab=repositories">Мои репозитории</a> ·
  <a href="https://github.com/bobr475/QA-Testing">QA-Testing</a>

  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:4B79A1,50:243B55,100:141E30&height=100&section=footer" width="100%" alt="Footer decoration" />
</div>
