# Node.js Express TypeScript Boilerplate

Современный шаблон для создания серверов на Node.js с использованием Express и TypeScript.

## 🚀 Технологии

- **Node.js** 22.18.0+
- **Express** 5.x
- **TypeScript** 5.x
- **ES Modules** (нативный импорт/экспорт)
- **ESLint** + **Prettier** (линтинг и форматирование)

## 📦 Быстрый старт

### Предварительные требования

- Установите [Node.js](https://nodejs.org/) версии 22.18.0 или выше
- Убедитесь, что используете правильную версию Node.js:
  ```bash
  node --version
  # Должно быть v22.18.0 или выше
  ```

### Установка и запуск

1. **Клонируйте репозиторий**:

   ```bash
   git clone https://github.com/dyakubovskiy/nodejs-boilerplate.git
   cd nodejs-boilerplate
   ```

2. **Установите зависимости**:

   ```bash
   npm install
   ```

3. **Запустите в режиме разработки**:

   ```bash
   npm run dev
   ```

   Сервер запустится с горячим перезапуском при изменениях.

4. **Сборка для production**:
   ```bash
   npm run build
   npm start
   ```

## 🛠 Доступные команды

- `npm run dev` - запуск в режиме разработки с hot-reload
- `npm run build` - сборка проекта в папку `dist/`
- `npm start` - запуск собранного проекта
- `npm run format` - форматирование кода с Prettier
- `npm run format:check` - проверка форматирования
- `npm run lint` - проверка кода с ESLint
- `npm run lint:fix` - автоматическое исправление проблем линтера
- `npm run type-check` - проверка типов TypeScript
- `npm run check` - полная проверка проекта (типы + линтинг + форматирование)

## ⚙️ Конфигурация

- `tsconfig.json` - настройки TypeScript
- `.eslintrc.js` - конфигурация ESLint
- `.prettierrc` - настройки форматирования Prettier

## 🔧 Настройка под свой проект

1. Измените название проекта в `package.json`
2. Обновите описание в этом README файле
3. Добавьте необходимые зависимости для вашего проекта

## 📝 Примечания

- Проект использует нативные ES-модули (import/export)
- Для разработки используется `tsx` для быстрой компиляции TypeScript
- В production используется компиляция через `tsc` + `tsc-alias` для корректных путей

## 🐛 Отладка

Для отладки используйте встроенные инструменты разработчика Node.js:

```bash
npm run dev
# Или для собранной версии
node --inspect dist/server.js
```
