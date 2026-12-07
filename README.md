# Mobile Game Analysis

## Dashboard

![Mobile Game Dashboard](Quicklook_dashboard1.png)

### Инструменты

- **PostgreSQL** — извлечение и обработка данных, расчёт метрик.
- **SQL** — агрегация данных, CTE, оконные функции, условная агрегация.
- **Excel** — построение интерактивного дашборда и визуализация результатов.

### Основные метрики

| Категория | Метрики |
|---|---|
| Активность | DAU, WAU, MAU |
| Монетизация | Revenue, ARPU, ARPPU |
| Конверсия | Paying Conversion |
| Покупки | Purchase Frequency, Revenue per Purchase |
| Поведение | Sessions, Sessions per User, Average Session Duration |

---

# SQL Queries

## 1. Проверка качества данных

### Проверка количества записей и уникальных пользователей

```sql
SELECT
    COUNT(account_id) AS total_records,
    COUNT(DISTINCT account_id) AS unique_accounts
FROM account;
```

### Поиск дубликатов пользователей

```sql
SELECT
    account_id,
    COUNT(*) AS duplicates
FROM account
GROUP BY account_id
HAVING COUNT(*) > 1;
```

## 2. Пользовательская активность

### DAU (Daily Active Users)

```sql
SELECT
    session_date::date AS date,
    COUNT(DISTINCT account_id) AS dau
FROM account_date_session ads
GROUP BY 1
ORDER BY 1;
```

### WAU (Weekly Active Users)

```sql
SELECT
    DATE_TRUNC('week', session_date)::date AS date,
    COUNT(DISTINCT account_id) AS wau
FROM account_date_session ads
GROUP BY 1
ORDER BY 1;
```

### MAU (Monthly Active Users)

```sql
SELECT
    DATE_TRUNC('month', session_date)::date AS month,
    COUNT(DISTINCT account_id) AS mau
FROM account_date_session ads
GROUP BY 1
ORDER BY 1;
```

## 3. Анализ пользовательских сессий

### Количество сессий, среднее количество сессий на пользователя и средняя продолжительность сессии

```sql
SELECT
    SUM(session_count) AS sessions,
    ROUND(
        SUM(session_count)::numeric /
        COUNT(DISTINCT ads.account_id), 2
    ) AS sessions_per_user,
    ROUND(
        SUM(session_duration_sec)::numeric /
        NULLIF(SUM(session_count), 0) / 60, 2
    ) AS avg_session_duration_min
FROM account_date_session ads;
```

## 4. Анализ монетизации

### Основные показатели монетизации по месяцам

```sql
WITH t AS (
    SELECT
        DATE_TRUNC('month', session_date)::date AS month,
        COUNT(DISTINCT account_id) AS active_users
    FROM account_date_session ads
    GROUP BY 1
),
t2 AS (
    SELECT
        DATE_TRUNC('month', ip.created_time)::date AS month,
        SUM(ip.iap_price_usd_cents::numeric / 100) AS revenue,
        COUNT(DISTINCT ip.account_id) AS payers,
        ROUND(
            SUM(ip.iap_price_usd_cents::numeric / 100)::numeric /
            COUNT(DISTINCT ip.account_id), 2
        ) AS arppu,
        ROUND(
            COUNT(*)::numeric /
            COUNT(DISTINCT ip.account_id), 2
        ) AS purchase_frequency,
        ROUND(
            SUM(ip.iap_price_usd_cents::numeric / 100)::numeric /
            COUNT(*), 2
        ) AS revenue_per_purchase
    FROM iap_purchase ip
    GROUP BY 1
)
SELECT
    t2.month,
    revenue,
    payers,
    arppu,
    ROUND(
        payers::numeric / t.active_users * 100, 2
    ) AS paying_conversion,
    ROUND(
        revenue::numeric / t.active_users, 2
    ) AS arpu,
    purchase_frequency,
    revenue_per_purchase
FROM t2
JOIN t
    ON t.month = t2.month
ORDER BY t2.month;
```

---
