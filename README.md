# LR08 - API та HTTP запити

Flutter-додаток для відображення списку користувачів з [JSONPlaceholder API](https://jsonplaceholder.typicode.com/users).

---

## Функціонал

- **GET запит** до JSONPlaceholder - отримання 10 користувачів
- **3 стани** - Loading / Error / Success (+ Empty)
- **ListView.builder** - список карток з ім'ям, email, телефоном
- **Pull-to-refresh** - оновлення списку свайпом вниз
- **Кнопка Refresh** в AppBar
- **Деталі користувача** - діалог з повною інформацією при натисканні
- **Search** - пошук за ім'ям прямо в AppBar (бонус)

---

## Структура проєкту

```
lib/
├── main.dart                  # Точка входу, MaterialApp
├── models/
│   ├── user.dart              # Модель User з fromJson
│   └── address.dart           # Модель Address з fromJson + formatted getter
├── services/
│   └── api_service.dart       # HTTP GET запити до API
└── screens/
    └── users_screen.dart      # Головний екран зі всіма станами
```

---

## Встановлення та запуск

### 1. Клонувати / скопіювати проєкт

```bash
cd your-project-folder
```

### 2. Встановити залежності

```bash
flutter pub get
```

### 3. Запустити

```bash
flutter run
```
---

## Критерії оцінювання

| # | Критерій | Статус |
|---|----------|--------|
| 1 | Models з `fromJson` | ✅ |
| 2 | ApiService з GET запитом | ✅ |
| 3 | Обробка станів (Loading / Error / Success) | ✅ |
| 4 | ListView зі списком користувачів | ✅ |
| 5 | Details dialog + RefreshIndicator | ✅ |
| Бонус | Search функціонал (Варіант A) | ✅ |

---