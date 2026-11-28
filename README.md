# Yukis Chess — сборка APK

## Вариант 1 (проще всего, без установки Android Studio): GitHub
1. Создайте пустой репозиторий на github.com и загрузите в него всё содержимое этой папки (вместе с `.github`).
2. Откройте вкладку **Actions → Build APK → Run workflow**.
3. Через ~5 минут скачайте `YukisChess-apk` → внутри `app-debug.apk`. Установите на телефон (разрешите установку из неизвестных источников).

## Вариант 2: локально (нужны Node.js 18+, JDK 17, Android Studio/SDK)
```
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```
APK: `android/app/build/outputs/apk/debug/app-debug.apk`
(или `npx cap open android` и Build → Build APK).

## Обновление игры
Правьте `www/index.html`, затем `npx cap sync android` и пересоберите.

## Важно
- Stockfish работает как Web Worker, поэтому открывать `index.html` двойным кликом (file://) нельзя —
  там включится встроенный простой движок. В APK и на любом http(s)-сервере (`python3 -m http.server`) работает Stockfish 19.
- Шрифты подгружаются из Google Fonts при наличии интернета; без него — системные.
