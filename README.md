# materialme__min

Мини-фреймворк из проекта [MaterialMe](https://github.com/Dex719/materialme) — два файла (CSS + JS), которые дают готовые UI-компоненты в стиле **Material You** на любой HTML-странице.

## Подключение

Скачай файлы и подключи в `<head>` страницы:

```html
<link rel="stylesheet" href="material-me__min.css">
<script src="material-me__min.js" defer></script>
```

Готово — никакой сборки, никаких зависимостей.

## Компоненты

Все компоненты управляются CSS-классами с префиксом `mm-`.

### Тёмная / светлая тема

По умолчанию — тёмная тема. Для светлой добавь класс на `<body>`:

```html
<body class="light-theme">
```

---

### Кнопки

```html
<button class="mm-btn mm-btn-filled">Filled</button>
<button class="mm-btn mm-btn-tonal">Tonal</button>
<button class="mm-btn mm-btn-outlined">Outlined</button>
<button class="mm-btn mm-btn-elevated">Elevated</button>
<button class="mm-btn mm-btn-text">Text</button>
```

### Иконочные кнопки

```html
<button class="mm-icon-btn mm-btn-filled">
  <svg>...</svg>
</button>
```

### FAB (Floating Action Button)

```html
<!-- Обычный -->
<button class="mm-fab mm-fab-filled"><svg>...</svg></button>

<!-- Маленький -->
<button class="mm-fab mm-fab-filled small"><svg>...</svg></button>

<!-- Большой -->
<button class="mm-fab mm-fab-filled large"><svg>...</svg></button>

<!-- Расширенный с текстом -->
<button class="mm-fab-extended mm-fab-filled"><svg>...</svg> Создать</button>
```

---

### Чекбокс

```html
<label class="mm-checkbox">
  <input type="checkbox">
  <span class="mm-visual"><span class="mm-visual-icon"></span></span>
  <span class="mm-label">Текст</span>
</label>
```

### Радиокнопка

```html
<label class="mm-radio">
  <input type="radio" name="group">
  <span class="mm-visual"><span class="mm-visual-dot"></span></span>
  <span class="mm-label">Вариант</span>
</label>
```

### Switch (тоггл)

```html
<label class="mm-switch">
  <input type="checkbox">
  <span class="mm-visual"><span class="mm-visual-thumb"></span></span>
  <span class="mm-label">Включить</span>
</label>
```

Цвета для всех трёх: добавь `mm-color-red`, `mm-color-green` или `mm-color-blue`.

---

### Слайдер (одиночный)

```html
<div class="mm-slider-container">
  <span class="mm-slider-tooltip"></span>
  <input type="range" class="mm-slider" min="0" max="100" value="40" data-icon="🔊">
</div>
```

### Слайдер (диапазон)

```html
<div class="mm-range-slider">
  <div class="mm-slider-track"></div>
  <span class="mm-slider-tooltip"></span>
  <span class="mm-slider-tooltip"></span>
  <input type="range" min="0" max="100" value="20" data-icon="$">
  <input type="range" min="0" max="100" value="70" data-icon="$">
</div>
```

---

### Табы

```html
<div class="mm-tabs-wrapper">
  <div class="mm-tabs-header">
    <button class="mm-tab active" data-target="tab1">
      <svg>...</svg>
      Первый
    </button>
    <button class="mm-tab" data-target="tab2">
      <svg>...</svg>
      Второй
    </button>
  </div>
  <div class="mm-tabs-content">
    <div class="tab-content-pane active" id="tab1">Контент первого</div>
    <div class="tab-content-pane" id="tab2">Контент второго</div>
  </div>
</div>
```

---

## Кастомизация цвета

Основной акцентный цвет — индиго (`#4F46E5`). Переопредели переменную в своём CSS:

```css
:root {
  --color-purple: #your-color;
}
```

## Состав

```
material-me__min.css   — стили всех компонентов
material-me__min.js    — логика табов и слайдеров
```
