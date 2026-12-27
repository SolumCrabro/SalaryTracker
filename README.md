# 📱 Salary Tracker — Personal Finance & Debt Management App

[![Скачать в RuStore](https://img.shields.io/badge/RuStore-Скачать-0077FF?style=for-the-badge)](https://www.rustore.ru/catalog/app/com.example.salarytracker)
[![Version](https://img.shields.io/badge/Версия-1.2-2EA043?style=for-the-badge)](https://github.com/SolumCrabro/SalaryTracker/releases/latest)
[![Platform](https://img.shields.io/badge/Android-8.0%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://www.rustore.ru/catalog/app/com.example.salarytracker)

**Salary Tracker** — это современное, лёгкое и интуитивно понятное Android-приложение для персонального финансового учёта, контроля плановых доходов, проектов и управления накопительным долгом.

Интерфейс приложения полностью спроектирован на Jetpack Compose, поддерживает светлую и тёмную темы, выбор акцентного цвета и плавные каскадные анимации.

---

## 🔥 Скачать приложение (Download App)

Установите приложение из **RuStore**, чтобы автоматически получать обновления с сохранением всех данных:

<a href="https://www.rustore.ru/catalog/app/com.example.salarytracker">
  <img src="app/images/rustore_badge.svg" alt="Доступно в RuStore" width="220">
</a>

**Альтернативный способ:**

👉 **[Скачать последний APK (GitHub Releases)](https://github.com/SolumCrabro/SalaryTracker/releases/latest)**

*(Скачайте `.apk` на Android-смартфон и установите его, разрешив установку из неизвестных источников).*

---

## ✨ Ключевые фичи (Key Features)

* **🔄 Автоматический расчёт накопительного долга:** общий долг считается за всю историю с начала учёта, включая переход на новый год. Входящие выплаты приоритетно гасят самые старые задолженности. На главном экране отображаются последние N месяцев, а ниже можно развернуть все прошедшие.
* **💱 Конвертер валют (USD / BYN):** выбор валюты учёта при первом запуске (доллар или белорусский рубль) и внесение сумм во второй валюте с автоматическим пересчётом по курсу выбранного банка (**НБРБ**, **БНБ-Банк**, **Беларусбанк**, **Альфа-Банк**). Последние курсы сохраняются для работы без интернета.
* **💼 Проекты и частичная оплата подработок:** учёт сторонних доходов с возможностью закрывать проект частями или целиком. В карточке проекта отображаются прогресс-бар, история платежей и остаток к выплате.
* **⚙️ Настройки и персонализация:** изменение оклада по умолчанию, месяца начала учёта и глубины истории на главной; выбор темы (как в системе, светлая, тёмная) и 7 акцентных цветов оформления.
* **💾 Резервная копия (JSON):** экспорт и импорт всех данных (платежи, оклады по месяцам, проекты и настройки) через системный выбор файла, а также восстановление из копии прямо на экране первого запуска.
* **📊 Интерактивная аналитика:** круговые диаграммы структуры баланса (Donut Chart) и линейные графики динамики (Line Chart) отрисованы кодом через `Canvas` и адаптируются под выбранную тему и цвет акцента.
* **⚡ Быстрый ввод и плавный UX:** сетка быстрых сумм в один тап, мягкие каскадные анимации (`Animatable`) и безопасное удаление платежей по свайпу (`Swipe-To-Dismiss`) с подтверждением.

---

## 🛠️ Стек технологий (Tech Stack & Architecture)

Приложение написано в соответствии с современными рекомендациями по архитектуре Android-приложений:

* **Language:** [Kotlin](https://kotlinlang.org) — 100% проекта.
* **UI Framework:** [Jetpack Compose](https://developer.android.com/compose) — декларативный интерфейс, кастомная отрисовка графиков через `Canvas`.
* **Architecture Pattern:** MVVM (Model-View-ViewModel).
* **Local Database:** [Room Database](https://developer.android.com/training/data-storage/room) с компилятором **KSP** и версионированными миграциями схемы (`app/schemas`) без потери данных при обновлении.
* **Key-Value Storage:** [Jetpack DataStore](https://developer.android.com/topic/libraries/architecture/datastore) — хранение настроек учёта, темы, акцентного цвета и кэша курсов валют.
* **Asynchronous & Streams:** Kotlin Coroutines & StateFlow — реактивное обновление экранов и графиков в реальном времени.
* **Navigation:** Compose Navigation — 4 основные вкладки (Главная, Аналитика, Внесение, Список), экран настроек и онбординг.

---

## 📸 Скриншоты интерфейса (Screenshots)

### 🌌 Тёмная тема (Dark Theme)

| Главный экран | Аналитика (Canvas) | Внесение средств |
|:---:|:---:|:---:|
| <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_home_dark.jpg" width="210"> | <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_analytics_dark.jpg" width="210"> | <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_add_dark.jpg" width="210"> |

### ☀️ Светлая тема (Light Theme)

| Главный экран | Аналитика (Canvas) | Внесение средств |
|:---:|:---:|:---:|
| <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_home.jpg" width="210"> | <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_analytics.jpg" width="210"> | <img src="https://github.com/SolumCrabro/SalaryTracker/blob/master/app/images/screen_add.jpg" width="210"> |

---

## 🚀 Как собрать проект из исходников (Getting Started)

Если вы хотите изучить код или доработать проект под себя:
1. Клонируйте репозиторий:
   ```bash
   git clone https://github.com/SolumCrabro/SalaryTracker.git
   ```
2. Откройте проект в **Android Studio (Koala или новее)**.
3. Убедитесь, что в системе установлен JDK 17 или выше.
4. Дождитесь окончания синхронизации Gradle и сборки KSP-индексов.
5. Нажмите кнопку **Run** (`Shift + F10`) для запуска на эмуляторе.

---

## 📄 Политика конфиденциальности и лицензия

* Политика конфиденциальности доступна в [PRIVACY_POLICY.md](PRIVACY_POLICY.md).
* Проект распространяется под лицензией MIT. Вы можете свободно использовать его код для обучения или личных проектов.
