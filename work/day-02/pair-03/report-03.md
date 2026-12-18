# РПО · День 02 · Пара 03 · Instagram → сайт и ManyChat

**Сайт:** https://belyyf.github.io/winter-site/
**Страница материала:** https://belyyf.github.io/winter-site/guide.html
**Measurement ID:** G-T6LQ1XWTRH

## Ссылка для ManyChat

https://belyyf.github.io/winter-site/guide.html?utm_source=instagram&utm_medium=social&utm_campaign=backend_guide&utm_content=reel01

## Что настроено

- **Пост:** обложка `backend-guide.png`, текст «Хотите чек-лист «Как начать изучать backend»? Напишите ГАЙД в комментариях — получите ссылку в Direct.»
- **Ключевое слово:** ГАЙД
- **Public Reply:** «Проверьте Direct — там будет ссылка на материал.»
- **Private Reply:** «Привет! Вот чек-лист «Как начать изучать backend». Нажмите «Получить материал», чтобы открыть его на сайте.»
- **Кнопка:** «Получить материал → Open Website» с URL выше.
- **Автоматизация:** IG · Backend Guide · Reel 01

## Четыре метки: где проверены

| Метка | guide.html | contacts.html (форма) | leads (реестр) |
|---|---|---|---|
| utm_source | instagram | instagram | instagram |
| utm_medium | social | social | social |
| utm_campaign | backend_guide | backend_guide | backend_guide |
| utm_content | reel01 | reel01 (в URL, в форму не сохраняется) | — |

Метки пробрасываются скриптом `guide.js` из адреса `guide.html` в ссылку на `contacts.html`, затем `lead-form.js` подставляет их в скрытые поля формы, а `Code.gs` записывает `utm_source`, `utm_medium`, `utm_campaign` в таблицу `leads`.

## Проверка заявки

- `request_id`: REQ-1FDF337A-C929-42C1-AC57-C1B6F5E0F779
- `name`: Иван Тестов
- `email`: student@example.com
- `direction`: backend
- `utm_source`: instagram
- `utm_medium`: social
- `utm_campaign`: backend_guide
- `status`: new

Строка появилась в таблице `leads` (лист `leads`, 9 столбцов по заголовкам `Code.gs`).

## События GA4

- `page_view` — guide.html и contacts.html
- `cta_click` — `button_name=guide_to_form`, `page_section=backend_guide`
- `generate_lead` — `lead_source=contact_form`

## Что не проверено / ограничения

Доступ к ManyChat/учебному Instagram отсутствует. Настроен макет поста и схема, ссылка открыта вручную. Не проверены: ответ под постом, сообщение в Direct, переход по кнопке.

## Приложения

- `screens/` — пост, схема, ответы ManyChat (без личных данных), две строки `leads`.
- `backend-guide.png` — макет поста.