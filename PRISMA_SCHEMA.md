# PRISMA SCHEMA REFERENCE

Актуальная схема базы данных проекта.

## Текущая схема

```prisma
generator client {
  provider = "prisma-client-js"
  binaryTargets = ["native", "debian-openssl-3.0.x"]
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

model User {
  id              String          @id @default(uuid())
  email           String?
  age             Int?
  gender          String?
  profileData     Json? 
  createdAt       DateTime        @default(now())
  quizSessions    QuizSession[]
  purchases       Purchase[]
  userAssignments UserAssignment[]
  @@map("users")
}

model QuizSession {
  id              String       @id @default(uuid())
  userId          String
  quizId          String
  startedAt       DateTime     @default(now())
  completedAt     DateTime?
  ipAddress       String?
  
  // Landing tracking
  landingCategory String?      // "courses", "career", "general"
  landingVariant  String?      // "courses-a", "courses-b", etc.
  utmSource       String?      // utm_source
  utmMedium       String?      // utm_medium
  utmCampaign     String?      // utm_campaign
  
  user            User         @relation(fields: [userId], references: [id])
  answers         TestAnswer[]
  result          QuizResult?
  
  @@index([landingCategory])
  @@index([landingVariant])
  @@map("quiz_sessions")
}

model QuizResult {
  id                   String      @id @default(uuid())
  sessionId            String      @unique
  resultType           String      // "impulse" | "focus" | "titan" | "aether"
  resultData           Json        // Полные данные результата
  satisfactionScore    Int?        // Оценка от 1 до 5
  satisfactionFeedback String?     // Текстовый отзыв (опционально)
  createdAt            DateTime    @default(now())
  session              QuizSession @relation(fields: [sessionId], references: [id])
  purchases            Purchase[]
  @@map("quiz_results")
}

model TestAnswer {
  id         String      @id @default(uuid())
  sessionId  String
  questionId String
  answer     String
  timestamp  DateTime    @default(now())
  session    QuizSession @relation(fields: [sessionId], references: [id])
  @@map("test_answers")
}

model Purchase {
  id            String     @id @default(uuid())
  userId        String
  resultId      String
  amount        Float
  paymentId     String     @unique
  paymentStatus String     @default("pending")
  gateway       String     @default("yookassa")
  paymentData   Json?
  createdAt     DateTime   @default(now())
  purchasedAt   DateTime?
  user          User       @relation(fields: [userId], references: [id])
  result        QuizResult @relation(fields: [resultId], references: [id])
  @@map("purchases")
}

model LandingVariant {
  id              String           @id @default(uuid())
  category        String           // "courses", "career", "general"
  name            String           // "Courses - Вариант A"
  slug            String           @unique // "courses-a"
  contentJson     Json             // Hero, painPoints, CTA, colors, SEO
  isActive        Boolean          @default(true)
  trafficSplit    Int              @default(50) // % трафика для A/B теста
  views           Int              @default(0)
  conversions     Int              @default(0)
  createdAt       DateTime         @default(now())
  userAssignments UserAssignment[]
  
  @@unique([category, slug])
  @@index([category, isActive])
  @@map("landing_variants")
}

model UserAssignment {
  id         String         @id @default(uuid())
  userId     String
  variantId  String
  assignedAt DateTime       @default(now())
  converted  Boolean        @default(false)
  user       User           @relation(fields: [userId], references: [id])
  variant    LandingVariant @relation(fields: [variantId], references: [id])
  @@unique([userId, variantId])
  @@map("user_assignments")
}

model Question {
  id          String   @id @default(uuid())
  order       Int      @unique
  textDefault String
  variations  Json     // { "default": "текст", "male": "текст для мужчин", "female": "текст для женщин" }
  type        String   // "choice" или "scale"
  options     Json     // { "A": { "text": "текст", "score": 1 }, "Б": {...} } или { "min": 1, "max": 10 }
  dimension   String   // "energy" или "focus"
  createdAt   DateTime @default(now())
  @@map("questions")
}

model AnalyticsEvent {
  id        String   @id @default(uuid())
  eventType String
  userId    String?
  sessionId String?
  variantId String?
  eventData Json?
  timestamp DateTime @default(now())
  @@index([eventType, timestamp])
  @@index([variantId, timestamp])
  @@map("analytics_events")
}
```

## Применение миграций

```bash
# Создать новую миграцию
npx prisma migrate dev --name migration_name

# Применить миграции в production
npx prisma migrate deploy

# Генерация Prisma Client
npx prisma generate
```

## Просмотр БД в браузере

```bash
npx prisma studio
```

---

## 📝 Структура данных в Json полях

### QuizResult.resultData

```json
{
  "title": "ИМПУЛЬС ⚡",
  "type": "impulse",
  "description": "Живая молния успеха...",
  "strengths": ["Скорость реакции 3000%", ...],
  "weaknesses": ["15 открытых вкладок", ...],
  "recommendations": ["Система 1-3-5", ...],
  "careers": ["Sales Manager", ...],
  "income": "150,000 - 300,000₽",
  "timeline": "3-6 месяцев до стабильного дохода"
}
```

### Question.variations

```json
{
  "default": "Текст вопроса по умолчанию",
  "male": "Текст для мужчин",
  "female": "Текст для женщин"
}
```

### Question.options (для type="choice")

```json
{
  "А": {
    "text": "Текст ответа",
    "score": 4
  },
  "Б": {
    "text": "Другой ответ",
    "score": 2
  }
}
```

### Question.options (для type="scale")

```json
{
  "min": 1,
  "max": 10,
  "labels": {
    "1": "Поверхностно",
    "5": "Средне",
    "10": "Очень глубоко"
  }
}
```

### LandingVariant.contentJson

```json
{
  "hero": {
    "headline": "Заголовок",
    "subheadline": "Подзаголовок"
  },
  "painPoints": [...],
  "cta": {
    "text": "Начать тест",
    "color": "#FF6B6B"
  },
  "seo": {
    "title": "SEO заголовок",
    "description": "SEO описание"
  }
}
```

---

## 🔄 Последние изменения

### [2024-10-28] Добавлено поле satisfactionFeedback
- **Таблица:** `quiz_results`
- **Поле:** `satisfactionFeedback String?`
- **Назначение:** Сохранение текстовых отзывов пользователей о точности результата
- **Миграция:** `20251028181659_add_satisfaction_feedback`

### [2024-10-27] Добавлена таблица Question
- **Таблица:** `questions`
- **Поля:** `variations Json`, `options Json`, `dimension String`
- **Назначение:** Хранение вопросов с персонализацией по полу

### [2024-10-26] Добавлены поля для landing tracking
- **Таблица:** `quiz_sessions`
- **Поля:** `landingCategory`, `landingVariant`, `utmSource`, `utmMedium`, `utmCampaign`
- **Назначение:** Отслеживание источника трафика для аналитики
