# A/B Testing Portfolio — Опыт и навыки A/B тестирования

**Short overview / Кратко:**
I design, run, and analyze online experiments end-to-end: from assignment strategy and sample sizing to variance reduction, robust inference, and business communication.
Веду эксперименты «под ключ»: от стратегии назначения и расчёта размера выборки до снижения дисперсии, устойчивого вывода и бизнес-коммуникации.

---

## Skills and Topics / Навыки и темы

- **Experimental design**: hypothesis, metrics (value, ratio), guardrails, traffic allocation, randomization by salted hash
- **Statistical testing**: Welch t-test, Mann–Whitney U, permutation and bootstrap tests, multiple testing awareness
- **Confidence intervals**: normal/Welch CI, bootstrap percentile/BCa; interpretation and pitfalls
- **Variance reduction**: CUPED (covariate adjustment), stratification/bucketing, blocking; linearization for ratio metrics
- **Power and sample size**: alpha/power trade-offs, minimal detectable effect, duration estimates
- **Robust analytics**: heavy tails, outliers, winsorization, sanity checks, data-quality validation
- **Simulation**: Monte Carlo to validate assumptions and pick appropriate tests
- **Reproducibility**: notebooks with clear structure, fixed seeds, readable code

- **Проектирование экспериментов**: гипотезы, метрики (значение, отношение), защитные метрики, раздача трафика, рандомизация хэшом с солью
- **Статистические критерии**: Уэлч, Манна–Уитни, перестановочные и бутстреп‑тесты, учёт множественных проверок
- **Доверительные интервалы**: нормальные/Welch, бутстреп (percentile/BCa); корректная интерпретация
- **Снижение дисперсии**: CUPED, стратификация/бакетирование, блокирование; линеаризация для метрик‑отношений
- **Мощность и размер выборки**: баланс alpha/power, MDE, оценка длительности
- **Устойчивый анализ**: тяжёлые хвосты, выбросы, винзоризация, sanity‑проверки, валидность данных
- **Симуляции**: Монте‑Карло для проверки допущений и выбора критериев
- **Воспроизводимость**: структурированные ноутбуки, фиксированные сиды, читаемый код

---

## Practical Applications / Применение на практике

- Built salted‑hash user assignment function with configurable split and bucket count
- Per‑user metric aggregation from event logs; descriptive stats and variance comparisons
- Baseline A/B analysis: Welch t‑test and bootstrap confidence intervals for mean differences
- CUPED implementation with covariate construction and variance reduction quantification
- Sample size estimation based on control variance and target MDE (two‑sided, alpha=0.05, power=0.8)
- Result communication: bilingual conclusions, CI interpretation, risk framing

- Реализована функция назначения пользователей хэшом с солью с настраиваемым сплитом и числом бакетов
- Агрегация метрик на пользователя из логов; описательная статистика и сравнение дисперсий
- Базовый анализ A/B: критерий Уэлча и бутстреп‑ДИ для разницы средних
- Внедрение CUPED с построением ковариаты и оценкой снижения дисперсии
- Расчёт размера выборки по дисперсии контроля и целевому MDE (двухсторонний, alpha=0.05, power=0.8)
- Коммуникация результатов: двуязычные выводы, интерпретация ДИ, оценка рисков

---

## Portfolio Materials / Материалы портфолио

- Notebook: assignment, EDA, sizing, Welch/Bootstrap, CUPED (based on `synthetic_gmv_data_1.2.csv`)
- Ноутбук: разбиение, EDA, размер выборки, Уэлч/Бутстреп, CUPED (на `synthetic_gmv_data_1.2.csv`)

If you want a compact version with plots and executive summary, I can provide it on request.
При необходимости подготовлю компактную версию с графиками и executive summary.
