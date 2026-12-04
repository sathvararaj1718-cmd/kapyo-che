name: Setup and Build
on:
  workflow_dispatch:
    inputs:
      build_apk:
        description: "APK banavo? (pehli vaar false)"
        type: boolean
        default: false
permissions:
  contents: write
jobs:
  go:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - name: Unpack zip
        run: |
          unzip -oq kapyo-che.zip
          rm -rf kapyo-che/.github
          cp -r kapyo-che/. .
          rm -rf kapyo-che
          git config user.name github-actions
          git config user.email actions@users.noreply.github.com
          git add -A
          git diff --cached --quiet || (git commit -m "Unpack project" && git push)
      - if: ${{ inputs.build_apk }}
        uses: actions/setup-node@v4
        with:
          node-version: 20
      - if: ${{ inputs.build_apk }}
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17
      - name: Build APK
        if: ${{ inputs.build_apk }}
        env:
          SERVER_URL: ${{ vars.SERVER_URL }}
        run: |
          [ -n "$SERVER_URL" ] || { echo "SERVER_URL set nathi"; exit 1; }
          sed -i "s|__SERVER_URL__|$SERVER_URL|" client/js/config.js
          npm install
          npx cap add android
          sed -i 's|<activity|<activity android:screenOrientation="sensorLandscape"|' android/app/src/main/AndroidManifest.xml
          sed -i 's|<item name="windowActionBar">false</item>|<item name="windowActionBar">false</item><item name="android:windowFullscreen">true</item>|' android/app/src/main/res/values/styles.xml
          npx cap sync android
          chmod +x android/gradlew
          cd android && ./gradlew assembleDebug --no-daemon
      - if: ${{ inputs.build_apk }}
        uses: actions/upload-artifact@v4
        with:
          name: kapyo-che-debug-apk
          path: android/app/build/outputs/apk/debug/app-debug.apkkapyo-che
github/workflows/setup.yml
