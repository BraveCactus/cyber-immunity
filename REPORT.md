# Краткий доклад по проекту

**Тема:** Сервис онлайн-маркетплейса как система для анализа с точки зрения кибербезопасности.

## Этапы Заказчика

1. **КБП** — [docs/customer/kpb.md](docs/customer/kpb.md)  
   Ценности системы, негативные события, ущерб и меры противодействия.

2. **Контекст** — [docs/customer/context.md](docs/customer/context.md)  
   Границы системы, внешние сущности и жизненный цикл заказа.

3. **Базовые сценарии** — [docs/executor/scenarios.md](docs/executor/scenarios.md)  
   Диаграммы последовательности.

## Этапы Исполнителя

4. **HLA** — [docs/executor/HLA.md](docs/executor/HLA.md)  
   High-Level Architecture: компоненты системы, их назначение и основные взаимодействия.

5. **Базовые сценарии + HLA** — [docs/executor/scenarios_HLA.md](docs/executor/scenarios_HLA.md)  
   Реализация сценариев C1–C12 на компонентах HLA.

6. **ЦПБ** — [docs/executor/objectives.md](docs/executor/objectives.md)  
   Цели безопасности и предположения безопасности для системы и внешних сервисов.

7. **Негативные сценарии** — [docs/executor/negative-scenarios.md](docs/executor/negative-scenarios.md)  
   Компрометация компонентов HLA, её влияние на цели безопасности и последствия для системы.

8. **Политика архитектуры** — [docs/executor/architecture-policy.md](docs/executor/architecture-policy.md)  
   Распределение компонентов по недоверенному, повышающему и доверенному доменам и обоснование их отнесения к выбранному домену.
