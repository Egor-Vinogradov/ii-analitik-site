# БЫСТРОЕ РЕШЕНИЕ ПРОБЛЕМЫ С ИНДЕКСАЦИЕЙ

## Текущая ситуация
✗ Сайт НЕ индексируется в Google и Яндексе  
✗ Sitemap на сайте со старой датой (2026-11-07)  
✓ Sitemap обновлен ЛОКАЛЬНО на 2026-12-07  

## ЧТО НУЖНО СДЕЛАТЬ ПРЯМО СЕЙЧАС

### ШАГ 1: Загрузить обновленный sitemap.xml

**Вариант A - через PowerShell (если FTP работает):**
```powershell
cd d:\cursor\ii-analitik-site
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\publish-site.ps1
```

**Вариант Б - вручную (если FTP не работает):**
1. Откройте файл `d:\cursor\ii-analitik-site\sitemap.xml`
2. Зайдите в панель управления hoster.by
3. Откройте "Файловый менеджер"
4. Перейдите в папку `/www/ii-analitik.site/`
5. Загрузите обновленный файл `sitemap.xml` (замените старый)

**Проверка:**
Откройте https://ii-analitik.site/sitemap.xml  
Убедитесь что внутри даты `2026-12-07`

### ШАГ 2: Google Search Console

1. Откройте: https://search.google.com/search-console
2. Выберите свой сайт `ii-analitik.site`
3. Перейдите в "Файлы Sitemap" (Sitemaps)
4. Нажмите "Повторно отправить" или добавьте `sitemap.xml`
5. Перейдите в "Проверка URL" (URL Inspection)
6. Введите: `https://ii-analitik.site/`
7. Нажмите "Запросить индексацию" (Request Indexing)

### ШАГ 3: Яндекс.Вебмастер

1. Откройте: https://webmaster.yandex.ru/
2. Выберите сайт `ii-analitik.site`
3. Перейдите в "Индексирование" → "Файлы Sitemap"
4. Добавьте или обновите sitemap: `https://ii-analitik.site/sitemap.xml`
5. Перейдите в "Переобход страниц"
6. Добавьте URL главной страницы для переобхода

### ШАГ 4: Проверка через 2-7 дней

Google: https://www.google.com/search?q=site:ii-analitik.site  
Яндекс: https://yandex.ru/search/?text=site:ii-analitik.site

---

## Дополнительные материалы

- **Полная инструкция:** `INDEXING-REPORT.md`
- **Чеклист по SEO:** `SEO-CHECKLIST.md`
- **Проверка статуса:** Запустите `tools\check-indexing-status.ps1`

---

## Если FTP не работает (ошибка 530)

```powershell
# Пересоздайте файл с паролем:
cd d:\cursor\ii-analitik-site
powershell -NoProfile -ExecutionPolicy Bypass -File .\tools\save-ftp-password.ps1 -User webdeploy
# Введите пароль когда попросит
# Затем повторите загрузку
```

---

**Следующий шаг:** Выполните Шаг 1, затем 2 и 3. Результаты проверьте через неделю.
