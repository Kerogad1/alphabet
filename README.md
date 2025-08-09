Arabic Alphabet — Enhanced (Kotlin + Jetpack Compose)
---------------------------------------------------

What's new in this enhanced version:
- Improved child-friendly UI (larger fonts, cards, spacing).
- Navigation-based app structure (Home, Letter Detail, Quiz).
- Quiz implemented: audio prompt + 3 choices; scoring and result screen.
- TTS for pronunciation.
- AdMob placeholders (test IDs).

Files of interest to customize:
- app/src/main/java/com/example/arabicalphabet/ArabicLetters.kt  -> change words or drawable references
- app/src/main/res/drawable/placeholder.png -> replace with your images (same filename)
- app/src/main/java/com/example/arabicalphabet/AdManager.kt -> replace Ad Unit IDs with real ones when ready
- AndroidManifest.xml -> add your AdMob App ID meta-data when enabling ads

How to build an APK locally:
1) Install Android Studio (recommended) or SDK + Gradle CLI.
2) Open the project (Open > select the folder you unzipped).
3) Let Gradle sync; install any required SDK components if prompted.
4) From Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s).
   Or from terminal (if SDK & Java installed): ./gradlew assembleDebug
5) The debug APK will be at: app/build/outputs/apk/debug/app-debug.apk

If you don't want to install Android Studio, use an online CI/build service (example: Codemagic):
- Sign up for Codemagic, connect a GitHub repo (push this project to a repo), create a workflow for Android build, and run the build to get an APK.
- Codemagic or Bitrise both support building Android Gradle projects (you may need to configure SDK version and Java version).

Notes about ads & kids policy:
- The app targets children; follow Google Play policies for ads in apps for children and set appropriate ad settings in AdMob (e.g., limited ads personalization) and include a privacy policy.

I cannot build an APK inside this environment (no Android SDK/Gradle). However, I prepared a full source project you can download and build locally or via an online service. If you want, I can provide a ready-to-use GitHub Actions workflow or a Codemagic YAML to build the APK automatically when you push the repo — tell me which you prefer and I'll include it.
