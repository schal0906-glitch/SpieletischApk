# Spieletisch APK

Schach, Dame, Kniffel und Mensch ärgere dich nicht – als native Android-App.

## Automatischer APK-Build

Diese Repository nutzt GitHub Actions, um automatisch eine APK zu bauen.

### APK herunterladen:

1. Gehe zum Tab **Actions** in diesem Repository
2. Wähle den neuesten Workflow-Lauf **Build APK**
3. Scrolle nach unten zu **Artifacts**
4. Lade **spieletisch-apk** herunter und entpacke die ZIP
5. Die Datei `app-debug.apk` kannst du auf deinem Android-Handy installieren

### Manuell einen Build anstoßen:

Gehe zu **Actions → Build APK → Run workflow**

## Lokaler Build (optional)

```bash
npm install
npx cap add android
npx cap sync android
cd android && ./gradlew assembleDebug
```

Die APK liegt dann unter `android/app/build/outputs/apk/debug/app-debug.apk`.
