# РПО · День 01 · Пара 02 · UTM-метки

**Ссылка Telegram**  
https://example.com/?utm_source=telegram&utm_medium=social&utm_campaign=winter_post

**Ссылка VK**  
https://example.com/?utm_source=vk&utm_medium=social&utm_campaign=winter_post

**Что сохранилось при переходе и как вы устранили потерю источника?**  
При переходе по исправленной ссылке стенд читает utm_source, utm_medium, utm_campaign и сохраняет их в скрытых полях формы и в sessionStorage. При внутреннем переходе «Перейти к программе» метки берутся из памяти вкладки, поэтому не теряются. В реестр заявка попадает вместе с источником: например, «test-01 / vk / social / winter_post».  
Потерю источника воспроизвели на исходной ссылке B с опечаткой utm_sorce: поле utm_source осталось (not set), и заявка сохранилась без источника. Устранили потерей правкой меток в fixed.csv: исправили utm_sorce → utm_source (B), убрали заглавную букву в Telegram (A), перенесли метки перед # (C), добавили & между параметрами (D), исправили winter__post → winter_post (E), убрали дубликат utm_source (F). После правки источник сохраняется в заявке.

Приложения — fixed.csv, source.png, missing.png.