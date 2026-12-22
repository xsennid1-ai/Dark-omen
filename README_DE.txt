DARK OMEN – ANDROID-PROJEKT
============================

Dies ist ein Android-Studio-Projekt, das die touch-optimierte Dark-Omen-Demo
als lokale WebView-App verpackt. Es ist noch keine fertig kompilierte APK.

APK erstellen:
1. Android Studio auf einem Computer installieren.
2. Dieses ZIP entpacken.
3. In Android Studio: File > Open und den Ordner "DarkOmenAndroid" auswählen.
4. Warten, bis Gradle-Synchronisierung und Android SDK eingerichtet sind.
5. Menü Build > Build Bundle(s) / APK(s) > Build APK(s) auswählen.
6. Die APK liegt danach unter:
   app/build/outputs/apk/debug/app-debug.apk
7. APK aufs Android-Handy übertragen und installieren.
   Gegebenenfalls Android erlaubt die Installation aus dieser Quelle.

Technik:
- Min. Android 6.0 (API 23)
- App-ID: de.darkomen.game
- Offline-Spielinhalt aus app/src/main/assets/index.html
- Keine Internetberechtigung erforderlich

Hinweis:
Eine APK kann in dieser Umgebung nicht kompiliert werden, da Android SDK,
Build Tools und Gradle hier nicht installiert sind.
