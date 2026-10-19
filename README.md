### [[EN] README version](README.en.md)

# 🎅 Random Santa

> Автоматическая жеребьёвка «Тайного Санты» с интеграцией Google Forms/Sheets и автодеплоем на GitHub Pages

[![Build and Deploy](https://github.com/vic-kk/random-santa/actions/workflows/build-and-deploy.yml/badge.svg?branch=main)](https://github.com/vic-kk/random-santa/actions/workflows/build-and-deploy.yml)
[![Scheduled triggers](https://github.com/vic-kk/random-santa/actions/workflows/trigger-multi.yml/badge.svg?event=schedule)](https://github.com/vic-kk/random-santa/actions/workflows/trigger-multi.yml)
![GitHub package.json version](https://img.shields.io/github/package-json/v/vic-kk/random-santa)

Проект решает главную проблему организатора «Тайного Санты»: сбор данных, исключение повторного выбора самого себя, честное распределение и публикация результатов — всё в одном месте, с минимальным ручным трудом.

**🚀 Живой пример:** [vic-kk.github.io/random-santa](https://vic-kk.github.io/random-santa/)

## 📑 Оглавление

- [⚡ Быстрый старт](#-быстрый-старт)
- [📜 Скрипты](#-скрипты)
- [✨ Функционал](#-функционал)
- [🛠️ Технологии](#️-технологии)
- [⚙️ Конфигурация](#️-конфигурация)
- [🔄 Процесс работы (ручной)](#-процесс-работы-ручной)
- [🌐 Деплой на GitHub Pages (ручной)](#-деплой-на-github-pages-ручной)
- [🌐 Автоматизация через GitHub Actions](#-автоматизация-через-github-actions)
- [📁 Структура проекта](#-структура-проекта)

## ⚡ Быстрый старт

### Установка

```bash
# Клонировать репозиторий
git clone https://github.com/vic-kk/random-santa.git
cd random-santa

# Установить зависимости
npm install

# Режим разработки
npm run dev
```

## 📜 Скрипты
> [!TIP]
> Проект поддерживает npm и yarn.  
> Во всех примерах используется npm, для yarn заменяйте `npm run` -> `yarn`.

| Команда | Описание |
|---------|----------|
| `npm run dev` | Запуск dev-сервера |
| `npm run build` | Сборка проекта |
| `npm run mock_csv` | Генерация (мока) тестового CSV (по умолчанию, 15 записей) |
| `npm run mock_csv -- N` | Генерация мока с N записями |
| `npm run lint` | Проверка кода ESLint |
| `npm run santa` | Запуск жеребьёвки (из CSV) |
| `npm run santa_auto` | Жеребьёвка + переключение на финальный этап (3) |
| `npm run stage -- 1 \| 2 \| 3` | Смена этапа проекта |
| `npm run stage` | Интерактивная смена этапа проекта + сборка |
| `npm run preview` | Предпросмотр сборки |

## ✨ Функционал

- 🔑 **Уникальный ID** — генерируется автоматически и сохраняется в localStorage
- 📋 **Сбор данных через Google Form** — участники заполняют форму с адресами и пожеланиями
- 🎲 **Автоматическая жеребьёвка** — алгоритм гарантирует, что никто не дарит подарок сам себе
- 🎁 **Три этапа проекта**:
  - **Этап 1** — Сбор данных (показывается Google Form)
  - **Этап 2** — Технические работы (показывается сообщение об обслуживании)
  - **Этап 3** — Результаты (показываются данные получателя)
- 📋 **Копирование в буфер** — адреса можно скопировать одним кликом

## 🛠️ Технологии

- **React 19** — UI-библиотека
- **TypeScript** — типизация
- **Vite** — сборщик
- **react-toastify** — уведомления
- **ESLint** — линтинг
- **Husky + lint-staged** — pre-commit хуки

## ⚙️ Конфигурация

### Внешние ссылки (`src/data/externalLinks.ts`)

```typescript
EXTERNAL_LINKS = {
  'community': {
    url: 'ССЫЛКА_СООБЩЕСТВА',        // Ссылка на сообщество для связи с администрацей
    text: 'ТЕКСТ_ССЫЛКИ'             // текст отображаемой ссылки
  },
  'santa_form': {
    url: 'ССЫЛКА_НА_GOOGLE_FORM',    // Ссылка на форму
  },
};
```

### Флаги функционала (`src/features/features.ts`)

```bash
# интерактивная смена этапа, рекомендуется
npm run stage 

# Генерируемое содержимое
# FEATURES = { 
#   IN_SERVICE: false,  // true — показать сообщение об обслуживании
#   SANTA_READY: true,  // true — показать результаты, false — показать форму
# }
```

## 🔄 Процесс работы (ручной)

### 1. Сбор данных
- Участники заполняют Google Form [пример формы](https://forms.gle/2z2TJb279D5bpKw9A)
- Форма собирает: ID, гендер, пожелания, адреса для доставки
- Данные экспортируются в CSV

### 2. Подготовка CSV
- Поместите файл `SANTA.csv` в папку `_local/`
- Формат CSV (пример):
```csv
"Отметка времени","Укажи уникальный номер, расположенный на сайте","Укажи свой гендер","Укажи свои пожелания, если хочешь. Что хотелось/не хотелось бы получить.","ОЗОН Адрес","ВБ Адрес"
"12/15/2025 10:18:29 GMT+7","610665","МУЖИК","Люблю сладкое! 🍫","Москва, улица Молодежная 60 корпус 5","Москва, улица Молодежная 60 корпус 6"
```

### 3. Жеребьёвка
```bash
npm run santa
```
Скрипт:
- Парсит CSV
- Проводит жеребьёвку (алгоритм derangement)
- Генерирует `src/data/addresses.ts` с результатами
- Создаёт бэкап предыдущей версии

### 4. Переключение этапов
```bash
# Этап 1: Сбор данных
npm run stage -- 1

# Этап 2: Обслуживание
npm run stage -- 2

# Этап 3: Результаты
npm run stage -- 3
```

### 5. Деплой
```bash
npm run build
```
Сборка создаётся в папке `docs/` для GitHub Pages.

## 🌐 Деплой на GitHub Pages (ручной)

1. Соберите проект:
```bash
npm run build
```

2. Закоммитите папку `docs/` и запушьте в репозиторий

3. В настройках репозитория GitHub:
   - Settings → Pages
   - Source: Deploy from a branch
   - Branch: main, folder: /docs


## 🌐 Автоматизация через GitHub Actions

В репозитории настроены несколько workflow:

1. **Автовыгрузка из Google Sheets с полным циклом перемешивания и смены этапа** — ручной запуск Action в Github, нужно настроить секрет (подробнее в `.github/workflows/`)
2. **Смена текущего этапа** — ручной запуск Action в Github
3. **Деплой на GitHub Pages** — при пуше в `main`

Для работы автовыгрузки потребуются GitHub Secrets:
- `CSV_SHEET_ID` — GitHub секрет, содержит id Google таблицы с ответами.  
  Получите id таблицы из ссылки вашей таблицы `https://docs.google...sheets/d/<тут id таблицы>/...`


## 📁 Структура проекта

```
random-santa/
├── .github/                 # Github Actions автоматизация
│   ├── actions/
│   └── workflows/
├── src/
│   ├── containers/          # React-компоненты
│   │   ├── CopyToClipboard/ # Копирование в буфер
│   │   ├── IntegratedForm/  # Встраивание Google Form
│   │   ├── Header/          # Шапка с уникальным ID
│   │   ├── InService/       # Сообщение об обслуживании
│   │   ├── Recipient/       # Блок получателя
│   │   └── RecipientLine/   # Строка данных получателя
│   ├── data/                # Данные
│   │   ├── addresses.ts     # Результаты жеребьёвки
│   │   └── externalLinks.ts # Внешние ссылки
│   ├── features/            # Флаги функционала
│   ├── hooks/               # React-хуки
│   │   └── useSantaId.ts    # Генерация уникального ID
│   └── utils/               # Утилиты
│       └── copyToClipboard.ts
├── node_scripts/            # Node.js скрипты
│   ├── core/                # Ядро
│   │   ├── csv-parser.ts    # Парсинг CSV
│   │   ├── draw-algorithm.ts# Алгоритм жеребьёвки
│   │   ├── logger.ts        # Логирование
│   │   └── types.ts         # Типы
│   ├── santa_resort.ts      # Основной скрипт жеребьёвки
│   ├── set_stage.ts         # Переключение этапов
│   └── generate_mock_csv.ts # Генерация тестовых данных
├── _local/                  # Локальные файлы (не в git)
│   └── tip.txt              # Подсказка по CSV
└── public/                  # Статические файлы
```