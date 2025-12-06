# Project Handoff

## Метаданные
- **Проект:** [название проекта]
- **Дата начала:** [дата]
- **Описание:** [краткое описание]

---

## product-strategist
**Статус:** pending
**depends_on:** —

<!-- product-strategist:start -->
_Ожидает заполнения_
<!-- product-strategist:end -->

---

## brand-architect
**Статус:** pending
**depends_on:** product-strategist

<!-- brand-architect:start -->
_Ожидает заполнения_
<!-- brand-architect:end -->

---

## ux-ui-designer
**Статус:** pending
**depends_on:** brand-architect

<!-- ux-ui-designer:start -->
_Ожидает заполнения_
<!-- ux-ui-designer:end -->

---

## backend-developer
**Статус:** pending
**depends_on:** product-strategist

<!-- backend-developer:start -->
_Ожидает заполнения_
<!-- backend-developer:end -->

---

## frontend-developer
**Статус:** pending
**depends_on:** ux-ui-designer

<!-- frontend-developer:start -->
_Ожидает заполнения_
<!-- frontend-developer:end -->

---

## content-writer
**Статус:** pending
**depends_on:** brand-architect, ux-ui-designer

<!-- content-writer:start -->
_Ожидает заполнения_
<!-- content-writer:end -->

---

## seo-optimizer
**Статус:** pending
**depends_on:** content-writer

<!-- seo-optimizer:start -->
_Ожидает заполнения_
<!-- seo-optimizer:end -->

---

## qa-engineer
**Статус:** pending
**depends_on:** frontend-developer, backend-developer

<!-- qa-engineer:start -->
_Ожидает заполнения_
<!-- qa-engineer:end -->

---

## devops-engineer
**Статус:** pending
**depends_on:** frontend-developer, backend-developer, qa-engineer

<!-- devops-engineer:start -->
_Ожидает заполнения_
<!-- devops-engineer:end -->
