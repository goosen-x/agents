# Project Pipeline Agents

Коллекция специализированных AI-агентов для полного цикла разработки продукта.
Агенты работают в связке, передавая информацию друг другу через `handoff.md`.

## Поток информации

```
product-strategist  →  PRD, user stories, требования
        ↓
brand-architect     →  Бренд-гайд, токены, tone of voice
        ↓
ux-ui-designer      →  Wireframes, компоненты, состояния
        ↓
frontend-developer  →  React/Next.js компоненты
        ↓
backend-developer   →  API, база данных, авторизация
        ↓
qa-engineer         →  Тесты, баг-репорты
        ↓
devops-engineer     →  CI/CD, деплой, мониторинг
        ↓
content-writer      →  Тексты UI, маркетинг
        ↓
seo-optimizer       →  SEO оптимизация
```

## Структура проекта

```
agents/
├── README.md
├── handoff.md                 # Передача данных между агентами
├── product-strategist.md      # Требования и приоритизация
├── brand-architect.md         # Бренд и визуальная система
├── ux-ui-designer.md          # UX/UI и wireframes
├── frontend-developer.md      # Frontend разработка
├── backend-developer.md       # Backend разработка
├── devops-engineer.md         # CI/CD и инфраструктура
├── qa-engineer.md             # Тестирование и QA
├── content-writer.md          # Контент и копирайтинг
└── seo-optimizer.md           # SEO оптимизация
```

## Быстрый старт

### Структура первого промпта

```
[Что создаём] + [Ключевые детали] + [Какие агенты запустить]
```

### Шаблон

```
Создай [тип приложения] для [целевая аудитория/задача].

Контекст:
- Платформа: [web/mobile/desktop]
- Стек: [технологии]
- Стиль: [визуальный стиль]
- Особенности: [ключевые фичи]

Запусти агентов последовательно:
1. product-strategist — [что сделать]
2. brand-architect — [что сделать]
3. ...

Используй handoff.md для передачи данных между агентами.
```

### Примеры первых промптов

**Минимальный:**
```
Создай landing page для студии йоги.
Запусти product-strategist, brand-architect, ux-ui-designer, frontend-developer.
```

**Стандартный:**
```
Создай SaaS-приложение для учёта личных финансов.

Контекст:
- Платформа: web (mobile-first)
- Стек: Next.js, Prisma, PostgreSQL
- Стиль: минимализм, тёмная тема
- Фичи: транзакции, категории, графики, бюджеты

Запусти агентов:
1. product-strategist — PRD и user stories
2. brand-architect — бренд в синих тонах
3. ux-ui-designer — мобильный интерфейс
4. frontend-developer — Next.js + shadcn/ui
5. backend-developer — API + Prisma
```

**Детальный:**
```
Создай маркетплейс для фрилансеров в сфере дизайна.

Контекст:
- Платформа: web
- Стек: Next.js 14, tRPC, Prisma, PostgreSQL, S3
- Стиль: современный, яркий, с акцентом на портфолио
- Целевая аудитория: дизайнеры и заказчики из СНГ

Ключевые фичи:
- Регистрация через email/Google
- Профили с портфолио
- Поиск и фильтры по навыкам
- Система заказов и оплаты
- Чат между исполнителем и заказчиком
- Отзывы и рейтинги

Запусти всех агентов по порядку:
1. product-strategist — полный PRD
2. brand-architect — яркий бренд
3. ux-ui-designer — все экраны
4. frontend-developer — Next.js + shadcn/ui
5. backend-developer — tRPC + Prisma
6. qa-engineer — e2e тесты
7. devops-engineer — Docker + Vercel
8. content-writer — тексты UI
9. seo-optimizer — мета-теги
```

### Что указывать в промпте

| Элемент | Обязательно | Пример |
|---------|-------------|--------|
| Тип продукта | Да | SaaS, landing, маркетплейс, dashboard |
| Целевая аудитория | Желательно | фрилансеры, стартапы, b2b |
| Платформа | Желательно | web, mobile, PWA |
| Стек | Опционально | Next.js, React Native |
| Визуальный стиль | Опционально | минимализм, неоморфизм |
| Ключевые фичи | Опционально | авторизация, чат, оплата |
| Какие агенты | Да | список агентов по порядку |

### Советы

- **Начинай с MVP** — не пытайся описать всё сразу, product-strategist поможет приоритизировать
- **Указывай стек** — если есть предпочтения, иначе агенты выберут сами
- **Выбирай агентов** — не обязательно запускать всех, выбери нужных для задачи
- **Handoff обязателен** — всегда указывай "Используй handoff.md"

---

## Агенты

| Агент | Входные данные | Выходные данные |
|-------|----------------|-----------------|
| **product-strategist** | Идея, рынок, конкуренты | PRD, user stories, приоритеты |
| **brand-architect** | PRD, ценности | Бренд-гайд, токены, tone of voice |
| **ux-ui-designer** | PRD, бренд-гайд | Wireframes, компоненты, состояния |
| **frontend-developer** | Wireframes, токены | React компоненты, стили |
| **backend-developer** | PRD, user stories | API, схема БД, эндпоинты |
| **qa-engineer** | Код, PRD | Тесты, баг-репорты |
| **devops-engineer** | Код, требования | Docker, CI/CD, мониторинг |
| **content-writer** | Бренд-гайд, wireframes | Тексты UI, маркетинг |
| **seo-optimizer** | Контент, требования | Мета-теги, семантика, Schema.org |

## Запуск Pipeline

### Полный цикл разработки

```
Создай приложение [описание].

Запусти агентов последовательно:
1. product-strategist — PRD и user stories
2. brand-architect — бренд-гайд и токены
3. ux-ui-designer — wireframes и компоненты
4. frontend-developer — React/Next.js
5. backend-developer — API и база данных
6. qa-engineer — тесты
7. devops-engineer — CI/CD
8. content-writer — тексты UI
9. seo-optimizer — SEO

Каждый агент должен:
- Прочитать handoff.md
- Взять данные от предыдущих агентов
- Записать свои результаты в handoff.md
- Создать файлы в проекте
```

### Пример промпта

```
Создай SaaS-приложение для трекинга привычек.

Запусти агентов:
1. product-strategist — PRD для habit tracker
2. brand-architect — минималистичный бренд, зелёные тона
3. ux-ui-designer — мобильный интерфейс
4. frontend-developer — Next.js + shadcn/ui
5. backend-developer — Prisma + PostgreSQL

Используй handoff.md для передачи данных.
```

### Пошаговый запуск

```
# Шаг 1
@product-strategist создай PRD для приложения медитации

# Шаг 2 (после завершения)
@brand-architect разработай бренд на основе PRD

# Шаг 3
@ux-ui-designer спроектируй интерфейс

# И так далее...
```

## Handoff

Файл `handoff.md` — центральный документ для передачи данных между агентами.

Каждый агент:
1. Читает `handoff.md` при запуске
2. Проверяет статус зависимостей (`depends_on`)
3. Меняет свой статус на `in_progress`
4. Заполняет секцию между маркерами `<!-- agent-name:start/end -->`
5. Меняет статус на `done`

## Установка

```bash
# Клонировать репозиторий
git clone https://github.com/your-repo/agents.git

# Скопировать в директорию Claude Code
cp -r agents/*.md ~/.claude/agents/
```

## Использование

Агенты активируются при описании задачи или вызываются явно:

```
"Создай PRD для приложения медитации" → product-strategist
"Разработай бренд-гайд" → brand-architect
"Спроектируй интерфейс" → ux-ui-designer
"Создай компонент кнопки" → frontend-developer
"Напиши API для авторизации" → backend-developer
"Покрой тестами" → qa-engineer
"Настрой CI/CD" → devops-engineer
"Напиши тексты для UI" → content-writer
"Оптимизируй для SEO" → seo-optimizer
```

## Формат агента

```yaml
---
name: agent-name
description: Краткое описание и когда использовать.
color: цвет
tools: Write, Read, MultiEdit, Bash, Grep, Glob, WebSearch, WebFetch
---

Системный промпт с:
- Правилами работы
- Основными задачами
- Форматом ответов
- Шаблонами и примерами
- Связями с другими агентами
```

## Принципы

1. **Связность** — агенты передают данные друг другу через handoff.md
2. **Компактность** — краткие промпты без воды
3. **Русский язык** — формальный, лаконичный стиль
4. **Markdown** — только markdown, без HTML
5. **Обращение на "ты"** — единый стиль коммуникации
