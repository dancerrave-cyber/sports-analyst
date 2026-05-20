# 🚀 Как развернуть проект с автоматическим обновлением

## Что нужно сделать (10 минут)

### Шаг 1: Создать репозиторий на GitHub
1. Зарегистрируйтесь на [GitHub](https://github.com) (если нет)
2. Нажмите «New repository»
3. Название: `sports-analyst`
4. Выберите «Public»
5. Нажмите «Create repository»

### Шаг 2: Загрузить файлы
Скопируйте все файлы из этого архива в репозиторий:
- `index.html` — сайт
- `matches_data.json` — база матчей
- `update_matches.py` — скрипт обновления
- `.github/workflows/daily_update.yml` — автозапуск

### Шаг 3: Включить GitHub Pages
1. В репозитории зайдите в Settings → Pages
2. В Source выберите «Deploy from a branch»
3. Branch: `main`, folder: `/ (root)`
4. Нажмите Save
5. Через минуту сайт будет доступен по адресу:  
   `https://ВАШ_ЛОГИН.github.io/sports-analyst/`

### Шаг 4: Проверить автоматическое обновление
1. Перейдите в Actions вкладку репозитория
2. Увидите workflow «Ежедневное обновление матчей»
3. Нажмите «Run workflow» для ручного запуска
4. После выполнения `matches_data.json` обновится

## 📅 Как это работает