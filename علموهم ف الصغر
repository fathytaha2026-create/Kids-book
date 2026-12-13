name: Build APKs
on:
  push:
  workflow_dispatch:
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - uses: gradle/actions/setup-gradle@v3
        with:
          gradle-version: 8.7
      - name: Build every project zip
        run: |
          mkdir -p src apks
          for z in *.zip; do
            if [ "$z" != "CallRecorder.zip" ]; then
              unzip -qo "$z" -d src
            fi
          done
          for d in src/*/; do
            n=$(basename "$d")
            if [ -f "$d/app/build.gradle.kts" ]; then
              (cd "$d" && gradle assembleDebug --no-daemon)
              cp "$d/app/build/outputs/apk/debug/app-debug.apk" "apks/$n.apk"
            fi
          done
      - uses: actions/upload-artifact@v4
        with:
          name: apks
          path: apks/
