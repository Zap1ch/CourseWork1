# Startup Validator — AI-асистент для валідації ідей тех-стартапів

Кросплатформний застосунок, який аналізує ідею стартапу за методикою **NABC**
(Need, Approach, Benefit, Competition) за допомогою Google Gemini та RAG.
Один сервер з REST API (Node.js) і два клієнти, які працюють з ним однаково:
основний клієнт на C# (.NET 10, Blazor) і вебклієнт на React.

![Головний екран](docs/screenshots/main.png)

## Як це працює

1. Користувач реєструється або входить в акаунт.
2. Вводить опис ідеї стартапу (від 20 до 2000 символів).
3. Сервер шукає схожі фрагменти в базі знань (RAG, локальна багатомовна модель embeddings).
4. Gemini аналізує ідею за NABC з урахуванням знайденого контексту.
5. Результат зберігається в MySQL і доступний в історії. Кожен користувач бачить лише свої ідеї.

![Результат аналізу NABC](docs/screenshots/nabc-result.png)

## Архітектура

![Архітектура](docs/screenshots/architecture.png)

```
Blazor-клієнт (src/Web, порт 5090) ──┐
                                     ├── HTTP + JSON, JWT ──►  Backend API (backend/, порт 3000)  ──►  MySQL
React-клієнт  (client/, порт 5173) ──┘                                │
                                                                       ├──►  RAG: база знань + embeddings
                                                                       └──►  Google Gemini
```

Клієнти не мають доступу до бази даних і не містять бізнес-логіки: вони знають лише адресу API,
маршрути і формат JSON. Усі перевірки, збереження й AI-аналіз виконуються на сервері,
тому обидва клієнти бачать ті самі дані під тим самим акаунтом.

![Один акаунт в обох клієнтах](docs/screenshots/two-clients.png)

## Кросплатформність

Кросплатформність забезпечується на трьох рівнях:

- **Спільний REST API.** Сервер спілкується з клієнтами через HTTP і JSON, тому до нього може під'єднатися клієнт на будь-якій мові без змін на сервері.
- **Переносний код .NET.** Бібліотека `src/Core` (контракти API і `StartupApiClient`) не залежить від інтерфейсу і збирається під `net10.0`.
- **Адаптивний браузерний інтерфейс.** На вузькому екрані бічна панель перетворюється на верхній рядок, світла або темна тема вибирається за налаштуваннями системи.

Адреса API не записана в коді: для Blazor це `Api:BaseUrl`, для React — `VITE_API_BASE_URL`.

Що перевірено:

| Де | Що запускалося | Результат |
|---|---|---|
| Windows | сервер, Blazor-клієнт, React-клієнт, тести | працює |
| Телефон (iPhone, браузер) | Blazor-клієнт у спільній Wi-Fi мережі | вхід і робота з ідеями працюють |
| Linux (Ubuntu у WSL 2) | `dotnet test`; Blazor-клієнт, підключений до сервера на Windows | 7 з 7 тестів пройдено, клієнт працює |

<p>
  <img src="docs/screenshots/phone.png" alt="Blazor-клієнт на телефоні" height="420">
  <img src="docs/screenshots/linux-wsl.png" alt="Blazor-клієнт у Linux (WSL)" height="420">
</p>

## Стек

- **Blazor-клієнт:** .NET 10, C#, Blazor Web App (Interactive Server), xUnit
- **React-клієнт:** React, TypeScript, Vite, react-router-dom
- **Сервер:** Node.js, Express 5, MySQL 8, JWT, bcrypt
- **AI:** Google Gemini 2.5 Flash (LangChain), `@xenova/transformers` (модель `paraphrase-multilingual-MiniLM-L12-v2`), MemoryVectorStore

## Структура

```
src/
├── Core/              # контракти API і HTTP-клієнт StartupApiClient (без інтерфейсу)
└── Web/               # Blazor-клієнт: сторінки, бічна панель, стилі
tests/
└── Core.Tests/        # модульні тести клієнта API (xUnit)
backend/
├── ai/                # embeddings, RAG, промпт, аналіз через Gemini
├── config/            # змінні середовища, підключення до MySQL
├── controllers/       # обробка HTTP-запитів і перевірка даних
├── database/          # SQL-схема бази даних
├── knowledge_base/    # тексти для RAG (.txt)
├── middleware/        # перевірка JWT
├── routes/            # маршрути API
├── services/          # робота з БД (користувачі, ідеї)
├── utils/             # допоміжні функції
└── server.js          # запуск сервера
client/                # React-клієнт, працює з тим самим API
frontend/              # стара HTML-версія (не використовується)
docs/screenshots/      # скріншоти для README
StartupValidator.slnx  # .NET solution (Core, Web, Core.Tests)
```

## Запуск

Потрібно: .NET SDK 10, Node.js 20+, MySQL 8, ключ Gemini API.

### 1. База даних

Створіть базу в MySQL, виберіть її і виконайте `backend/database/schema.sql`:

```sql
CREATE DATABASE startup_validator;
USE startup_validator;
-- далі виконати вміст schema.sql
```

### 2. Сервер (порт 3000)

```bash
cd backend
cp .env.example .env    # заповніть значення в .env
npm install
npm run dev
```

Обов'язкові змінні в `.env`: `DB_HOST`, `DB_USER`, `DB_NAME`, `JWT_SECRET`, `GEMINI_API_KEY`.
Якщо якоїсь немає, сервер виведе помилку і не запуститься.
Сервер готовий, коли в терміналі з'являться рядки `[RAG] База знань готова. Фрагментів: 20`
і `Server running on http://localhost:3000`.

### 3. Blazor-клієнт (порт 5090)

З кореня репозиторію, коли сервер уже запущений:

```bash
dotnet run --project src/Web --urls http://localhost:5090
```

Відкрити `http://localhost:5090`.

### 4. React-клієнт (порт 5173)

```bash
cd client
npm install
npm run dev
```

Відкрити `http://localhost:5173`. Адреса API за замовчуванням — `http://localhost:3000/api`,
змінити її можна змінною `VITE_API_BASE_URL` у файлі `client/.env`.

### 5. Тести

```bash
dotnet test
```

Тести перевіряють `StartupApiClient` через підробний HTTP-обробник, тому запущений сервер для них не потрібен.

### Відкрити Blazor-клієнт з телефона

Комп'ютер і телефон мають бути в одній Wi-Fi мережі.

```bash
dotnet run --project src/Web --urls http://0.0.0.0:5090
```

На телефоні відкрити `http://<IP комп'ютера>:5090` (IP видно в `ipconfig`).
Якщо сторінка не відкривається, дозвольте вхідні з'єднання на порт 5090 у брандмауері.

### Запустити Blazor-клієнт у Linux (WSL)

Сервер працює на Windows, клієнт — в Ubuntu. Адреса API передається змінною середовища, код не змінюється:

```bash
ip route | grep default     # IP Windows — третє слово в рядку
Api__BaseUrl=http://<IP Windows>:3000/ dotnet run --project src/Web --urls http://localhost:5090
```

Відкрити `http://localhost:5090` у браузері на Windows.

## Конфігурація Blazor-клієнта

Адреса сервера задається в `src/Web/appsettings.json`, у коді сторінок її немає:

```json
"Api": {
  "BaseUrl": "http://localhost:3000/"
}
```

## Де виконується код Blazor

Клієнт працює в режимі **Interactive Server**. C#-код сторінок виконується на сервері Blazor,
а браузер отримує лише оновлення інтерфейсу через з'єднання SignalR. Запити до API надсилає
сервер Blazor, а не браузер, тому CORS для них не потрібен (для React-клієнта CORS на сервері ввімкнено).
Вхід користувача зберігається в браузері в зашифрованому вигляді (`ProtectedLocalStorage`),
тож після оновлення сторінки сесія не губиться.

## API

| Метод | Адреса | Опис | Токен |
|---|---|---|---|
| POST | `/api/register` | Реєстрація | — |
| POST | `/api/login` | Вхід, повертає JWT | — |
| GET | `/api/ideas` | Історія ідей користувача | ✓ |
| GET | `/api/idea/:id` | Одна ідея з аналізом | ✓ |
| POST | `/api/analyze` | Аналіз нової ідеї | ✓ |

Помилки валідації повертаються з кодом 400 і текстом у полі `error` або `message`,
відсутній токен дає 401, недійсний або прострочений — 403, неіснуюча або чужа ідея — 404.

## Обмеження

- Застосунок призначений для локального запуску, розгортання на сервері немає.
- База знань зберігається в пам'яті і будується заново при кожному запуску сервера.
- Аналіз триває 10–30 секунд, бо залежить від відповіді Gemini.
- Токен діє 2 години, оновлення токена і відновлення пароля немає.
