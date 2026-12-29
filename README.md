
name: Build M S Railway India APK

on:
  workflow_dispatch:
  push:
    branches: [ main ]

permissions:
  contents: read

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: '8.9'

      - name: Extract Android project
        run: unzip -o MS_RAILWAY_INDIA_ANDROID_SOURCE.zip -d source

      - name: Fix Java version
        run: |
          python3 - <<'PY'
          from pathlib import Path

          p = Path("source/MsRailwayIndia/app/build.gradle.kts")
          s = p.read_text()

          old = "    buildFeatures { compose = true }"
          new = """    compileOptions {
              sourceCompatibility = JavaVersion.VERSION_17
              targetCompatibility = JavaVersion.VERSION_17
          }
          buildFeatures { compose = true }"""

          if "sourceCompatibility = JavaVersion.VERSION_17" not in s:
              assert old in s, "Gradle configuration not found"
              s = s.replace(old, new)

          p.write_text(s)
          PY

      - name: Build APK
        run: gradle -p source/MsRailwayIndia assembleDebug

      - name: Upload APK
        uses: actions/upload-artifact@v4
        with:
          name: MS-RAILWAY-INDIA-APK
          path: source/MsRailwayIndia/app/build/outputs/apk/debug/app-debug.apk
