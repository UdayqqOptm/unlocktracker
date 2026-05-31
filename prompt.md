# 🤖 AGENTS.md — Android App Development Guide

> **Purpose:** Step-by-step instructions for AI agents (or yourself) to create
> new Android apps using our existing setup. No re-installation needed.
>
> **Machine:** MacBook Apple Silicon, macOS Sequoia
> **Location:** /Users/vemula_teja@optum.com/Projects/expo_test/

---

## Pre-Installed Tools (DO NOT re-install)

```
✅ Node.js 18+          → Already in PATH
✅ pnpm                 → Already in PATH (PRIMARY package manager)
✅ Java JDK 17          → /opt/homebrew/opt/openjdk@17/
✅ Android SDK           → ~/Library/Android/sdk/
✅ ADB                  → ~/Library/Android/sdk/platform-tools/
✅ Gradle               → Downloaded per project automatically
✅ Corporate SSL Certs  → Already imported into Java cacerts
✅ Homebrew             → Already installed
```

### Environment Variables (already in ~/.zshrc)

```bash
export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

---

## ⚠️ CRITICAL: Package Manager Rules

### We use pnpm — NOT npm

```
✅ pnpm install              → Use this
✅ pnpm add <package>        → Use this
✅ pnpm remove <package>     → Use this

❌ npm install               → NEVER use
❌ npm i                     → NEVER use
❌ yarn install              → NEVER use
```

### Why pnpm?

```
1. Faster than npm (cached packages, hard links)
2. Strict dependency resolution (no phantom dependencies)
3. Disk efficient (shared store across projects)
4. Already installed and configured on this machine
```

### Preventing npm from Running Automatically

Several Expo commands secretly run `npm install` under the hood.
**Always use these flags and environment variables:**

```bash
# SET THIS AT THE TOP OF EVERY SCRIPT
export EXPO_PACKAGE_MANAGER=pnpm

# Creating new project — use --no-install flag
npx create-expo-app@latest "my-app" --template blank --no-install
cd my-app
pnpm install    # ← Install manually with pnpm

# Installing expo packages — EXPO_PACKAGE_MANAGER handles this
npx expo install expo-av expo-media-library    # ← Will use pnpm automatically
```

### Commands That Secretly Run npm (BEWARE)

| Command | Problem | Fix |
|---------|---------|-----|
| `npx create-expo-app` | Runs `npm install` after creating project | Add `--no-install` flag |
| `npx expo install` | Uses npm by default | Set `export EXPO_PACKAGE_MANAGER=pnpm` |
| `npx expo prebuild` | May run `npm install` for native deps | Set `export EXPO_PACKAGE_MANAGER=pnpm` |

### If npm Accidentally Ran (How to Fix)

```bash
# Remove npm artifacts
rm -f package-lock.json
rm -rf node_modules

# Reinstall with pnpm
pnpm install
```

### How to Verify You're Using pnpm

```bash
# Check: should see pnpm-lock.yaml, NOT package-lock.json
ls *.lock*

# ✅ Good: pnpm-lock.yaml
# ❌ Bad:  package-lock.json  → npm ran somewhere, fix it
```

---

## New Project Template Script

### Usage

```bash
# Copy this script, change APP_NAME and APP_PACKAGE, run it.
# That's it. APK on your phone in ~5 minutes.
```

### Script: `create-app.sh`

```bash
#!/bin/bash
set -e

# ============================================================
# CONFIGURE THESE FOR EACH NEW PROJECT
# ============================================================
APP_NAME="my-new-app"
APP_PACKAGE="com.myapp.name"
PROJECT_ROOT="/Users/vemula_teja@optum.com/Projects/expo_test"
# ============================================================

FULL_PATH="$PROJECT_ROOT/$APP_NAME"
JAVA_HOME=$(/usr/libexec/java_home -v 17)
CACERTS="$JAVA_HOME/lib/security/cacerts"

# Force Expo to use pnpm everywhere
export EXPO_PACKAGE_MANAGER=pnpm

GREEN='\033[0;32m'
CYAN='\033[0;36m'
NC='\033[0m'

echo -e "${CYAN}🚀 Creating new app: $APP_NAME${NC}"

# ---- Step 1: Create Expo Project (NO auto npm install) ----
cd "$PROJECT_ROOT"
if [ -d "$APP_NAME" ]; then
    echo "⚠️  Directory exists. Remove it? (y/n)"
    read -r CONFIRM
    if [ "$CONFIRM" = "y" ]; then
        rm -rf "$APP_NAME"
    else
        exit 1
    fi
fi

npx create-expo-app@latest "$APP_NAME" --template blank --no-install
echo -e "${GREEN}✅ Project created (npm skipped)${NC}"

# ---- Step 2: Install Dependencies with pnpm ----
cd "$FULL_PATH"
pnpm install 2>&1 | tail -5

# Add your dependencies here based on app type
# npx expo install expo-camera          # Camera app
# npx expo install expo-location        # Location app
# npx expo install expo-sensors         # Sensor app
# npx expo install expo-notifications   # Push notifications

echo -e "${GREEN}✅ Dependencies installed via pnpm${NC}"

# ---- Step 3: Update app.json ----
cat > app.json << APPJSON
{
  "expo": {
    "name": "$APP_NAME",
    "slug": "$APP_NAME",
    "version": "1.0.0",
    "orientation": "portrait",
    "userInterfaceStyle": "dark",
    "newArchEnabled": true,
    "splash": {
      "backgroundColor": "#121212"
    },
    "android": {
      "adaptiveIcon": {
        "backgroundColor": "#121212"
      },
      "package": "$APP_PACKAGE"
    }
  }
}
APPJSON
echo -e "${GREEN}✅ app.json configured${NC}"

# ---- Step 4: Generate Android Project ----
npx expo prebuild --platform android --clean
echo -e "${GREEN}✅ Android project generated${NC}"

# ---- Step 5: Apply Required Patches ----

# 5a. Fix Gradle version (9.x → 8.13)
sed -i '' 's/gradle-9\.[0-9.]*-bin.zip/gradle-8.13-bin.zip/' \
  android/gradle/wrapper/gradle-wrapper.properties

# 5b. Fix foojay plugin in settings.gradle.kts
SETTINGS_FILE=$(find node_modules -path \
  "*@react-native/gradle-plugin/settings.gradle.kts" \
  -type f 2>/dev/null | head -1)

if [ -n "$SETTINGS_FILE" ]; then
cat > "$SETTINGS_FILE" << 'FIXKTS'
pluginManagement {
    repositories {
        mavenCentral()
        google()
        gradlePluginPortal()
    }
}

plugins {
    // foojay removed - local JDK used
}

include(
    ":react-native-gradle-plugin",
    ":settings-plugin",
    ":shared",
    ":shared-testutil",
)

rootProject.name = "gradle-plugin-root"
FIXKTS
fi

# 5c. Fix ktfmt in root build.gradle.kts
BUILD_FILE=$(find node_modules -path \
  "*@react-native/gradle-plugin/build.gradle.kts" \
  -type f 2>/dev/null | head -1)

if [ -n "$BUILD_FILE" ]; then
cat > "$BUILD_FILE" << 'FIXBUILD'
plugins {
  alias(libs.plugins.kotlin.jvm).apply(false)
}

tasks.register("build") {
  dependsOn(
      ":react-native-gradle-plugin:build",
      ":settings-plugin:build",
      ":shared-testutil:build",
      ":shared:build",
  )
}

tasks.register("clean") {
  dependsOn(
      ":react-native-gradle-plugin:clean",
      ":settings-plugin:clean",
      ":shared-testutil:clean",
      ":shared:clean",
  )
}
FIXBUILD
fi

# 5d. Remove ktfmt from ALL sub-project files
for FILE in $(grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@*/ \
  --include="*.kts" --include="*.gradle" -l 2>/dev/null); do
    sed -i '' '/ktfmt/d' "$FILE"
    sed -i '' '/com\.ncorti/d' "$FILE"
done

# 5e. Set SDK location
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties

echo -e "${GREEN}✅ All patches applied${NC}"

# ---- Step 6: Build Release APK ----
echo ""
echo -e "${CYAN}🔨 Building APK...${NC}"

cd android
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$CACERTS \
-Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease 2>&1
cd ..

APK_PATH="android/app/build/outputs/apk/release/app-release.apk"

if [ -f "$APK_PATH" ]; then
    APK_SIZE=$(du -h "$APK_PATH" | cut -f1)
    echo ""
    echo -e "${GREEN}🎉 BUILD SUCCESSFUL!${NC}"
    echo "📦 APK: $APK_PATH"
    echo "📏 Size: $APK_SIZE"

    # ---- Step 7: Install on Phone ----
    if adb devices | grep -q "device$"; then
        adb install -r "$APK_PATH"
        echo -e "${GREEN}✅ Installed on phone!${NC}"
    else
        echo "📱 Connect phone via USB and run:"
        echo "   adb install $APK_PATH"
    fi
else
    echo "❌ Build failed. Check errors above."
fi
```

---

## App Type Templates

### When creating a new app, install ONLY what you need:

### 🎵 Music / Audio App

```bash
npx expo install expo-av expo-media-library expo-file-system
```

```json
// app.json permissions
"android": {
  "permissions": [
    "android.permission.READ_EXTERNAL_STORAGE",
    "android.permission.READ_MEDIA_AUDIO"
  ]
}
```

### 📷 Camera App

```bash
npx expo install expo-camera expo-media-library expo-file-system
```

```json
"android": {
  "permissions": [
    "android.permission.CAMERA",
    "android.permission.WRITE_EXTERNAL_STORAGE"
  ]
}
```

### 📍 Location / Maps App

```bash
npx expo install expo-location expo-task-manager
```

```json
"android": {
  "permissions": [
    "android.permission.ACCESS_FINE_LOCATION",
    "android.permission.ACCESS_COARSE_LOCATION"
  ]
}
```

### 🔔 Notifications App

```bash
npx expo install expo-notifications expo-device expo-constants
```

```json
"android": {
  "permissions": [
    "android.permission.POST_NOTIFICATIONS"
  ]
}
```

### 📁 File Manager App

```bash
npx expo install expo-file-system expo-document-picker expo-sharing
```

### 🌐 Web Browser / API App

```bash
npx expo install expo-web-browser expo-linking
# No special permissions needed
```

### 💾 Database / Storage App

```bash
npx expo install expo-sqlite expo-file-system expo-secure-store
```

### 📇 Contacts App

```bash
npx expo install expo-contacts
```

```json
"android": {
  "permissions": [
    "android.permission.READ_CONTACTS"
  ]
}
```

### 🏋️ Sensors / Health App

```bash
npx expo install expo-sensors expo-device expo-battery
```

---

## Required Patches (Apply to EVERY new project)

> **Why:** React Native 0.83.x has known incompatibilities with Gradle 9.x
> and includes dev-only plugins (foojay, ktfmt) that fail on our setup.
> These patches are needed until React Native fixes these upstream.

### Patch 1: Gradle Version

```bash
# Downgrade Gradle 9.x → 8.13
sed -i '' 's/gradle-9\.[0-9.]*-bin.zip/gradle-8.13-bin.zip/' \
  android/gradle/wrapper/gradle-wrapper.properties
```

**When to stop doing this:** When React Native officially supports Gradle 9.x

### Patch 2: Remove foojay Plugin

```bash
# Rewrite settings.gradle.kts without foojay
SETTINGS_FILE=$(find node_modules -path \
  "*@react-native/gradle-plugin/settings.gradle.kts" -type f | head -1)
# (see full content in template script above)
```

**When to stop doing this:** When foojay plugin resolves correctly on our network, or React Native removes it.

### Patch 3: Remove ktfmt Plugin

```bash
# Remove from ALL files
for FILE in $(grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@*/ \
  --include="*.kts" --include="*.gradle" -l 2>/dev/null); do
    sed -i '' '/ktfmt/d' "$FILE"
    sed -i '' '/com\.ncorti/d' "$FILE"
done
```

**When to stop doing this:** When React Native removes ktfmt from the published gradle plugin.

### Patch 4: SDK Location

```bash
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties
```

**Always needed:** Expo prebuild doesn't auto-detect our SDK location.

### Patch 5: SSL Trust Store (Corporate Network)

```bash
# Pass when building
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$CACERTS \
-Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease
```

**When to stop doing this:** When not on corporate network, or if certificates are added system-wide.

---

## DO NOT Install / Use These

```
❌ npm install              → Use pnpm install
❌ npm i <package>          → Use pnpm add <package>
❌ yarn install             → Use pnpm install
❌ expo-permissions         → Deprecated. Each module has its own permissions.
❌ react-native-cli         → We use Expo, not bare React Native CLI.
❌ android-studio           → We use command-line SDK only.
❌ @react-native-community/cli → Expo handles this.
```

---

## Build Commands Cheatsheet

```bash
# ALWAYS use release for standalone APK
cd android
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$(
  /usr/libexec/java_home -v 17)/lib/security/cacerts \
  -Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease
cd ..

# Install on phone
adb install android/app/build/outputs/apk/release/app-release.apk

# Reinstall (overwrite existing)
adb install -r android/app/build/outputs/apk/release/app-release.apk

# Uninstall first then install
adb uninstall com.myapp.name
adb install android/app/build/outputs/apk/release/app-release.apk

# Clean build (if something is broken)
cd android && ./gradlew clean && cd ..
rm -rf android/.gradle

# Full nuclear clean
rm -rf android
npx expo prebuild --platform android --clean
# Then apply patches again
```

---

## ADB Commands Reference

```bash
# Check phone is connected
adb devices

# Install APK as app (recommended)
adb install app-release.apk

# Install replacing existing version (keep app data)
adb install -r app-release.apk

# Uninstall app
adb uninstall com.myapp.name

# Copy file TO phone storage (not install, just copy)
adb push local-file.apk /sdcard/Download/

# Copy file FROM phone
adb pull /sdcard/Download/somefile.txt ./

# Restart ADB if stuck
adb kill-server && adb start-server

# List installed packages
adb shell pm list packages | grep myapp
```

---

## Bash Tricks Used in Scripts

```bash
# Show only last 5 lines of command output (keep terminal clean)
pnpm install 2>&1 | tail -5
#   pnpm install  → runs the command
#   2>&1          → merge error stream into normal stream
#   |             → pipe combined output to next command
#   tail -5       → show only last 5 lines

# Hide ALL output (completely silent)
pnpm install > /dev/null 2>&1

# Show only first 3 lines
pnpm install 2>&1 | head -3
```

---

## Project Structure

```
my-app/
├── App.js                  ← Entry point
├── app.json                ← App configuration
├── package.json            ← Dependencies
├── pnpm-lock.yaml          ← pnpm lockfile (NOT package-lock.json)
├── src/                    ← Your code goes here
│   ├── screens/
│   ├── components/
│   ├── utils/
│   └── assets/
├── android/                ← Generated (don't edit much)
│   ├── app/
│   │   └── build/
│   │       └── outputs/
│   │           └── apk/
│   │               └── release/
│   │                   └── app-release.apk  ← YOUR APK
│   ├── gradle/
│   │   └── wrapper/
│   │       └── gradle-wrapper.properties    ← Fix Gradle version here
│   └── local.properties                     ← SDK location
├── node_modules/           ← Dependencies (don't edit)
├── Learnings.md            ← Issues & solutions reference
└── AGENTS.md               ← This file
```

---

## Troubleshooting Quick Reference

| Error | Fix |
|-------|-----|
| `Unable to locate Java Runtime` | `source ~/.zshrc` or reinstall JDK 17 |
| `gradle-9.x foojay not found` | Run Patch 1 + Patch 2 |
| `ktfmt not found` | Run Patch 3 |
| `PKIX path building failed` | Run Patch 5 (SSL trust store) |
| `SDK location not found` | Run Patch 4 (local.properties) |
| `expo-permissions compile error` | `pnpm remove expo-permissions` |
| `Unable to load script (red screen)` | Build release not debug: `assembleRelease` |
| `Cannot access audio file` | Use fallback URI methods (see Learnings.md) |
| `adb: command not found` | `source ~/.zshrc` |
| `No devices found` | Enable USB Debugging on phone |
| `Build takes forever` | First build is slow. Next builds: ~30-60 seconds |
| `Out of memory` | Add `-Xmx4096m` to `org.gradle.jvmargs` in `gradle.properties` |
| `package-lock.json appeared` | npm ran somewhere. `rm package-lock.json && rm -rf node_modules && pnpm install` |
| `Mixed lockfiles error` | Delete wrong lockfile, keep only `pnpm-lock.yaml` |
| `npx create-expo-app ran npm` | Forgot `--no-install` flag |
| `expo install used npm` | Forgot `export EXPO_PACKAGE_MANAGER=pnpm` |

---

## Phone Setup (One-Time)

```
1. Settings → About Phone → Tap "Build Number" 7 times
2. Settings → Developer Options → Enable "USB Debugging"
3. Connect USB → Tap "Allow" on phone popup
4. Check: ☑ "Always allow from this computer"
5. Verify: adb devices (should show your device)
```

---

## Quick Start (Copy-Paste Ready)

```bash
# Create new app in 5 minutes
APP_NAME="my-app"
cd /Users/vemula_teja@optum.com/Projects/expo_test

# Force pnpm everywhere
export EXPO_PACKAGE_MANAGER=pnpm

# Create project WITHOUT auto npm install
npx create-expo-app@latest $APP_NAME --template blank --no-install
cd $APP_NAME

# Install with pnpm
pnpm install

# Write your code in App.js / src/
# Install needed packages with: npx expo install <package>

npx expo prebuild --platform android --clean

sed -i '' 's/gradle-9\.[0-9.]*-bin.zip/gradle-8.13-bin.zip/' \
  android/gradle/wrapper/gradle-wrapper.properties

SETTINGS_FILE=$(find node_modules -path "*@react-native/gradle-plugin/settings.gradle.kts" -type f | head -1)
cat > "$SETTINGS_FILE" << 'EOF'
pluginManagement { repositories { mavenCentral(); google(); gradlePluginPortal() } }
plugins { }
include(":react-native-gradle-plugin",":settings-plugin",":shared",":shared-testutil")
rootProject.name = "gradle-plugin-root"
EOF

BUILD_FILE=$(find node_modules -path "*@react-native/gradle-plugin/build.gradle.kts" -type f | head -1)
cat > "$BUILD_FILE" << 'EOF'
plugins { alias(libs.plugins.kotlin.jvm).apply(false) }
tasks.register("build") { dependsOn(":react-native-gradle-plugin:build",":settings-plugin:build",":shared-testutil:build",":shared:build") }
tasks.register("clean") { dependsOn(":react-native-gradle-plugin:clean",":settings-plugin:clean",":shared-testutil:clean",":shared:clean") }
EOF

for F in $(grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@*/ --include="*.kts" -l 2>/dev/null); do
  sed -i '' '/ktfmt/d' "$F"; sed -i '' '/com\.ncorti/d' "$F"
done

echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties

CACERTS=$(/usr/libexec/java_home -v 17)/lib/security/cacerts
cd android
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$CACERTS -Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease
cd ..

adb install android/app/build/outputs/apk/release/app-release.apk
```

---

*This file is meant for AI agents and developers starting new projects.*
*All one-time installations are already done. Just follow the patches and build.*
*Always use pnpm. Never use npm or yarn.*
*See Learnings.md for detailed explanations of each issue.*


# 📚 Learnings & Findings — Expo Android App Development

> **Date:** March 2026
> **Project:** Music Player App (Expo + React Native)
> **Machine:** MacBook (Apple Silicon M-series), macOS Sequoia
> **Environment:** Corporate Network (Optum/UHG)

---

## Table of Contents

1. [What You Need (and Don't Need)](#1-what-you-need-and-dont-need)
2. [One-Time Setup Steps](#2-one-time-setup-steps)
3. [Issues Faced & Solutions](#3-issues-faced--solutions)
4. [Quick Reference Commands](#4-quick-reference-commands)
5. [New Project Checklist](#5-new-project-checklist)
6. [Key Concepts Learned](#6-key-concepts-learned)

---

## 1. What You Need (and Don't Need)

### ✅ Required (All FREE & Open Source)

| Tool | Purpose | Install Command |
|------|---------|-----------------|
| Node.js 18+ | JavaScript runtime | `brew install node` |
| pnpm | Package manager (faster than npm) | `brew install pnpm` |
| Java JDK 17 | Gradle needs it to build APK | `brew install openjdk@17` |
| Android SDK (CLI only) | Tools to create APK | `brew install --cask android-commandlinetools` |
| Expo CLI | React Native framework | Comes with `npx` |

### ❌ NOT Required

| Tool | Why Not Needed |
|------|----------------|
| Android Studio | Only need SDK command-line tools (~400MB vs ~8GB) |
| Xcode | Only needed for iOS builds |
| Expo Account | Only needed for cloud builds (EAS) |
| Any paid service | Everything is free and open source |

---

## 2. One-Time Setup Steps

### 2.1 Install Java JDK 17

```bash
brew install openjdk@17

# IMPORTANT: Create symlink so system finds it
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk \
  /Library/Java/JavaVirtualMachines/openjdk-17.jdk

# Add to shell config
echo 'export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"' >> ~/.zshrc
echo 'export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home' >> ~/.zshrc
source ~/.zshrc

# Verify
java -version  # Should show 17.x.x
```

### 2.2 Install Android SDK

```bash
brew install --cask android-commandlinetools

SDK_PATH="$HOME/Library/Android/sdk"
mkdir -p "$SDK_PATH"

# Install required packages
yes | sdkmanager --sdk_root="$SDK_PATH" "platform-tools"
yes | sdkmanager --sdk_root="$SDK_PATH" "platforms;android-35"
yes | sdkmanager --sdk_root="$SDK_PATH" "build-tools;35.0.0"

# Accept licenses
yes | sdkmanager --sdk_root="$SDK_PATH" --licenses

# Add to shell config
echo 'export ANDROID_HOME=$HOME/Library/Android/sdk' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/platform-tools' >> ~/.zshrc
echo 'export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin' >> ~/.zshrc
source ~/.zshrc
```

### 2.3 Fix Corporate SSL Certificates (Optum/UHG Network)

**This is CRITICAL on corporate networks.**

```bash
JAVA_HOME=$(/usr/libexec/java_home -v 17)
CACERTS="$JAVA_HOME/lib/security/cacerts"

# Capture corporate proxy certificates
echo | openssl s_client -connect dl.google.com:443 -showcerts 2>/dev/null | \
  perl -ne 'BEGIN{$n=0} if(/BEGIN CERT/){$n++;open(F,">/tmp/javacert$n.pem")} print F if $n'

# Import each certificate into Java trust store
for CERT in /tmp/javacert*.pem; do
    NAME=$(basename "$CERT" .pem)
    sudo keytool -delete -alias "$NAME" -keystore "$CACERTS" -storepass changeit 2>/dev/null || true
    sudo keytool -importcert -file "$CERT" -alias "$NAME" -keystore "$CACERTS" -storepass changeit -noprompt
done

# Verify SSL works
java -cp /tmp SSLTest  # Should print "SSL WORKS!"
```

**Why this is needed:**
- Corporate networks use SSL proxy/firewall that intercepts HTTPS
- The proxy replaces real SSL certificates with corporate ones
- Java doesn't trust corporate certificates by default
- Without this fix, Gradle cannot download ANY dependencies
- Error message: `PKIX path building failed: unable to find valid certification path`

---

## 3. Issues Faced & Solutions

### Issue 1: Java Not Found

```
Error: "The operation couldn't be completed. Unable to locate a Java Runtime."
```

**Cause:** Java JDK not installed or not in PATH.

**Solution:**
```bash
brew install openjdk@17
sudo ln -sfn /opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk \
  /Library/Java/JavaVirtualMachines/openjdk-17.jdk
echo 'export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home' >> ~/.zshrc
source ~/.zshrc
```

**Key Learning:** After `brew install`, you MUST create the symlink and set JAVA_HOME. Brew tells you this in the "Caveats" section — always read it!

---

### Issue 2: Gradle Version Too New

```
Error: Plugin [id: 'org.gradle.toolchains.foojay-resolver-convention'] was not found
```

**Cause:** Expo generated Gradle 9.0.0 which is incompatible with React Native 0.83.x.

**Solution:**
```bash
sed -i '' 's/gradle-9\.[0-9.]*-bin.zip/gradle-8.13-bin.zip/' \
  android/gradle/wrapper/gradle-wrapper.properties
```

**Key Learning:**
- React Native 0.83.x requires Gradle 8.x (NOT 9.x)
- Always check `android/gradle/wrapper/gradle-wrapper.properties` after `expo prebuild`
- Gradle 8.13 is the safe version for current React Native

---

### Issue 3: foojay-resolver Plugin Not Found

```
Error: Plugin [id: 'org.gradle.toolchains.foojay-resolver-convention', version: '0.5.0'] was not found
```

**Cause:** The React Native gradle plugin's `settings.gradle.kts` references this plugin, but it can't be downloaded (SSL or version issue).

**Solution:** Remove the plugin — it's only for auto-downloading JDKs (we already have Java installed locally).

```bash
SETTINGS_FILE=$(find node_modules -path "*@react-native/gradle-plugin/settings.gradle.kts" -type f | head -1)

cat > "$SETTINGS_FILE" << 'EOF'
pluginManagement {
    repositories {
        mavenCentral()
        google()
        gradlePluginPortal()
    }
}

plugins {
    // foojay removed - local JDK used
}

include(
    ":react-native-gradle-plugin",
    ":settings-plugin",
    ":shared",
    ":shared-testutil",
)

rootProject.name = "gradle-plugin-root"
EOF
```

**Key Learning:** The foojay plugin is OPTIONAL. It auto-provisions JDKs. Since we installed Java manually, we don't need it.

---

### Issue 4: ktfmt Plugin Not Found (Multiple Files!)

```
Error: Plugin [id: 'com.ncorti.ktfmt.gradle', version: '0.22.0'] was not found
```

**Cause:** The `ktfmt` code formatter plugin exists in MULTIPLE files inside the React Native gradle plugin. Removing it from one file isn't enough.

**Solution:** Find and remove from ALL files:

```bash
# Find ALL files with ktfmt
grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@0.83.2/ \
  --include="*.kts" --include="*.gradle" -l

# Remove ktfmt lines from all of them
for FILE in $(grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@0.83.2/ \
  --include="*.kts" --include="*.gradle" -l); do
    sed -i '' '/ktfmt/d' "$FILE"
    sed -i '' '/com\.ncorti/d' "$FILE"
done
```

**Files affected (4 total):**
```
.../gradle-plugin/build.gradle.kts
.../gradle-plugin/react-native-gradle-plugin/build.gradle.kts
.../gradle-plugin/settings-plugin/build.gradle.kts
.../gradle-plugin/shared/build.gradle.kts
.../gradle-plugin/shared-testutil/build.gradle.kts
```

**Key Learning:**
- When removing a plugin, search ALL files, not just the one in the error
- Use `grep -r` to find every occurrence
- `sed -i '' '/pattern/d'` safely removes lines on macOS
- Be careful with sed — removing random lines can break Kotlin syntax
- For `build.gradle.kts`, rewrite the entire file rather than using sed

---

### Issue 5: SSL Handshake Exception (Corporate Proxy)

```
Error: PKIX path building failed: unable to find valid certification path to requested target
Could not GET 'https://dl.google.com/dl/android/maven2/...'
```

**Cause:** Corporate network (Optum) has SSL proxy that intercepts HTTPS. Java doesn't trust the corporate certificate.

**What DIDN'T work:**
- `javax.net.ssl.trustAll=true` in gradle.properties (Gradle ignores it)
- `GRADLE_OPTS` environment variable
- `--init-script` with SSL bypass

**What DID work:** Importing corporate certificates into Java's trust store.

```bash
# Capture certificates using perl (works on macOS!)
echo | openssl s_client -connect dl.google.com:443 -showcerts 2>/dev/null | \
  perl -ne 'BEGIN{$n=0} if(/BEGIN CERT/){$n++;open(F,">/tmp/javacert$n.pem")} print F if $n'

# Import into Java cacerts
JAVA_HOME=$(/usr/libexec/java_home -v 17)
CACERTS="$JAVA_HOME/lib/security/cacerts"

for CERT in /tmp/javacert*.pem; do
    NAME=$(basename "$CERT" .pem)
    sudo keytool -importcert -file "$CERT" -alias "$NAME" \
      -keystore "$CACERTS" -storepass changeit -noprompt
done
```

**AND pass trust store explicitly when building:**
```bash
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$CACERTS -Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease
```

**Key Learnings:**
- Corporate SSL proxies are the #1 pain point for developers
- `curl` works fine (uses system certificates) but Java has its OWN trust store
- Java's trust store is at: `$JAVA_HOME/lib/security/cacerts`
- Default password is always `changeit`
- Must import ALL certificates in the chain (usually 3)
- `awk` on macOS is different from Linux — use `perl` for splitting certificates
- `csplit` on macOS also behaves differently — `perl` is most reliable
- Must kill Gradle daemons after importing certs (`./gradlew --stop`)
- Must pass `JAVA_TOOL_OPTIONS` with explicit trust store path

---

### Issue 6: Android SDK Not Found

```
Error: SDK location not found. Define a valid SDK location with ANDROID_HOME
```

**Solution:**
```bash
# Set environment variable
export ANDROID_HOME=$HOME/Library/Android/sdk

# Create local.properties in android folder
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties
```

**Key Learning:** Two places to set SDK location:
1. `ANDROID_HOME` environment variable (global)
2. `android/local.properties` file (per project)
Both should be set for reliability.

---

### Issue 7: expo-permissions Compilation Error

```
Error: Unresolved reference 'ExportedModule'
Error: Unresolved reference 'ExpoMethod'
```

**Cause:** `expo-permissions` package is DEPRECATED and incompatible with Expo SDK 55. It uses old APIs that no longer exist.

**Solution:**
```bash
pnpm remove expo-permissions
```

**Key Learning:**
- `expo-permissions` is deprecated since Expo SDK 41
- Each Expo module now handles its own permissions
- `expo-media-library` has built-in `requestPermissionsAsync()`
- `expo-av` has built-in audio permissions
- Don't install `expo-permissions` for new projects

---

### Issue 8: Debug APK Shows Red Error Screen

```
Error: "Unable to load script. Make sure you're running Metro..."
```

**Cause:** Debug APK expects a Metro dev server running on computer. JavaScript is NOT bundled inside debug APK.

**Solution:** Build RELEASE APK instead:
```bash
./gradlew assembleRelease    # JavaScript bundled inside
# NOT
./gradlew assembleDebug      # Needs Metro server
```

**Key Learning:**
```
Debug APK:
  - JavaScript loaded from Metro dev server (computer)
  - Needs USB connection or same WiFi
  - Good for development (hot reload)
  - Shows red error screen if no server

Release APK:
  - JavaScript bundled INSIDE the APK
  - Works standalone, no computer needed
  - This is what you share with others
  - This is what goes to Play Store
```

---

### Issue 9: Audio Files Won't Play

```
Error: "Cannot access this audio file"
```

**Cause:** `MediaLibrary.getAssetInfoAsync()` sometimes returns null URI on certain Android versions.

**Solution:** Try multiple URI methods with fallback:
```javascript
// Method 1: Direct URI from MediaLibrary
let uri = song.uri;

// Method 2: Get asset info
if (!uri) {
  const assetInfo = await MediaLibrary.getAssetInfoAsync(song.id);
  uri = assetInfo.localUri || assetInfo.uri;
}

// Method 3: Content URI
if (!uri) {
  uri = `content://media/external/audio/media/${song.id}`;
}
```

**Key Learning:** Always have fallback methods for accessing media files on Android. Different Android versions and manufacturers handle media URIs differently.

---

### Issue 10: ADB Command Not Found

```
Error: zsh: command not found: adb
```

**Cause:** Android SDK platform-tools not in PATH.

**Solution:**
```bash
echo 'export PATH=$PATH:$HOME/Library/Android/sdk/platform-tools' >> ~/.zshrc
source ~/.zshrc
```

---

### Issue 11: macOS awk/csplit Incompatibility

```
Error: awk: syntax error at source line 1
```

**Cause:** macOS uses BSD versions of `awk` and `csplit` which have different syntax than GNU/Linux versions.

**Solution:** Use `perl` instead — it works the same on all platforms:
```bash
# Instead of awk for splitting certificates:
perl -ne 'BEGIN{$n=0} if(/BEGIN CERT/){$n++;open(F,">/tmp/cert$n.pem")} print F if $n'
```

**Key Learning:** On macOS, prefer `perl` or `python3` over `awk`/`csplit` for complex text processing.

---

## 4. Quick Reference Commands

### Build Commands

```bash
# Build debug APK (needs Metro server)
cd android && ./gradlew assembleDebug && cd ..

# Build release APK (standalone - USE THIS)
cd android && ./gradlew assembleRelease && cd ..

# Build with SSL fix (corporate network)
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$(java -XshowSettings:property -version 2>&1 | grep java.home | awk '{print $3}')/lib/security/cacerts -Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease

# Clean build
cd android && ./gradlew clean && cd ..

# APK locations
# Debug:   android/app/build/outputs/apk/debug/app-debug.apk
# Release: android/app/build/outputs/apk/release/app-release.apk
```

### ADB Commands

```bash
# List connected devices
adb devices

# Install APK
adb install path/to/app.apk

# Reinstall (overwrite)
adb install -r path/to/app.apk

# Uninstall
adb uninstall com.musicplayer.app

# Push file to phone
adb push file.apk /sdcard/Download/

# View logs
adb logcat

# Wireless ADB
adb pair 192.168.x.x:port      # First time
adb connect 192.168.x.x:port   # Connect
```

### Expo Commands

```bash
# Create new project
npx create-expo-app@latest my-app

# Start dev server (for Expo Go testing)
npx expo start

# Generate native Android project
npx expo prebuild --platform android

# Clean and regenerate
npx expo prebuild --platform android --clean

# Install Expo-compatible packages
npx expo install package-name
```

### Troubleshooting Commands

```bash
# Check Java
java -version
echo $JAVA_HOME

# Check Android SDK
echo $ANDROID_HOME
ls $ANDROID_HOME

# Check ADB
adb devices
which adb

# Kill Gradle daemons
./android/gradlew --stop
pkill -f gradle

# Clear Gradle cache
rm -rf android/.gradle
rm -rf ~/.gradle/caches

# Clear everything and rebuild
rm -rf android
rm -rf node_modules
pnpm install
npx expo prebuild --platform android --clean
```

---

## 5. New Project Checklist

### For every new Expo project, run these:

```bash
# 1. Create project
npx create-expo-app@latest my-app
cd my-app

# 2. Install dependencies
pnpm install  # or npm install

# 3. Generate Android project
npx expo prebuild --platform android

# 4. Fix Gradle version (if needed)
sed -i '' 's/gradle-9\.[0-9.]*-bin.zip/gradle-8.13-bin.zip/' \
  android/gradle/wrapper/gradle-wrapper.properties

# 5. Patch React Native gradle plugin (foojay + ktfmt)
SETTINGS_FILE=$(find node_modules -path "*@react-native/gradle-plugin/settings.gradle.kts" -type f | head -1)
cat > "$SETTINGS_FILE" << 'EOF'
pluginManagement {
    repositories {
        mavenCentral()
        google()
        gradlePluginPortal()
    }
}
plugins { }
include(":react-native-gradle-plugin", ":settings-plugin", ":shared", ":shared-testutil")
rootProject.name = "gradle-plugin-root"
EOF

BUILD_FILE=$(find node_modules -path "*@react-native/gradle-plugin/build.gradle.kts" -type f | head -1)
cat > "$BUILD_FILE" << 'EOF'
plugins { alias(libs.plugins.kotlin.jvm).apply(false) }
tasks.register("build") { dependsOn(":react-native-gradle-plugin:build", ":settings-plugin:build", ":shared-testutil:build", ":shared:build") }
tasks.register("clean") { dependsOn(":react-native-gradle-plugin:clean", ":settings-plugin:clean", ":shared-testutil:clean", ":shared:clean") }
EOF

for FILE in $(grep -r "ktfmt" node_modules/.pnpm/@react-native+gradle-plugin@*/ --include="*.kts" -l 2>/dev/null); do
    sed -i '' '/ktfmt/d' "$FILE"
    sed -i '' '/com\.ncorti/d' "$FILE"
done

# 6. Set SDK location
echo "sdk.dir=$HOME/Library/Android/sdk" > android/local.properties

# 7. Build release APK
JAVA_HOME=$(/usr/libexec/java_home -v 17)
CACERTS="$JAVA_HOME/lib/security/cacerts"

cd android
JAVA_TOOL_OPTIONS="-Djavax.net.ssl.trustStore=$CACERTS -Djavax.net.ssl.trustStorePassword=changeit" \
./gradlew assembleRelease
cd ..

# 8. Install on phone
adb install android/app/build/outputs/apk/release/app-release.apk
```

---

## 6. Key Concepts Learned

### Expo Ecosystem

```
Expo = Framework on top of React Native
     = Makes mobile development easier
     = Write JavaScript → Get Android + iOS apps

Expo Go = Phone app for testing (no build needed)
          Scan QR code → app runs on phone instantly

EAS = Expo Application Services (cloud builds)
    = Optional, paid tiers exist
    = We don't use it — we build locally
```

### Android Build Process

```
Your JavaScript Code
       ↓
React Native (bridge to native)
       ↓
Gradle (build tool, like Make/Maven)
       ↓
Android SDK (compile + package)
       ↓
APK file (Android Package)
       ↓
adb install → Phone
```

### Debug vs Release APK

```
Debug APK:
  - For development only
  - JavaScript loaded from computer (Metro server)
  - Larger size, slower
  - Has debug tools enabled

Release APK:
  - For distribution
  - JavaScript bundled inside
  - Smaller, faster, optimized
  - What users/testers get
```

### Homebrew: Formula vs Cask

```
brew install <name>         = Formula (CLI tools, libraries)
brew install --cask <name>  = Cask (GUI apps, large packages)

Examples:
  Formula: node, git, openjdk@17
  Cask: android-commandlinetools, visual-studio-code
```

### Android SDK Components

```
platform-tools    = adb (bridge between computer and phone)
platforms;35      = Android API definitions (what Android can do)
build-tools;35    = Tools that create APK (aapt2, d8, apksigner)
NDK               = For C/C++ native code (auto-installed by Gradle)
CMake             = Build system for native code (auto-installed)
```

### Corporate Network SSL

```
Normal:    Computer ←→ Internet (trusted certificates)
Corporate: Computer ←→ Proxy ←→ Internet (proxy's certificates)

Java has its own trust store (cacerts) separate from macOS.
Must import corporate proxy certificates into Java's cacerts.
This is a ONE-TIME fix per Java installation.
```

---

## Environment Variables (in ~/.zshrc)

```bash
# Java
export PATH="/opt/homebrew/opt/openjdk@17/bin:$PATH"
export JAVA_HOME=/opt/homebrew/opt/openjdk@17/libexec/openjdk.jdk/Contents/Home

# Android SDK
export ANDROID_HOME=$HOME/Library/Android/sdk
export PATH=$PATH:$ANDROID_HOME/platform-tools
export PATH=$PATH:$ANDROID_HOME/cmdline-tools/latest/bin
```

---

## File Locations

```
Java:        /opt/homebrew/Cellar/openjdk@17/
Java cacerts:/opt/homebrew/Cellar/openjdk@17/17.0.16/libexec/openjdk.jdk/Contents/Home/lib/security/cacerts
Android SDK: ~/Library/Android/sdk/
Gradle cache:~/.gradle/
Project:     ~/Projects/expo_test/music/
APK (debug): android/app/build/outputs/apk/debug/app-debug.apk
APK (release):android/app/build/outputs/apk/release/app-release.apk
```

---

## Total Disk Usage

```
Java JDK 17:           ~320 MB
Android SDK:           ~400 MB (grows as Gradle auto-installs NDK, CMake)
Node modules (per project): ~300-500 MB
Gradle cache:          ~500 MB
Total:                 ~1.5-2 GB
```

---

*Last updated: March 2026*
*Machine: MacBook Apple Silicon, macOS Sequoia*
*Expo SDK: 55, React Native: 0.83.2, Gradle: 8.13, JDK: 17.0.16*


# 📚 Learnings & Findings — Update (UnlockTracker App)

> **Date:** March 2026
> **App:** UnlockTracker
> **Added to:** Existing Learnings.md & AGENTS.md

---

## New Issues Discovered & Solutions

### Issue 12: Expo SDK 55 — MainApplication.kt Format Changed

**Old format (pre SDK 55):**
```kotlin
override fun getPackages(): List<ReactPackage> =
    PackageList(this).packages.apply {
```

**New format (SDK 55):**
```kotlin
override val reactHost: ReactHost by lazy {
    ExpoReactHostFactory.getDefaultReactHost(
      context = applicationContext,
      packageList = PackageList(this).packages.apply {
          // Packages that cannot be autolinked yet can be added manually here
      }
    )
}
```

**Fix:** When patching MainApplication.kt to add custom native packages:
```javascript
// In config plugin — match the COMMENT, not the method signature
mainApp = mainApp.replace(
    "// Packages that cannot be autolinked yet can be added manually here, for example:",
    "// Packages that cannot be autolinked yet can be added manually here, for example:\n          add(MyPackage())"
);

// Import — add after ExpoReactHostFactory import
mainApp = mainApp.replace(
    "import expo.modules.ExpoReactHostFactory",
    "import expo.modules.ExpoReactHostFactory\nimport com.myapp.package.MyPackage"
);
```

**Key Learning:** Always `cat` the generated file FIRST before writing patching logic. Expo changes file formats between SDK versions.

---

### Issue 13: Expo SDK 55 — MainActivity.kt Already Has onCreate + Imports

**Problem:** Expo generates `MainActivity.kt` that already has:
- `import android.os.Build`
- `import android.os.Bundle`
- `override fun onCreate(savedInstanceState: Bundle?)`

Our config plugin added DUPLICATE imports and a SECOND `onCreate`, causing:
```
Conflicting import: imported name 'Build' is ambiguous
Conflicting overloads: fun onCreate(savedInstanceState: Bundle?)
```

**Fix:** NEVER add a new `onCreate`. Instead, inject code INTO the existing one:
```kotlin
override fun onCreate(savedInstanceState: Bundle?) {
    setTheme(R.style.AppTheme)
    super.onCreate(null)

    // ADD YOUR CODE HERE — after super.onCreate
    val serviceIntent = Intent(this, UnlockService::class.java)
    if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.O) {
        startForegroundService(serviceIntent)
    } else {
        startService(serviceIntent)
    }
}
```

**Best approach:** Instead of regex patching, **rewrite the entire file** in the config plugin. It's safer than trying to inject into an existing method.

**Key Learning:**
- Always `cat` the generated `MainActivity.kt` before patching
- Check for existing imports before adding new ones
- Check for existing methods before adding new ones
- Prefer full file rewrite over surgical sed/regex patches

---

### Issue 14: ACTION_USER_PRESENT Unreliable on Modern Android

**Problem:** `Intent.ACTION_USER_PRESENT` does NOT fire on many Android devices (especially Android 13+). Only `ACTION_SCREEN_OFF` was being detected.

**Logs showed:**
```
SCREEN_OFF detected  ← fires every time
(nothing for unlock) ← USER_PRESENT never fires
```

**Fix:** Listen for `ACTION_SCREEN_ON` as the PRIMARY unlock trigger:
```kotlin
val filter = IntentFilter().apply {
    addAction(Intent.ACTION_SCREEN_ON)      // PRIMARY — always fires
    addAction(Intent.ACTION_SCREEN_OFF)     // Lock detection
    addAction(Intent.ACTION_USER_PRESENT)   // BACKUP — sometimes fires
}
```

**Dedup logic** (prevent double-counting when both SCREEN_ON and USER_PRESENT fire):
```kotlin
Intent.ACTION_USER_PRESENT -> {
    val last = db.getLastUnlock()
    val now = System.currentTimeMillis()
    if (last == null || last.lockTime > 0 || (now - last.unlockTime) > 3000) {
        db.recordUnlock(now)  // Only record if no unlock in last 3 seconds
    }
}
```

**Key Learning:**
- `ACTION_SCREEN_ON` = reliable, fires on ALL devices
- `ACTION_USER_PRESENT` = unreliable, device-dependent
- Use SCREEN_ON as primary, USER_PRESENT as backup
- Add dedup logic (3-second window) to prevent double-counting

---

### Issue 15: BroadcastReceiver Flag — RECEIVER_NOT_EXPORTED Blocks System Broadcasts

**Problem:** Using `Context.RECEIVER_NOT_EXPORTED` on Android 13+ prevents receiving system broadcasts like `SCREEN_ON`, `SCREEN_OFF`, `USER_PRESENT`.

**Fix:** Use `RECEIVER_EXPORTED` for system broadcasts:
```kotlin
if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.TIRAMISU) {
    registerReceiver(screenReceiver, filter, Context.RECEIVER_EXPORTED)
} else {
    registerReceiver(screenReceiver, filter)
}
```

**Key Learning:**
- `RECEIVER_NOT_EXPORTED` = only receives broadcasts from YOUR app
- `RECEIVER_EXPORTED` = receives broadcasts from system and other apps
- System broadcasts (SCREEN_ON, SCREEN_OFF, BOOT_COMPLETED) REQUIRE `RECEIVER_EXPORTED`

---

### Issue 16: Android 13+ Notification Permission Must Be Explicitly Requested

**Problem:** App had `POST_NOTIFICATIONS` in AndroidManifest but notification never appeared. No permission popup shown.

**Fix:** Must request at runtime in JavaScript:
```javascript
import { PermissionsAndroid, Platform } from "react-native";

if (Platform.OS === "android" && Platform.Version >= 33) {
    await PermissionsAndroid.request(
        PermissionsAndroid.PERMISSIONS.POST_NOTIFICATIONS,
        {
            title: "Notification Permission",
            message: "App needs notifications to show stats.",
            buttonPositive: "Allow",
        }
    );
}
```

**Key Learning:**
- Android 13 (API 33)+ requires RUNTIME permission request for notifications
- Just having it in AndroidManifest is NOT enough
- Must use `PermissionsAndroid.request()` in React Native
- Without this, foreground service notification is silently hidden

---

### Issue 17: Android Kills Background Service — Battery Optimization

**Problem:** Service gets killed after a few minutes when app is swiped away from recents.

**Fix (3 layers of protection):**

**Layer 1:** Request battery optimization exemption:
```kotlin
@ReactMethod
fun requestBatteryOptimization(promise: Promise) {
    val pm = reactApplicationContext.getSystemService(Context.POWER_SERVICE) as PowerManager
    if (!pm.isIgnoringBatteryOptimizations(reactApplicationContext.packageName)) {
        val intent = Intent(Settings.ACTION_REQUEST_IGNORE_BATTERY_OPTIMIZATIONS).apply {
            data = Uri.parse("package:${reactApplicationContext.packageName}")
            addFlags(Intent.FLAG_ACTIVITY_NEW_TASK)
        }
        reactApplicationContext.startActivity(intent)
    }
    promise.resolve(true)
}
```

**Layer 2:** Restart service in `onDestroy` and `onTaskRemoved`:
```kotlin
override fun onDestroy() {
    super.onDestroy()
    // Restart self
    val intent = Intent(applicationContext, UnlockService::class.java)
    applicationContext.startForegroundService(intent)
}

override fun onTaskRemoved(rootIntent: Intent?) {
    // Restart self when swiped from recents
    val intent = Intent(applicationContext, UnlockService::class.java)
    applicationContext.startForegroundService(intent)
    super.onTaskRemoved(rootIntent)
}
```

**Layer 3:** `START_STICKY` return value:
```kotlin
override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
    return START_STICKY  // Android will restart service if killed
}
```

**Key Learning:**
- Android aggressively kills background services to save battery
- Must request battery optimization exemption
- Must implement self-restart in onDestroy + onTaskRemoved
- START_STICKY tells Android to restart the service
- BootReceiver handles restart after phone reboot

---

### Issue 18: Kotlin R Class — Unresolved Reference in Sub-packages

**Problem:** Using `R.drawable.ic_lock_notification` in a Kotlin file under a sub-package (`com.teja.unlocktracker.unlock`) fails with:
```
Unresolved reference 'R'
```

**Fix:** Use fully qualified R class:
```kotlin
.setSmallIcon(com.teja.unlocktracker.R.drawable.ic_lock_notification)
```

**Or** add explicit import:
```kotlin
import com.teja.unlocktracker.R
```

**Key Learning:**
- Kotlin files in sub-packages (`unlock/`) don't auto-resolve the app's `R` class
- Always use full path `com.package.name.R.drawable.xxx` or add explicit import
- This is different from files in the root package which auto-resolve `R`

---

### Issue 19: Android Adaptive Icon Setup

**Required files for a custom app launcher icon:**

```
android/app/src/main/res/
├── drawable/
│   ├── ic_launcher_foreground.xml    ← Vector icon (108x108dp viewport)
│   └── ic_lock_notification.xml      ← Notification icon (24x24dp, white only)
├── mipmap-anydpi-v26/
│   ├── ic_launcher.xml               ← Adaptive icon definition
│   └── ic_launcher_round.xml         ← Round variant
└── values/
    └── colors.xml                    ← Background color
```

**Adaptive icon XML:**
```xml
<adaptive-icon xmlns:android="http://schemas.android.com/apk/res/android">
    <background android:drawable="@color/ic_launcher_background"/>
    <foreground android:drawable="@drawable/ic_launcher_foreground"/>
</adaptive-icon>
```

**Notification icon rules:**
- Must be **white on transparent** background
- Android tints it automatically
- Use 24dp viewport
- No colors other than white

**Launcher foreground icon rules:**
- Must be **108dp x 108dp** viewport
- Safe zone is inner **72dp** (centered)
- Keep icon within center 66% area
- Can use any colors

**Key Learning:**
- Notification icons and launcher icons are DIFFERENT files
- Notification icon = white silhouette only
- Launcher icon = adaptive icon with foreground + background layers
- Must create `mipmap-anydpi-v26/` directory for adaptive icons

---

## Updated Config Plugin Template (for future apps)

When writing Expo config plugins that patch native files:

```
1. ALWAYS cat the generated file first before writing patch logic
2. NEVER assume method signatures — they change between SDK versions
3. Prefer FULL FILE REWRITE over surgical sed/regex patches
4. For MainActivity.kt — inject into existing onCreate, don't add new one
5. For MainApplication.kt — find the comment line, inject after it
6. For imports — check if already present before adding
7. For R class — use fully qualified name in sub-packages
8. For BroadcastReceivers — use RECEIVER_EXPORTED for system broadcasts
9. For notifications — request POST_NOTIFICATIONS at runtime on Android 13+
10. For background services — request battery optimization exemption
```

---

## Updated Troubleshooting Table

| Error | Fix |
|-------|-----|
| `Conflicting import: 'Build' is ambiguous` | Duplicate imports in MainActivity.kt — rewrite the whole file |
| `Conflicting overloads: fun onCreate` | Two onCreate methods — merge into one |
| `Unresolved reference 'R'` | Add `import com.package.R` or use fully qualified path |
| `ACTION_USER_PRESENT not firing` | Use `ACTION_SCREEN_ON` instead (reliable on all devices) |
| `Notification not showing` | Request `POST_NOTIFICATIONS` permission at runtime (Android 13+) |
| `Service killed after swipe` | Add battery optimization exemption + onTaskRemoved restart |
| `RECEIVER_NOT_EXPORTED blocks system broadcasts` | Use `RECEIVER_EXPORTED` for SCREEN_ON/OFF |

---

*Added: March 2026*
*App: UnlockTracker*
*Expo SDK: 55, React Native: 0.83.2*


# 🔓 UnlockTracker

**Ever feel anxious about how much you're on your phone?**
**Stop guessing. Start knowing.**

---

### 📱 What is it?

UnlockTracker is a **silent, passive phone usage tracker** that runs in the background — no need to open the app. It answers the questions that keep bugging you:

> *"How many times did I pick up my phone today?"*
> *"When was my last unlock and how long was I on it?"*
> *"Am I really on my phone THAT much?"*

---

### ✨ Key Features

🔔 **Persistent Notification** — Glance at your notification shade anytime:
> `Last unlock: 2:30 PM (45m ago) · Screen time: 10m`

🤖 **Fully Automatic** — No manual logging. No buttons to press. It tracks every unlock & lock silently in the background.

📊 **Today's Timeline** — See every single phone pickup, when it happened, and how long each session lasted.

📅 **7-Day History** — Daily unlock counts + total screen time. Spot your patterns. Are weekends worse? Is it getting better?

🌙 **Dark Mode** — Easy on the eyes, especially at 2 AM when you're checking your phone *again*.

🔋 **Lightweight** — No battery drain. No internet needed. All data stays on YOUR phone.

🔄 **Survives Reboots** — Starts automatically. Set it and forget it.

---

### 🧠 Why I Built This

We all have that **low-key anxiety** — *"Why am I always on my phone?"* You unlock it without thinking. 5 minutes turns into 30. You put it down, then pick it up again 3 minutes later.

This app doesn't judge. It just **shows you the numbers**. And sometimes, just seeing **"67 unlocks today"** is the wake-up call you need. 🪞

---

> *Track less. Live more.* 🌿



Currently the unclock tracker is tracking every unlock and and showing me active session, which is bit confusing to infer.
I want to change the purpose of this app.
1. Fundamental goal is to track the focus time, focus is defined when the phone is not touched more than 10min.
2. The app should show the focus timeonly, it should also the graphs 24 hour window focus and non focus time.
3. last one week track should be saved
4. Just like how we have a step tracker in phone, it should have the same feel and vibe
