# 🎄 New Year Wishlist

Новогодний вишлист с анимацией курсора и дизайном жидкого стекла.

## 📁 Файлы

- **index.html** - Публичная версия (только просмотр) для GitHub Pages
- **editor.html** - Приватная версия для редактирования (НЕ загружай на GitHub!)
- **wishes.json** - Данные вишлиста

## 🚀 Как опубликовать на GitHub Pages

### 1. Создай репозиторий

```bash
cd wishlist-repo
git init
git add index.html wishes.json
git commit -m "Initial commit: New Year Wishlist"
```

### 2. Создай репозиторий на GitHub

Зайди на [github.com](https://github.com) и создай новый репозиторий (например, `new-year-wishlist`)

### 3. Загрузи файлы

```bash
git remote add origin https://github.com/ТвойЮзернейм/new-year-wishlist.git
git branch -M main
git push -u origin main
```

### 4. Включи GitHub Pages

1. Зайди в Settings репозитория
2. Слева выбери Pages
3. В Source выбери `main` branch
4. Нажми Save
5. Через минуту твой сайт будет доступен по адресу: `https://ТвойЮзернейм.github.io/new-year-wishlist/`

## ✏️ Как редактировать вишлист

### Вариант 1: Локально через editor.html

1. Открой `editor.html` в браузере (НЕ загружай его на GitHub!)
2. Добавляй/редактируй/отмечай желания
3. Нажми "Копировать JSON"
4. Открой `wishes.json` в редакторе
5. Вставь скопированный JSON
6. Сохрани файл

### Вариант 2: Прямо на GitHub

1. Зайди в репозиторий на GitHub
2. Открой `wishes.json`
3. Нажми на иконку карандаша (Edit)
4. Измени содержимое
5. Внизу нажми "Commit changes"

### Обновление на сайте

```bash
git add wishes.json
git commit -m "Update wishlist"
git push
```

Через несколько минут изменения появятся на сайте!

## 🎨 Возможности

- ✨ Дизайн жидкого стекла в темной теме
- ❄️ Интерактивные снежинки, которые разлетаются от курсора
- 🖱️ Кастомный курсор со светящимся следом
- 📱 Адаптивный дизайн (работает на телефонах)
- ✅ Отметка выполненных желаний

## 🔒 Безопасность

**ВАЖНО:** Файл `editor.html` - только для тебя! Не загружай его на GitHub и не делись ссылкой.

Только `index.html` и `wishes.json` должны быть в репозитории.

## 📝 Формат данных

```json
[
  {
    "id": 1,
    "text": "Название желания",
    "checked": false
  }
]
```

- `id` - уникальный номер (числа по порядку)
- `text` - текст желания
- `checked` - `true` если выполнено, `false` если нет
