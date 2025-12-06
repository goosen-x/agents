# Project Pipeline Agents

Коллекция специализированных AI-агентов для полного цикла разработки продукта.
Агенты работают в связке, передавая информацию друг другу через `handoff.md`.

**Поддерживаемые платформы:** Claude Code, Qwen Code, opencode

## Установка

### Требования

- Git
- Один из AI-инструментов: Claude Code, Qwen Code или opencode

### Шаг 1. Клонировать репозиторий

```bash
git clone https://github.com/goosen-x/agents.git
cd agents
```

### Шаг 2. Установить агентов

#### Claude Code

```bash
# Создать директорию (если не существует)
mkdir -p ~/.claude/agents

# Скопировать агентов
cp -r claude/* ~/.claude/agents/

# Проверить установку
ls ~/.claude/agents/
```

#### Qwen Code

```bash
# Создать директорию (если не существует)
mkdir -p ~/.qwen/agents

# Скопировать агентов
cp -r qwen/* ~/.qwen/agents/

# Проверить установку
ls ~/.qwen/agents/
```

#### opencode

```bash
# Создать директорию (если не существует)
mkdir -p ~/.config/opencode/agent

# Скопировать агентов
cp -r opencode/* ~/.config/opencode/agent/

# Проверить установку
ls ~/.config/opencode/agent/
```

### Шаг 3. Подготовить проект

Скопируй `handoff.md` в корень своего проекта:

```bash
# Для Claude Code
cp ~/.claude/agents/handoff.md ./handoff.md

# Для Qwen Code
cp ~/.qwen/agents/handoff.md ./handoff.md

# Для opencode
cp ~/.config/opencode/agent/handoff.md ./handoff.md
```

### Обновление агентов

```bash
cd agents
git pull

# Повторить копирование для своей платформы (см. Шаг 2)
```

### Troubleshooting

| Проблема | Решение |
|----------|---------|
| `mkdir: cannot create directory` | Проверь права доступа: `ls -la ~/` |
| Агенты не появляются в списке | Перезапусти AI-инструмент |
| `git clone` не работает | Проверь подключение к интернету и установку Git |
| Ошибка при копировании | Убедись, что находишься в директории `agents/` |

---

## Структура проекта

```
agents/
├── README.md
├── claude/                        # Агенты для Claude Code
│   ├── handoff.md
│   ├── product-strategist.md
│   ├── brand-architect.md
│   ├── ux-ui-designer.md
│   ├── frontend-developer.md
│   ├── backend-developer.md
│   ├── devops-engineer.md
│   ├── qa-engineer.md
│   ├── content-writer.md
│   └── seo-optimizer.md
├── qwen/                          # Агенты для Qwen Code
│   ├── handoff.md
│   ├── product-strategist.md
│   ├── brand-architect.md
│   ├── ux-ui-designer.md
│   ├── frontend-developer.md
│   ├── backend-developer.md
│   ├── devops-engineer.md
│   ├── qa-engineer.md
│   ├── content-writer.md
│   └── seo-optimizer.md
└── opencode/                      # Агенты для opencode
    ├── handoff.md
    ├── product-strategist.md
    ├── brand-architect.md
    ├── ux-ui-designer.md
    ├── frontend-developer.md
    ├── backend-developer.md
    ├── devops-engineer.md
    ├── qa-engineer.md
    ├── content-writer.md
    └── seo-optimizer.md
```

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

## Handoff

Файл `handoff.md` — центральный документ для передачи данных между агентами.

Каждый агент:
1. Читает `handoff.md` при запуске
2. Проверяет статус зависимостей (`depends_on`)
3. Меняет свой статус на `in_progress`
4. Заполняет секцию между маркерами `<!-- agent-name:start/end -->`
5. Меняет статус на `done`

## Форматы агентов

### Claude Code

```yaml
---
name: agent-name
description: Краткое описание
tools: Write, Read, MultiEdit, Bash, Grep, Glob, WebSearch, WebFetch
---

Системный промпт...
```

### Qwen Code

```yaml
---
name: agent-name
description: Краткое описание
tools:
  - read_file
  - write_file
  - read_many_files
  - run_shell_command
  - web_search
---

Системный промпт...
```

### opencode

```yaml
---
description: Краткое описание
mode: subagent
temperature: 0.2
tools:
  write: true
  edit: true
  bash: false
---

Системный промпт...
```

## Принципы

1. **Связность** — агенты передают данные друг другу через handoff.md
2. **Компактность** — краткие промпты без воды
3. **Русский язык** — формальный, лаконичный стиль
4. **Markdown** — только markdown, без HTML
5. **Обращение на "ты"** — единый стиль коммуникации
