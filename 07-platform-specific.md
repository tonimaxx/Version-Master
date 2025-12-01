# Platform-Specific Versioning

## Overview

Different platforms have evolved their own versioning conventions. Understanding these platform-specific patterns is essential when developing for mobile, desktop, web, and operating systems.

---

## iOS / iPadOS / watchOS / tvOS

### Version Components

Apple platforms use two distinct version identifiers:

```
┌────────────────────────────────────────────────────────────────┐
│  CFBundleShortVersionString    │  "Marketing Version"          │
│  (Version)                     │  Shown to users in App Store  │
│  Format: MAJOR.MINOR.PATCH     │  Example: 2.5.1               │
├────────────────────────────────────────────────────────────────┤
│  CFBundleVersion               │  "Build Number"               │
│  (Build)                       │  Internal tracking            │
│  Format: Any string (usually   │  Example: 156, 2.5.1.156      │
│  incrementing number)          │  or 20240115.1                │
└────────────────────────────────────────────────────────────────┘
```

### Info.plist

```xml
<key>CFBundleShortVersionString</key>
<string>2.5.1</string>

<key>CFBundleVersion</key>
<string>156</string>
```

### App Store Rules

- **Version** must increase for each App Store release
- **Build** must increase for each upload (including TestFlight)
- Format: `MAJOR.MINOR.PATCH` (PATCH optional)
- Each component: 0-99 recommended (system supports up to 2^16)

### Version Comparison

```swift
// iOS compares versions numerically per component
"1.9" < "1.10"    // Correct: 9 < 10
"1.9" < "1.10.0"  // Correct: components compared left-to-right
```

### TestFlight Versioning

```
Version 2.0.0, Build 100    TestFlight build 1
Version 2.0.0, Build 101    TestFlight build 2 (same version)
Version 2.0.0, Build 102    App Store release
Version 2.0.1, Build 103    Next version starts
```

### Xcode Version Bumping

```bash
# Using agvtool (built into Xcode)
agvtool new-marketing-version 2.5.1
agvtool new-version -all 156

# Or using PlistBuddy
/usr/libexec/PlistBuddy -c "Set :CFBundleShortVersionString 2.5.1" Info.plist
```

---

## Android

### Version Components

```
┌────────────────────────────────────────────────────────────────┐
│  versionCode                   │  Integer (must always         │
│  (Internal)                    │  increase for updates)        │
│                                │  Example: 156                 │
├────────────────────────────────────────────────────────────────┤
│  versionName                   │  String shown to users        │
│  (Display)                     │  Any format                   │
│                                │  Example: "2.5.1"             │
└────────────────────────────────────────────────────────────────┘
```

### build.gradle

```groovy
android {
    defaultConfig {
        versionCode 156
        versionName "2.5.1"
    }
}
```

### build.gradle.kts (Kotlin DSL)

```kotlin
android {
    defaultConfig {
        versionCode = 156
        versionName = "2.5.1"
    }
}
```

### Play Store Rules

- **versionCode** must strictly increase for each upload
- **versionCode** is an integer (max: 2,100,000,000)
- **versionName** can be any string
- Different tracks can have different versionCodes

### versionCode Strategies

**Simple increment:**
```
1, 2, 3, 4, 5...
```

**Date-based:**
```
20240115  (YYYYMMDD)
2024011501 (YYYYMMDDNN for multiple per day)
```

**Structured:**
```
Major * 10000 + Minor * 100 + Patch
2.5.1 → 20501
```

**Multi-APK (per architecture):**
```
ARM64: 2000000 + versionCode
x86:   1000000 + versionCode
```

### API Level vs Android Version

```
┌─────────────┬─────────────┬──────────────────┐
│ Android Ver │ API Level   │ Code Name        │
├─────────────┼─────────────┼──────────────────┤
│ Android 15  │ 35          │ Vanilla Ice Cream│
│ Android 14  │ 34          │ Upside Down Cake │
│ Android 13  │ 33          │ Tiramisu         │
│ Android 12  │ 31-32       │ Snow Cone        │
│ Android 11  │ 30          │ Red Velvet Cake  │
│ Android 10  │ 29          │ Quince Tart      │
└─────────────┴─────────────┴──────────────────┘
```

---

## macOS

### Version Components

```
┌────────────────────────────────────────────────────────────────┐
│  Marketing Name    │  Sequoia, Sonoma, Ventura, etc.           │
├────────────────────────────────────────────────────────────────┤
│  Version Number    │  15.2, 14.5, 13.6.1                       │
│  Format:           │  MAJOR.MINOR[.PATCH]                      │
├────────────────────────────────────────────────────────────────┤
│  Build Number      │  24C101, 23F79                            │
│  Format:           │  YYLbbb (Year, Letter, build)             │
└────────────────────────────────────────────────────────────────┘
```

### macOS Version History

```
┌─────────────┬─────────┬─────────────────────┐
│ Name        │ Version │ Release Year        │
├─────────────┼─────────┼─────────────────────┤
│ Sequoia     │ 15.x    │ 2024                │
│ Sonoma      │ 14.x    │ 2023                │
│ Ventura     │ 13.x    │ 2022                │
│ Monterey    │ 12.x    │ 2021                │
│ Big Sur     │ 11.x    │ 2020                │
│ Catalina    │ 10.15   │ 2019                │
│ Mojave      │ 10.14   │ 2018                │
└─────────────┴─────────┴─────────────────────┘
```

### Detecting macOS Version

```swift
import Foundation

let version = ProcessInfo.processInfo.operatingSystemVersion
// version.majorVersion: 15
// version.minorVersion: 2
// version.patchVersion: 0

if #available(macOS 15.0, *) {
    // Sequoia or later
}
```

---

## Windows

### Version Components

```
┌────────────────────────────────────────────────────────────────┐
│  Marketing Name    │  Windows 11, Windows 10                   │
├────────────────────────────────────────────────────────────────┤
│  Version/Build     │  10.0.22631 (major.minor.build)          │
├────────────────────────────────────────────────────────────────┤
│  Feature Update    │  23H2, 24H2 (Year + Half)                │
├────────────────────────────────────────────────────────────────┤
│  OS Build          │  22631.4460                               │
│                    │  (build.revision)                         │
└────────────────────────────────────────────────────────────────┘
```

### Windows 10/11 Version Mapping

```
┌─────────────┬─────────────┬─────────────┬─────────────┐
│ Name        │ Version     │ Build       │ Release     │
├─────────────┼─────────────┼─────────────┼─────────────┤
│ Win 11 24H2 │ 10.0.26100  │ 26100       │ 2024        │
│ Win 11 23H2 │ 10.0.22631  │ 22631       │ 2023        │
│ Win 11 22H2 │ 10.0.22621  │ 22621       │ 2022        │
│ Win 10 22H2 │ 10.0.19045  │ 19045       │ 2022        │
│ Win 10 21H2 │ 10.0.19044  │ 19044       │ 2021        │
└─────────────┴─────────────┴─────────────┴─────────────┘
```

**Note:** Both Windows 10 and 11 report major version 10.0

### .NET Application Versioning

```xml
<!-- In .csproj -->
<PropertyGroup>
    <Version>2.5.1</Version>
    <AssemblyVersion>2.5.1.0</AssemblyVersion>
    <FileVersion>2.5.1.156</FileVersion>
</PropertyGroup>
```

```
Version:          NuGet/SemVer version (2.5.1)
AssemblyVersion:  CLR assembly version (2.5.1.0) - 4 parts
FileVersion:      Windows file properties (2.5.1.156) - 4 parts
```

---

## Linux Distributions

### Distribution Version Types

**Fixed Release (Point Release):**
```
Ubuntu 24.04 LTS
Debian 12 "Bookworm"
Fedora 41
RHEL 9.4
```

**Rolling Release:**
```
Arch Linux      (no version, continuously updated)
openSUSE Tumbleweed
Gentoo
Manjaro (rolling with some delays)
```

### Ubuntu Versioning

```
Format: YY.MM

24.04 LTS  → April 2024, Long Term Support
24.10      → October 2024, interim release

Point releases: 24.04.1, 24.04.2 (hardware enablement)
```

### Debian Versioning

```
Major versions: 10, 11, 12, 13
Code names: Buster, Bullseye, Bookworm, Trixie

Point releases: 12.0, 12.1, 12.2 (security/bug fixes)
```

### Fedora Versioning

```
Sequential numbers: 38, 39, 40, 41
Release cycle: ~6 months
Support: ~13 months per release
```

### Kernel Versioning

```
Format: MAJOR.MINOR[.PATCH][-EXTRAVERSION]

6.1.0        → Major 6, Minor 1, initial release
6.1.52       → Patch 52
6.1.52-1     → Distribution-specific patch

LTS kernels: 5.4, 5.10, 5.15, 6.1, 6.6
(supported for 2-6 years)
```

---

## Web Browsers

### Chrome / Chromium

```
Format: MAJOR.MINOR.BUILD.PATCH

Example: 131.0.6778.87
- MAJOR: 131 (increments ~every 4 weeks)
- MINOR: 0 (always 0, unused)
- BUILD: 6778 (Chromium build)
- PATCH: 87 (patch within build)
```

### Chrome Release Channels

```
┌─────────────┬────────────────────────────────────┐
│ Channel     │ Description                        │
├─────────────┼────────────────────────────────────┤
│ Canary      │ Daily builds, may break            │
│ Dev         │ Weekly builds, unstable            │
│ Beta        │ Monthly, feature complete          │
│ Stable      │ Production ready, 4-week cycle     │
│ Extended    │ Enterprise, 8-week cycle           │
└─────────────┴────────────────────────────────────┘
```

### Firefox

```
Format: MAJOR.MINOR[.PATCH]

Example: 133.0, 133.0.1
- MAJOR: 133 (increments ~every 4 weeks)
- MINOR: 0 (usually 0)
- PATCH: 1 (hotfixes)
```

### Firefox Versions

```
┌─────────────┬────────────────────────────────────┐
│ Edition     │ Description                        │
├─────────────┼────────────────────────────────────┤
│ Nightly     │ Daily builds                       │
│ Beta        │ Pre-release testing                │
│ Release     │ Stable, 4-week cycle               │
│ ESR         │ Extended Support Release (~1 year) │
└─────────────┴────────────────────────────────────┘

ESR versions: 115, 128 (major releases only)
```

### Safari

```
Format: MAJOR.MINOR[.PATCH]

Example: 18.2
Tied to: macOS/iOS version (Safari 18 = macOS 15/iOS 18)
```

### Edge

```
Format: Same as Chrome (Chromium-based)

Example: 131.0.2903.70
Channels: Canary, Dev, Beta, Stable
```

---

## Electron Applications

Electron apps have multiple versions to track:

```
┌────────────────────────────────────────────────────────────────┐
│  App Version       │  Your application version (2.5.1)        │
├────────────────────────────────────────────────────────────────┤
│  Electron Version  │  Electron framework (28.1.0)             │
├────────────────────────────────────────────────────────────────┤
│  Chrome Version    │  Embedded Chromium (120.0.6099.109)      │
├────────────────────────────────────────────────────────────────┤
│  Node Version      │  Embedded Node.js (18.18.2)              │
├────────────────────────────────────────────────────────────────┤
│  V8 Version        │  JavaScript engine (12.0.267.8)          │
└────────────────────────────────────────────────────────────────┘
```

### package.json

```json
{
  "name": "my-electron-app",
  "version": "2.5.1",
  "devDependencies": {
    "electron": "^28.1.0"
  }
}
```

### Checking Versions at Runtime

```javascript
console.log('App:', app.getVersion());           // 2.5.1
console.log('Electron:', process.versions.electron);  // 28.1.0
console.log('Chrome:', process.versions.chrome);      // 120.0.6099.109
console.log('Node:', process.versions.node);          // 18.18.2
```

---

## Game Engines

### Unity

```
Format: YYYY.N.PATCH[f/p]REVISION

2023.2.20f1
├── 2023.2    → Year and major release
├── 20        → Patch number
├── f1        → Final release 1 (p = patch)
```

**Release streams:**
- Tech Stream: 2023.1, 2023.2 (latest features)
- LTS: 2022.3 LTS (stable, 2 years support)

### Unreal Engine

```
Format: MAJOR.MINOR[.PATCH]

5.4.1
├── 5   → Major version (UE5)
├── 4   → Feature release
├── 1   → Hotfix
```

### Godot

```
Format: MAJOR.MINOR[.PATCH][-status]

4.2.1-stable
4.3-beta1
4.3-rc1
```

---

## Database Systems

### PostgreSQL

```
Format: MAJOR.MINOR

16.1
├── 16  → Major version (yearly release)
├── 1   → Minor version (quarterly bugfix)
```

**Note:** PostgreSQL changed versioning in v10 (was 9.6.x → 10.x)

### MySQL

```
Format: MAJOR.MINOR.PATCH

8.0.35
├── 8   → Major (rare changes)
├── 0   → Minor (features)
├── 35  → Patch (bug fixes)
```

### MongoDB

```
Format: MAJOR.MINOR.PATCH

7.0.5
├── 7   → Major version
├── 0   → Minor (0 = stable, odd = dev)
├── 5   → Patch
```

### Redis

```
Format: MAJOR.MINOR.PATCH

7.2.4
Standard SemVer-style
```

---

## Cross-Platform Version Mapping

When your app runs on multiple platforms:

```
┌─────────────┬────────────────┬────────────────┐
│ Platform    │ Version String │ Build Number   │
├─────────────┼────────────────┼────────────────┤
│ iOS         │ 2.5.1          │ 156            │
│ Android     │ "2.5.1"        │ 20501          │
│ Web         │ 2.5.1          │ git SHA        │
│ Desktop     │ 2.5.1          │ 156            │
└─────────────┴────────────────┴────────────────┘
```

### Automated Version Sync

```yaml
# Example: fastlane versioning
lane :bump_version do
  new_version = "2.5.1"
  new_build = 156

  # iOS
  increment_version_number(version_number: new_version)
  increment_build_number(build_number: new_build)

  # Android
  android_set_version_name(version_name: new_version)
  android_set_version_code(version_code: new_build)
end
```

---

## GPT Guidance

When users ask about platform versions:

1. **Identify the platform**: iOS, Android, Windows, etc.
2. **Explain both components**: Marketing version vs build number
3. **Note platform-specific rules**: App Store, Play Store requirements
4. **Provide comparison context**: How versions compare to each other
5. **Suggest tooling**: Fastlane, agvtool, gradle commands

### Common Questions

**Q: "What's the difference between versionCode and versionName on Android?"**
A: `versionCode` is an integer that must always increase for Play Store uploads - it's for the system. `versionName` is a string shown to users - it can be anything. Example: versionCode=156, versionName="2.5.1".

**Q: "Do I need to increment the build number for every TestFlight upload?"**
A: Yes. Each TestFlight/App Store Connect upload requires a unique build number (CFBundleVersion) within the same version. You can have multiple builds of version "2.5.1" (builds 100, 101, 102).

**Q: "What macOS version is Sequoia?"**
A: macOS Sequoia is version 15.x. Apple uses both marketing names (Sequoia) and version numbers (15.2). The naming convention started with 10.0 Cheetah and continued through 10.15 Catalina before jumping to 11.0 Big Sur.

**Q: "Why does Windows 11 report version 10.0?"**
A: Microsoft kept the major version at 10.0 for compatibility. Windows 11 is distinguished by its build number (22000+). Use the build number to detect Windows 11 vs 10.

**Q: "What's the current Chrome version format?"**
A: Chrome uses MAJOR.0.BUILD.PATCH (e.g., 131.0.6778.87). The major version increments every ~4 weeks. The second number is always 0. The build and patch numbers identify the specific release.
