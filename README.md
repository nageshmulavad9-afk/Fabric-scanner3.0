# Fabric-scanner-2.0
Fabric scanner and counting threads 
name: Build APK
on: [push, workflow_dispatch]
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"
      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.9"
      - name: Unzip the project
        run: unzip -o ThreadScanAI.zip
      - name: Build
        working-directory: ThreadScanAI
        run: gradle assembleDebug --no-daemon --stacktrace
      - uses: actions/upload-artifact@v4
        with:
          name: ThreadScanAI-apk
          path: ThreadScanAI/app/build/outputs/apk/debug/app-debug.apk
