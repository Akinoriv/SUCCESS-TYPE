# Энерготипинг - Тест на определение типа продуктивности

Веб-приложение для прохождения психологического теста на определение энерготипа личности с персонализацией результатов.

## 🎯 О проекте

**Энерготипинг** — это система определения уровня энергии и концентрации человека через 12 вопросов. Результат помогает понять:

- Свой уровень энергии (низкий/высокий)
- Свой уровень концентрации (глубокий/широкий)
- Персональную стратегию достижения целей
- Подходящие профессии и дела

### 4 типа результата:

- **ИМПУЛЬС ⚡** — Высокая энергия + Широкий фокус
- **ФОКУС 💎** — Низкая энергия + Глубокий фокус
- **ТИТАН 👑** — Высокая энергия + Глубокий фокус
- **ЭФИР 🌌** — Низкая энергия + Широкий фокус

## 🚀 Быстрый старт

### Установка зависимостей

```bash
npm install --legacy-peer-deps
npm rebuild oxc-parser
npx prisma generate
```

### Настройка базы данных

1. Создай файл `.env`:

```env
DATABASE_URL="postgresql://user:password@localhost:5432/dbname"
NODE_ENV=development
NUXT_PUBLIC_APP_URL=http://localhost:3000
```

2. Примени миграции:

```bash
npx prisma migrate deploy
```

3. Заполни базу данными:

```bash
npx prisma db seed
```

### Запуск в режиме разработки

```bash
npm run dev
```

Приложение будет доступно на `http://localhost:3000`

### Сборка для production

```bash
npm run build
npm run preview
```

## 📁 Структура проекта

```
├── app/                    # Nuxt приложение
│   ├── pages/             # Страницы (роутинг)
│   │   ├── index.vue       # Главная (general landing)
│   │   ├── courses.vue     # Courses landing
│   │   └── quiz/           # Страницы теста
│   ├── components/         # Vue компоненты
│   ├── stores/             # Pinia stores
│   └── composables/        # Composables
├── server/                 # Backend (Nitro)
│   └── api/                # API endpoints
├── prisma/                 # Prisma ORM
│   ├── schema.prisma       # Схема БД
│   └── seed.ts            # Seed данные
└── public/                 # Статические файлы
```

## 🗄️ База данных

Проект использует **PostgreSQL** с Prisma ORM.

### Основные таблицы:

- `users` — пользователи
- `quiz_sessions` — сессии прохождения теста
- `quiz_results` — результаты теста
- `questions` — вопросы теста (12 вопросов)
- `landing_variants` — варианты лендингов для A/B тестов

Подробнее: [PRISMA_SCHEMA.md](./PRISMA_SCHEMA.md)

## 🧪 Модель теста

Тест состоит из **12 вопросов**:

- **Энергия (1-6)**: от 6 до 24 баллов
- **Фокус (7-12)**: от 6 до 24 баллов (меньше = глубже!)

**Пороги:**

- Энергия: 6-14 = низкая, 15-24 = высокая
- Фокус: 6-14 = глубокий, 15-24 = широкий

Подробнее: [TEST_MODEL_NEW.md](./TEST_MODEL_NEW.md)

## 🚂 Деплой на Railway

1. Запушь код на GitHub
2. Создай проект на [Railway](https://railway.app)
3. Подключи репозиторий
4. Добавь переменные окружения (см. [RAILWAY_QUICKSTART.md](./RAILWAY_QUICKSTART.md))
5. Railway автоматически задеплоит!

Подробнее: [RAILWAY_QUICKSTART.md](./RAILWAY_QUICKSTART.md)

## 📚 Документация

- [PROJECT_ARCHITECTURE.md](./PROJECT_ARCHITECTURE.md) — архитектура проекта
- [PRISMA_SCHEMA.md](./PRISMA_SCHEMA.md) — схема базы данных
- [TEST_MODEL_NEW.md](./TEST_MODEL_NEW.md) — модель теста (12 вопросов)
- [PERFORMANCE.md](./PERFORMANCE.md) — оптимизация производительности
- [RAILWAY_QUICKSTART.md](./RAILWAY_QUICKSTART.md) — быстрый старт на Railway

## 🛠️ Технологии

- **Frontend**: Nuxt 4, Vue 3, Tailwind CSS
- **Backend**: Nuxt Nitro (serverless)
- **Database**: PostgreSQL + Prisma ORM
- **Deployment**: Railway
- **Analytics**: Яндекс.Метрика
- **Payment**: ЮКасса (планируется)

## 📝 Скрипты

```bash
npm run dev          # Запуск dev сервера
npm run build        # Сборка для production
npm run preview      # Превью production сборки
npm run prisma:generate  # Генерация Prisma Client
npm run prisma:migrate   # Применение миграций
npm run prisma:seed      # Заполнение БД данными
```

## 🔧 Переменные окружения

```env
# База данных
DATABASE_URL=postgresql://...

# Приложение
NODE_ENV=production
NUXT_PUBLIC_APP_URL=https://your-domain.com

# Яндекс.Метрика
YANDEX_METRIKA_ID=98611746

# ЮКасса (опционально)
YOOKASSA_SHOP_ID=...
YOOKASSA_SECRET_KEY=...
```

## 📊 Аналитика

Проект интегрирован с **Яндекс.Метрикой** для отслеживания:

- Просмотры лендингов
- Старт теста
- Завершение теста
- Отправка feedback
- Конверсии

## 🤝 Вклад

1. Форкни репозиторий
2. Создай ветку (`git checkout -b feature/amazing-feature`)
3. Закоммить изменения (`git commit -m 'Add amazing feature'`)
4. Запушь в ветку (`git push origin feature/amazing-feature`)
5. Открой Pull Request

## 📄 Лицензия

Проект для личного использования.

---

**Вопросы?** Открой Issue или напиши на nika.nika1711+info@gmail.com
