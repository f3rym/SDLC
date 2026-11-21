# Модель UML DeadlineGuard: поведение и статическая структура (UML 2.5)

Лабораторная работа №5. Модель построена на основе SRS 0.3, SDD 0.2 и плана итераций из ЛР3–ЛР4; нотация и
правила связи диаграмм — [ADR-0006](../adr/0006-uml-behaviour-models-plantuml.md). Диаграммы включены в SDD
(версия 0.4, представления 007, 012–014). Диаграммы активности оформлены символами ГОСТ 19.701-90, диаграмма
последовательности — лист формата А3 с рамкой и основной надписью.

| Файл | Содержание |
|------|------------|
| [glossary.md](glossary.md) | глоссарий проекта (таблица) |
| [supplementary-specification.md](supplementary-specification.md) | дополнительные спецификации: бизнес-правила BR-01…BR-16, FURPS+ |
| [use-case-model.md](use-case-model.md) | актёры, связи прецедентов, потоки событий UC-01…UC-17 |
| [models/](models) | тексты диаграмм PlantUML (`.puml`) и лист А3 диаграммы последовательности (`.drawio`) |
| [images/](images) | изображения диаграмм |

| Диаграмма | Текст | Изображение |
|-----------|-------|-------------|
| Варианты использования | [use-cases.puml](models/use-cases.puml) | [use-cases.png](images/use-cases.png) |
| Активность «Создание личного дедлайна» | [activity-create-deadline.puml](models/activity-create-deadline.puml) | [activity-create-deadline.png](images/activity-create-deadline.png) |
| Активность «Перенос срока» | [activity-postponement.puml](models/activity-postponement.puml) | [activity-postponement.png](images/activity-postponement.png) |
| Состояния дедлайна | [state-deadline.puml](models/state-deadline.puml) | [state-deadline.png](images/state-deadline.png) |
| Последовательность «Создание дедлайна» (лист А3) | [sequence-create-deadline.drawio](models/sequence-create-deadline.drawio), [.puml](models/sequence-create-deadline.puml) | [sequence-create-deadline.png](images/sequence-create-deadline.png) |

Просмотр текста диаграмм: плагин PlantUML для IntelliJ IDEA / VS Code или `java -jar plantuml.jar models/*.puml`.

## Статическая структура (лабораторная работа №6)

Диаграммы классов, компонентов и развёртывания; механизмы построения и связи —
[ADR-0007](../adr/0007-uml-static-structure-models.md), описание — SDD 0.5, представления 015–017.

| Диаграмма | Исходник | Текст | Изображение |
|-----------|----------|-------|-------------|
| Классы (лист А3) | [class-diagram.drawio](models/class-diagram.drawio) | [class-diagram.puml](models/class-diagram.puml) | [class-diagram.png](images/class-diagram.png) |
| Компоненты | [component-diagram.drawio](models/component-diagram.drawio) | [component-diagram.puml](models/component-diagram.puml) | [component-diagram.png](images/component-diagram.png) |
| Развёртывание | [deployment-diagram.drawio](models/deployment-diagram.drawio) | [deployment-diagram.puml](models/deployment-diagram.puml) | [deployment-diagram.png](images/deployment-diagram.png) |
