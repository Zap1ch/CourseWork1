# Startup Validator — AI-асистент для валідації ідей тех-стартапів

> *Кросплатформний застосунок, який аналізує ідею технологічного стартапу за методикою NABC за допомогою Google Gemini та власної бази знань (RAG).*

![Головний екран](docs/screenshots/main.png)

---

## Автор

- **ПІБ**: Павлюк Тарас Романович
- **Група**: ФеІ-36
- **Керівник**: Галяткін О. О., асистент кафедри системного проектування
- **Дата виконання**: 17.12.2026

---

## Загальна інформація

- **Тип проєкту**: кросплатформний застосунок — сервер REST API і два вебклієнти (Blazor і React), які працюють з ним однаково
- **Мови програмування**: C# (.NET 10), JavaScript (Node.js), TypeScript, SQL
- **Фреймворки / Бібліотеки**:
  - Blazor-клієнт: Blazor Web App (Interactive Server), xUnit
  - Сервер: Express 5, mysql2, jsonwebtoken, bcryptjs, dotenv, cors
  - AI: LangChain, Google Gemini 2.5 Flash, @xenova/transformers (модель `paraphrase-multilingual-MiniLM-L12-v2`), MemoryVectorStore
  - React-клієнт: React 19, React Router 7, Vite
- **База даних**: MySQL 8
- **Репозиторій**: https://github.com/Zap1ch/CourseWork1 (гілка `main`)

---

## Опис функціоналу

- Реєстрація та вхід користувачів (пароль зберігається як хеш bcrypt, доступ за токеном JWT на 2 години)
- AI-аналіз ідеї стартапу за методикою NABC: Need (потреба), Approach (підхід), Benefit (вигоди на витрати), Competition (конкуренція)
- RAG: сервер шукає в базі знань із 6 тематичних файлів 5 найближчих фрагментів і додає їх у промпт
- Збереження ідей і результатів аналізу в MySQL, історія ідей кожного користувача
- Ізоляція даних: користувач бачить лише свої ідеї; захист промпту від ін'єкцій інструкцій
- Один REST API для двох клієнтів: під тим самим акаунтом обидва показують ту саму історію
- Адаптивний інтерфейс: на вузькому екрані бічна панель стає верхнім рядком, тема світла або темна за налаштуваннями системи

---

## Архітектура і кросплатформність

![Архітектура](docs/screenshots/architecture.png)

```
Blazor-клієнт (src/Web, порт 5090) ──┐
                                     ├── HTTP + JSON, JWT ──>  Backend API (backend/, порт 3000)  ──>  MySQL
React-клієнт  (client/, порт 5173) ──┘                                │
                                                                       ├──>  RAG: база знань + embeddings
                                                                       └──>  Google Gemini
```

Клієнти не мають доступу до бази даних і не містять бізнес-логіки: вони знають лише адресу API, маршрути і формат JSON. Кросплатформність забезпечується на трьох рівнях:

- **Спільний REST API.** До сервера може під'єднатися клієнт на будь-якій мові без змін на сервері.
- **Переносна бібліотека `src/Core`.** Контракти API і клієнт `StartupApiClient` не залежать від інтерфейсу і збираються під `net10.0`.
- **Адаптивний браузерний інтерфейс.** Адреса API не записана в коді: для Blazor це `Api:BaseUrl`, для React — `VITE_API_BASE_URL`.

| Де | Що запускалося | Результат |
|---|---|---|
| Windows | сервер, Blazor-клієнт, React-клієнт, тести | працює |
| Телефон (iPhone, браузер) | Blazor-клієнт у спільній Wi-Fi мережі | вхід і робота з ідеями працюють |
| Linux (Ubuntu у WSL 2) | `dotnet test`; Blazor-клієнт, підключений до сервера на Windows | 7 з 7 тестів пройдено, клієнт працює |

---

## Опис основних класів / файлів

| Клас / Файл | Призначення |
|---|---|
| `backend/server.js` | Запуск сервера: маршрути API, побудова бази знань, прослуховування порту 3000 |
| `backend/config/env.js` | Читання `.env` і перевірка п'яти обов'язкових змінних |
| `backend/config/db.js` | Пул з'єднань з MySQL |
| `backend/routes/authRoutes.js` | Маршрути `/api/register`, `/api/login` |
| `backend/routes/ideaRoutes.js` | Захищені маршрути `/api/ideas`, `/api/idea/:id`, `/api/analyze` |
| `backend/middleware/authMiddleware.js` | Перевірка токена JWT (401 — немає токена, 403 — недійсний) |
| `backend/controllers/authController.js` | Перевірка даних реєстрації та входу |
| `backend/controllers/ideaController.js` | Історія ідей, перегляд однієї ідеї, перевірка тексту і запуск аналізу |
| `backend/services/authService.js` | Хешування паролів bcrypt, видача JWT |
| `backend/services/ideaService.js` | Параметризовані SQL-запити до таблиці `ideas` |
| `backend/ai/embeddingsService.js` | Локальна багатомовна модель векторних представлень |
| `backend/ai/ragService.js` | Розбиття бази знань на 20 фрагментів, векторне сховище, пошук `searchContext` |
| `backend/ai/promptService.js` | Системний промпт: критерії NABC, правила чесної оцінки, захист від ін'єкцій |
| `backend/ai/analysisService.js` | Ланцюжок LangChain -> Gemini, розбір JSON-відповіді |
| `backend/utils/cleanAIField.js` | Перетворення полів відповіді AI на звичайний текст |
| `backend/knowledge_base/*.txt` | 6 файлів бази знань (NABC, валідація ідей, ринок, бізнес-моделі, конкуренти, причини невдач) |
| `backend/database/schema.sql` | Створення таблиць `users` і `ideas` |
| `src/Core/Contracts/*.cs` | Моделі запитів і відповідей API (`AuthContracts`, `IdeaContracts`) |
| `src/Core/Services/StartupApiClient.cs` | HTTP-клієнт до REST API: вхід, реєстрація, історія, аналіз |
| `src/Core/Services/ApiResult.cs` | Результат виклику API: дані або зрозуміле повідомлення про помилку |
| `src/Web/Program.cs` | Точка входу Blazor: адреса API з `appsettings.json`, реєстрація сервісів |
| `src/Web/Services/AuthSession.cs` | Сесія користувача, токен у `ProtectedLocalStorage` |
| `src/Web/Services/IdeasState.cs` | Сповіщення бічної панелі про зміну списку ідей |
| `src/Web/Components/Pages/*.razor` | Сторінки `Login`, `Register`, `Analyze`, `Ideas`, `IdeaView` |
| `src/Web/Components/NabcView.razor` | Чотири блоки результату N, A, B, C |
| `src/Web/Components/Layout/NavMenu.razor` | Бічна панель: нова ідея, історія, вихід |
| `tests/Core.Tests/StartupApiClientTests.cs` | 7 модульних тестів `StartupApiClient` (xUnit) |
| `tests/Core.Tests/FakeHandler.cs` | Підробний HTTP-обробник для тестів без сервера |
| `client/src/services/api.ts` | Обгортка `apiRequest` для запитів React-клієнта |
| `client/src/context/AuthContext.tsx` | Стан входу в React-клієнті |
| `client/src/pages/*.tsx` | Сторінки React-клієнта (вхід, реєстрація, аналіз, історія, ідея) |

---

## Як запустити проєкт "з нуля"

### 1. Встановлення інструментів

- Git
- Node.js v24.14.1 + npm v11.11.0
- .NET SDK 10.0.400
- MySQL Server 8.0.43 (за бажанням — MySQL Workbench 8.0)
- Ключ Google Gemini API: https://aistudio.google.com/apikey
- Сучасний браузер (перевірено в Google Chrome)

### 2. Клонування репозиторію

```bash
git clone https://github.com/Zap1ch/CourseWork1.git
cd CourseWork1
```

### 3. Створення бази даних

У MySQL створіть базу, виберіть її і виконайте вміст файлу `backend/database/schema.sql`:

```sql
CREATE DATABASE startup_validator;
USE startup_validator;
-- далі виконати вміст backend/database/schema.sql
```

### 4. Встановлення залежностей

```bash
# Сервер
cd backend
npm install

# React-клієнт
cd ../client
npm install
```

Залежності Blazor-клієнта і тестів .NET завантажує автоматично під час першого `dotnet run` або `dotnet test`.

### 5. Створення `.env` файлів

#### Для backend (`backend/.env`, шаблон — `backend/.env.example`):

```
DB_HOST=localhost
DB_USER=root
DB_PASSWORD=ваш_пароль_MySQL
DB_NAME=startup_validator
JWT_SECRET=довгий_випадковий_рядок
GEMINI_API_KEY=ваш_ключ_Gemini
PORT=3000
```

`DB_HOST`, `DB_USER`, `DB_NAME`, `JWT_SECRET` і `GEMINI_API_KEY` обов'язкові: якщо якоїсь немає, сервер виведе помилку і не запуститься.

#### Для React-клієнта (необов'язково, `client/.env`):

```
VITE_API_BASE_URL=http://localhost:3000/api
```

Адреса сервера для Blazor-клієнта задається в `src/Web/appsettings.json` (`"Api": { "BaseUrl": "http://localhost:3000/" }`).

### 6. Запуск

```bash
# Сервер (порт 3000)
cd backend
npm run dev

# Blazor-клієнт (порт 5090), з кореня репозиторію, в окремому терміналі
dotnet run --project src/Web --urls http://localhost:5090

# React-клієнт (порт 5173), в окремому терміналі
cd client
npm run dev
```

Сервер готовий, коли в терміналі з'являться рядки `[RAG] База знань готова. Фрагментів: 20` і `Server running on http://localhost:3000`. Під час першого запуску сервер завантажує модель векторних представлень, тому потрібен інтернет і старт триває довше.

Після запуску відкрити `http://localhost:5090` (Blazor) або `http://localhost:5173` (React).

### 7. Тести

```bash
dotnet test
```

Тести перевіряють `StartupApiClient` через підробний HTTP-обробник, тому сервер, MySQL і Gemini для них не потрібні.

### Відкрити Blazor-клієнт з телефона

Комп'ютер і телефон мають бути в одній Wi-Fi мережі:

```bash
dotnet run --project src/Web --urls http://0.0.0.0:5090
```

На телефоні відкрити `http://<IP комп'ютера>:5090` (IP видно в `ipconfig`).

### Запустити Blazor-клієнт у Linux (WSL)

Сервер працює на Windows, клієнт — в Ubuntu. Адреса API передається змінною середовища, код не змінюється:

```bash
ip route | grep default     # IP Windows — третє слово в рядку
Api__BaseUrl=http://<IP Windows>:3000/ dotnet run --project src/Web --urls http://localhost:5090
```

---

## API приклади

Захищені маршрути потребують заголовка `Authorization: Bearer <token>`.

### Авторизація

**POST /api/register**

```json
{
  "email": "user@example.com",
  "password": "123456"
}
```

**Response:**

```json
{
  "success": true,
  "message": "User created"
}
```

**POST /api/login**

```json
{
  "email": "user@example.com",
  "password": "123456"
}
```

**Response:**

```json
{
  "success": true,
  "token": "jwt_token_here"
}
```

---

### Ідеї

**POST /api/analyze** — аналіз нової ідеї (від 20 до 2000 символів)

```json
{
  "idea_text": "Мобільний застосунок, який з'єднує студентів молодших курсів зі старшокурсниками для платних онлайн-консультацій..."
}
```

**Response:**

```json
{
  "id": 13,
  "need": "Цільовою аудиторією є студенти молодших курсів...",
  "approach": "Технічний підхід полягає в розробці мобільного застосунку...",
  "benefit": "Головна вигода для молодшокурсника полягає в економії часу...",
  "competition": "Прямими конкурентами є існуючі платформи для репетиторів..."
}
```

**GET /api/ideas** — історія ідей користувача, від новіших до старіших

```json
[
  {
    "id": 13,
    "idea_text": "Мобільний застосунок, який з'єднує студентів...",
    "created_at": "2026-12-13T13:19:41.000Z"
  }
]
```

**GET /api/idea/:id** — одна ідея з повним аналізом (поля `id`, `user_id`, `idea_text`, `need`, `approach`, `benefit`, `competition`, `created_at`). Чужа або неіснуюча ідея дає 404.

### Помилки

| Код | Коли | Приклад відповіді |
|---|---|---|
| 400 | Некоректні дані | `{ "error": "Idea is too short. Describe it in at least 20 characters." }`, `{ "success": false, "message": "Invalid email or password" }` |
| 401 | Немає токена | `Unauthorized` |
| 403 | Токен недійсний або прострочений | `Forbidden` |
| 404 | Ідею не знайдено | `{ "error": "Not found" }` |
| 500 | Збій аналізу або бази даних | `{ "error": "Analysis failed. Please try again later." }` |

---

## Інструкція для користувача

Інструкцію наведено для Blazor-клієнта; React-клієнт має ті самі сторінки й вигляд.

1. **Реєстрація і вхід**:
   - на сторінці «Створити акаунт» введіть email, пароль (від 6 символів) і повторіть пароль, натисніть `Зареєструватися`
   - на сторінці «З поверненням» введіть email і пароль, натисніть `Увійти`

2. **Аналіз ідеї** (сторінка «Яку ідею перевіримо?»):
   - опишіть ідею: для кого продукт, яку проблему він вирішує і як заробляє (від 20 до 2000 символів)
   - натисніть кнопку зі стрілкою — з'явиться статус «Аналізую ідею…» (10–30 секунд)
   - результат «Аналіз за методикою NABC» показує чотири блоки: Need, Approach, Benefit, Competition

3. **Бічна панель**:
   - `Нова ідея` — повернутися до введення нової ідеї
   - `Історія` — останні ідеї, клік відкриває збережений аналіз
   - `Усі ідеї` — повний список ідей із датами
   - `Вийти` — завершити сесію

На телефоні бічна панель стає верхнім рядком з кнопками `+ Нова ідея`, `Історія`, `Вийти`.

---

## Приклади / скриншоти

Результат аналізу за методикою NABC:

![Результат аналізу NABC](docs/screenshots/nabc-result.png)

Один акаунт в обох клієнтах (зліва Blazor, справа React):

![Один акаунт в обох клієнтах](docs/screenshots/two-clients.png)

Сторінка «Усі ідеї» зі списком ідей користувача:

![Сторінка «Усі ідеї»](docs/screenshots/ideas-list.png)

Blazor-клієнт на телефоні і в Linux (WSL):

<p>
  <img src="docs/screenshots/phone.png" alt="Blazor-клієнт на телефоні" height="420">
  <img src="docs/screenshots/linux-wsl.png" alt="Blazor-клієнт у Linux (WSL)" height="420">
</p>

---

## Проблеми і рішення

| Проблема | Рішення |
|---|---|
| Сервер одразу завершується з повідомленням «у файлі .env немає змінної …» | Заповнити названу змінну в `backend/.env` |
| Перший запуск сервера триває довго | Завантажується модель векторних представлень; потрібен інтернет, далі модель береться з кешу |
| Клієнт показує «Сервер недоступний. Перевірте, чи запущено backend.» | Запустити сервер (`npm run dev`) і перевірити адресу API (`Api:BaseUrl` або `VITE_API_BASE_URL`) |
| Клієнт показує «Сесія завершилась. Увійдіть знову.» | Токен JWT діє 2 години — увійти повторно |
| `dotnet run` без параметрів відкриває клієнт на іншому порту | Запускати з `--urls http://localhost:5090` |
| Сторінка Blazor показує «Trying to reconnect to the server» | Процес Blazor-клієнта зупинено — запустити `dotnet run` знову |
| З телефона сторінка не відкривається | Запустити клієнт з `--urls http://0.0.0.0:5090`, дозволити порт 5090 у брандмауері, підключити телефон до тієї самої мережі |
| Blazor-клієнт у WSL не бачить сервер на Windows | Передати адресу Windows змінною `Api__BaseUrl=http://<IP Windows>:3000/` |
| Команда `wsl` відкриває не Ubuntu | Запускати `wsl -d Ubuntu` |
| Колація таблиць відрізняється від `schema.sql` | `ALTER TABLE назва CONVERT TO CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;` |
| У полі Need з'явилось «Error», а в Approach — сирий текст | Gemini повернув неповний JSON; відповідь збережено як текст — повторити аналіз |
| Англомовна модель погано знаходила фрагменти для українських ідей | Використано багатомовну модель `paraphrase-multilingual-MiniLM-L12-v2` |

---

## Обмеження

- Застосунок призначений для локального запуску, розгортання на сервері немає.
- База знань зберігається в пам'яті і будується заново при кожному запуску сервера.
- Аналіз триває 10–30 секунд, бо залежить від відповіді Gemini.
- Оновлення токена і відновлення пароля немає.

---

## Використані джерела / література

- Carlson C. R., Wilmot W. W. Innovation: The Five Disciplines for Creating What Customers Want (методика NABC)
- Lewis P. et al. Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks — https://arxiv.org/abs/2005.11401
- ASP.NET Core Blazor — https://learn.microsoft.com/aspnet/core/blazor/
- Introduction to .NET — https://learn.microsoft.com/dotnet/core/introduction
- LangChain.js Documentation — https://docs.langchain.com/oss/javascript/langchain/overview
- Gemini API documentation — https://ai.google.dev/gemini-api/docs
- Transformers.js — https://huggingface.co/docs/transformers.js
- paraphrase-multilingual-MiniLM-L12-v2 — https://huggingface.co/sentence-transformers/paraphrase-multilingual-MiniLM-L12-v2
- Express — https://expressjs.com/
- MySQL 8.0 Reference Manual — https://dev.mysql.com/doc/refman/8.0/en/
- JSON Web Token (JWT), RFC 7519 — https://www.rfc-editor.org/rfc/rfc7519
- React — https://react.dev/
- xUnit.net — https://xunit.net/
