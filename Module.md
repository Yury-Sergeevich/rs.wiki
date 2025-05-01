
**Модуль/Плагин** | **Назначение **| **Версия **| **Поддержка Nuxt 3** | **Установка** | **Примечания**
-- | -- | -- | -- | -- | -- | 
@unocss/nuxt | Atomic CSS engine | 0.58.4 | ✅ Полная | npm install @unocss/nuxt unocss --save-dev | Замена Tailwind, 3x меньше CSS
@nuxt/rspack | Интеграция Rspack | 0.5.2 | ✅ Официальная | npm install @nuxt/rspack @rspack/core --save-dev | Требует Node 18+
@nuxt/eslint | ESLint интеграция | 0.3.15 | ✅ Нативная | npm install @nuxt/eslint @nuxt/eslint-config --save-dev | Flat config
vite-plugin-visualizer | Анализ бандла | 5.11.0 | ✅ Через Vite | npm install vite-plugin-visualizer --save-dev | Только для dev
simple-git-hooks | Легкие Git хуки | 3.1.1 | ✅ Универсальный | npm install simple-git-hooks --save-dev | Замена husky
lightningcss | Обработка CSS | 1.25.0 | ✅ Через Rspack | npm install lightningcss --save-dev | Нативный CSS-пайплайн
eslint-plugin-stylistic | Правила форматирования | 0.3.0 | ✅ Совместим | npm install @stylistic/eslint-plugin --save


````
### Базовый набор
npm install @unocss/nuxt @nuxt/rspack @nuxt/eslint --save-dev

### Опциональные инструменты
npm install vite-plugin-visualizer simple-git-hooks @stylistic/eslint-plugin --save-dev

### Для TypeScript
npm install typescript @nuxt/types --save-dev

````

