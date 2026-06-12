# Кошка-Погодушка — Android (WebView)

Минимальное Android-приложение, которое открывает локальный `index.html` во встроенном WebView. Погода тянется напрямую с Open-Meteo по интернету.

## Структура

```
weather-cat-android/
├── settings.gradle.kts
├── build.gradle.kts
├── gradle.properties
└── app/
    ├── build.gradle.kts
    └── src/main/
        ├── AndroidManifest.xml
        ├── java/com/weathercat/app/MainActivity.kt
        ├── res/...
        └── assets/index.html      <-- веб-страница приложения
```

## Сборка APK

### Вариант A — Android Studio (рекомендуется)

1. Скачать Android Studio: https://developer.android.com/studio
2. `File → Open…` → выбрать папку `weather-cat-android`.
3. Android Studio предложит загрузить недостающий SDK — согласиться.
4. `Build → Build Bundle(s) / APK(s) → Build APK(s)`.
5. Готовый файл: `app/build/outputs/apk/debug/app-debug.apk`.
6. Скопировать APK на телефон, открыть, разрешить установку из неизвестных источников.

### Вариант B — командная строка

Требуется JDK 17 и Android command-line tools (sdkmanager, build-tools, platforms;android-34).
Установить:

```bash
# JDK 17 (любой дистрибутив, например Temurin)
# Android cmdline-tools: https://developer.android.com/studio#command-line-tools-only
sdkmanager "platforms;android-34" "build-tools;34.0.0" "platform-tools"
```

Затем в папке проекта:

```bash
gradle wrapper
./gradlew assembleDebug
```

APK будет в `app/build/outputs/apk/debug/app-debug.apk`.

## Обновление веб-страницы

Файл `app/src/main/assets/index.html` — копия `weather-cat/index.html`. Если меняешь веб-версию, замени этот файл и пересобери APK.

## Что внутри MainActivity

- WebView с включённым JavaScript и DOM Storage.
- Кнопка «Назад» возвращает по истории WebView, если есть куда вернуться.
- Иконка приложения — векторная серая кошка (adaptive icon).
