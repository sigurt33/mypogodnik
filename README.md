# Кошка-Погодушка 🐱☔

Милое погодное приложение с анимированной кошкой: веб-версия в одном HTML-файле и Android-обёртка (WebView). Погода — с бесплатного [Open-Meteo API](https://open-meteo.com), без ключей и регистрации.

![Desktop](docs/screenshots/desktop.png)

## Возможности

- 🐱 Анимированная SVG-кошка, которая реагирует на погоду (прячется от грозы, греется на солнышке) и даёт советы — «возьми зонтик», «надень кофточку»
- 🌦️ Текущая погода + ощущается как, ветер, вероятность дождя
- 📍 Погода сразу в трёх городах (настраивается в одном месте в коде)
- ⏰ Прогноз по часам на сегодня
- 📅 Прогноз на неделю
- 📱 Адаптивная вёрстка + Android-приложение

## Мобильная версия

<img src="docs/screenshots/mobile.png" width="320" alt="Mobile">

## Запуск веб-версии

Просто открыть `web/index.html` в браузере — никакой сборки, серверов и API-ключей.

## Свои города

В `index.html` отредактировать массив `PLACES`:

```js
const PLACES = [
  { name: 'Пинск',  lat: 52.1229, lon: 26.0951 },
  { name: 'Брест',  lat: 52.0976, lon: 23.7341 },
  { name: 'Минск',  lat: 53.9023, lon: 27.5619 }
];
```

## Сборка Android APK

```
android/  — минимальный Gradle-проект: WebView открывает локальный index.html
```

1. Открыть папку `android/` в Android Studio
2. `Build → Build Bundle(s) / APK(s) → Build APK(s)`
3. Готовый файл: `android/app/build/outputs/apk/debug/app-debug.apk`

Либо из консоли (нужен Android SDK):

```bash
cd android
./gradlew assembleDebug
```

Подробнее — в `android/README.md`.

## Стек

Чистый HTML + CSS + JavaScript, ноль зависимостей · Open-Meteo API · Android: Kotlin + WebView
