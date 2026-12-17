# Aime Mobile

Kotlin과 Android Views를 사용하는 네이티브 Android 시작 프로젝트입니다.

## 개발 환경

- JDK 17 또는 21
- Android SDK Platform 36, Build Tools 35.0.0, Platform Tools
- Gradle 8.13은 저장소의 Gradle Wrapper가 내려받습니다.
- 앱은 Android 8.0(API 26) 이상에서 실행됩니다.

Android Studio에서 이 디렉터리를 열면 Gradle 프로젝트로 가져올 수 있습니다. 터미널에서 작업할 때는 설치된 Android SDK의 경로를 `ANDROID_HOME`에 지정합니다. Codex Cloud에서는 먼저 `source /workspace/.android-dev/env.sh`를 실행합니다.

## 빌드와 검사

```sh
./gradlew :app:assembleDebug :app:lintDebug
```

APK는 `app/build/outputs/apk/debug/app-debug.apk`에 생성됩니다. 연결된 Android 기기나 실행 중인 에뮬레이터가 있으면 다음 명령으로 설치하고 시작할 수 있습니다.

```sh
adb devices
adb install -r app/build/outputs/apk/debug/app-debug.apk
adb shell am start -n com.sarnai.aime/.MainActivity
```
