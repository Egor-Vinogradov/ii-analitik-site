# Чеклист по SEO и индексации сайта ii-analitik.site

## ✅ Что сделано технически

1. **sitemap.xml обновлен** - все даты изменены с 2026-11-07 на 2026-12-07
2. **robots.txt в порядке** - индексация разрешена
3. **Meta-теги на всех страницах** - правильные canonical, robots, OpenGraph
4. **Структурированные данные** - JSON-LD на главной странице (FAQ, SoftwareApplication, WebSite)

## 🔴 Что нужно сделать СРОЧНО

### 1. Загрузить обновленный sitemap.xml на хостинг
```powershell
cd d:\cursor\ii-analitik-site
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-site.ps1
```

**Проблема:** При попытке загрузки возникала ошибка FTP (530 - вход не выполнен).

**Решение:**
- Проверьте пароль FTP в панели hoster.by
- Пересоздайте файл с паролем:
  ```powershell
  powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\save-ftp-password.ps1 -User webdeploy
  ```
- Или загрузите sitemap.xml вручную через FileZilla/панель хостинга

### 2. Google Search Console

**Адрес:** https://search.google.com/search-console

**Действия:**
1. Войдите в Search Console
2. Выберите ресурс `ii-analitik.site`
3. Перейдите в раздел "Файлы Sitemap"
4. Если sitemap уже добавлен - нажмите "Повторно отправить"
5. Если нет - добавьте: `https://ii-analitik.site/sitemap.xml`
6. Перейдите в "Проверка URL"
7. Вставьте `https://ii-analitik.site/` и нажмите "Запросить индексацию"
8. Повторите для важных страниц:
   - https://ii-analitik.site/modules/
   - https://ii-analitik.site/ii-v-1s-dlya-buhgaltera/
   - https://ii-analitik.site/uslugi-pod-zakaz/

### 3. Яндекс.Вебмастер

**Адрес:** https://webmaster.yandex.ru/

**Действия:**
1. Войдите в Вебмастер
2. Выберите сайт `ii-analitik.site`
3. Перейдите в "Индексирование" → "Файлы Sitemap"
4. Нажмите "Добавить" и укажите: `https://ii-analitik.site/sitemap.xml`
5. Перейдите в "Переобход страниц"
6. Добавьте важные URL для переобхода

### 4. Проверьте индексацию через 2-3 дня

**Google:**
```
site:ii-analitik.site
```

**Яндекс:**
```
site:ii-analitik.site
```

## 📊 Дополнительные рекомендации для ускорения индексации

### 1. Создайте обратные ссылки
- Telegram-канал: https://t.me/ii_analitik_1c (ссылка на сайт)
- Социальные сети (если есть)
- Профили компании в каталогах BY

### 2. Google My Business
Если у вас есть физический офис в Беларуси - создайте профиль компании

### 3. Регулярно обновляйте контент
- Добавляйте новые статьи
- Обновляйте существующие страницы
- Следите за актуальностью дат

### 4. Скорость загрузки
Проверьте скорость сайта:
- https://pagespeed.web.dev/
- https://gtmetrix.com/

### 5. Мобильная версия
Проверьте мобильную адаптивность:
- https://search.google.com/test/mobile-friendly

## 🔍 Мониторинг

**Еженедельно проверяйте:**
1. Количество проиндексированных страниц в Search Console
2. Ошибки индексации
3. Показы и клики в поисковой выдаче
4. Позиции по ключевым запросам:
   - "ИИ аналитик для 1С"
   - "1С Бухгалтерия Беларусь ИИ"
   - "финансовый анализ 1С"

## 📝 История изменений

- **07.12.2026** - Обновлен sitemap.xml (все даты с 2026-11-07 на 2026-12-07)
