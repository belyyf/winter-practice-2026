# РПО · День 02 · Пара 04 · Сверка GA4 и реестра заявок

**Автор:** Белый Даниил Сергеевич  
**Сайт:** https://belyyf.github.io/winter-site/  
**GA4:** pizza / G-T6LQ1XWTRH  
**Период:** 20.11.2026–17.12.2026  
**Часовой пояс:** (GMT+03:00) Москва  
**Source / Campaign:** instagram / backend_guide

## Использованы данные
- Реальные данные GA4 и таблицы `leads` (не учебный `example.csv`).

## Цифры
- GA4: `session_start` — 11, `page_view` — 11, `first_visit` — 10, `scroll` — 5, `user_engagement` — 1; `generate_lead` в агрегированном отчёте не отображается.
- Реестр `leads`: 1 уникальная заявка (`REQ-1FDF337A-C929-42C1-AC57-C1B6F5E0F779`), `status=new`, `utm_source=instagram`, `utm_medium=social`, `utm_campaign=backend_guide`; `leads_done=0`.

## Сверка
- `match_status`: **mismatch** — в GA4 событие `generate_lead` не видно, а в таблице заявка есть.
- Гипотеза: задержка агрегации GA4 (до 24–48 ч) или обработчик `generate_lead` не сработал на странице формы.
- Следующая проверка: открыть Realtime/DebugView, отправить тестовую заявку, убедиться, что `lead-form.js` подключён и `gtag` определён; сверить `request_id`.

## Ограничения
- Дашборд DataLens отсутствует.
- ManyChat не проверялся.
- `utm_content` в таблицу `leads` не сохраняется (в `Code.gs` только `utm_source`, `utm_medium`, `utm_campaign`).
- Данных пока мало (1 тестовая заявка), поэтому выводы предварительные.

## Приложения
- `reconciliation.csv`
- `screens/` — скриншот таблицы `leads` с фильтром/строкой заявки.