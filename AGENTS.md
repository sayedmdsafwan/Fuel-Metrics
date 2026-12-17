# AGENTS.md — Fuel Metrics

> **Repository:** `https://github.com/sayedmdsafwan/Fuel-Metrics`  
> **Live PWA:** `https://sayedmdsafwan.github.io/Fuel-Metrics/` (GitHub Pages from `main` branch `/docs`)  
> **Safwan Apps Hub:** `https://sayedmdsafwan.github.io/`  
> **Owner:** Md. Safwan (`@sayedmdsafwan`)

---

## 1. Architecture & Core Invariants

Fuel Metrics is a **100% offline, zero-permission** hybrid Android app + installable Cross-Platform PWA (Android Chrome & iOS Safari).

- **Android Shell:** Java 17, single `ComponentActivity` (`MainActivity.java`) hosting a hardened `WebView`. `minSdk 24`, `compileSdk 37`, `targetSdk 37`.
- **Web Frontend:** Pure HTML5/CSS3/Vanilla JS (`app/src/main/assets/`) with bundled Manrope font and plain Canvas 2D charts. Zero frameworks, zero CDNs, zero build step.
- **Persistence:** `localStorage` key `fuel_log_state`.
- **Zero-Permission SAF Bridge:** CSV export uses `window.AndroidBridge.saveCsv(name, csv)` → Android `CreateDocument("text/csv")` written on a background thread (`"wt"` with `"w"` fallback) and queued via `pendingJs` until `onPageFinished` so exports survive process death. In browsers/iOS & iPadOS PWA, falls back to Share Sheet / file download.
- **Efficiency Math Invariant (`computeDerived`):**
  - Entries are sorted by odometer (tie-broken by date).
  - Efficiency only counts for a **full tank** following another **full tank** with no `missedPrevious` break in between (including same-odometer top-ups following a partial fill).
  - Partial fills in between are accumulated into `volumeSinceFull` so aggregate and `monthly-avg` averages (`sum(distanceSinceFull) / sum(volumeSinceFull)` and `sum(totalCost) / sum(distanceSinceLast)` excluding `missedPrevious`) stay mathematically honest.
- **PWA Install Pill Invariant:** Shown **only on mobile** (Android Chrome 1-tap `beforeinstallprompt` / iOS Safari *Share → Add to Home Screen*), never on desktop, never in standalone/installed mode, dismissible per session via `×`.

---

## 2. File Map & Mirroring Contract

| Path | Role |
| :--- | :--- |
| `app/src/main/java/com/safwan/fuelmetrics/MainActivity.java` | Edge-to-Edge WebView host, SAF CSV bridge, renderer recovery, back navigation |
| `app/src/main/assets/index.html` | APK web UI markup |
| `app/src/main/assets/app.js` | Core model, `computeDerived`, Fuelio CSV parser/exporter, Canvas charts, UI |
| `app/src/main/assets/style.css` | Design tokens & responsive styles |
| `docs/` | **Mirrored GitHub Pages PWA** (`index.html`, `app.js`, `style.css`, `sw.js`, `manifest.webmanifest`, `icons/`, `fonts/`) |
| `app/build.gradle` | SDK levels, versionCode/versionName, release signing loader |

**Mandatory Mirroring Rule:**
- Whenever you update UI or logic in `app/src/main/assets/`, mirror the exact change into `docs/` (preserving the PWA manifest, service worker registration, and mobile install pill in `docs/index.html`).
- Whenever any file in `docs/` changes, **bump `CACHE_NAME`** in `docs/sw.js`.

---

## 3. Universal Release Signing (`SafwanApps`)

**NEVER generate a new keystore.** All Safwan Android apps share the single `SafwanApps` release keystore so Play Protect / Play Store identity remains unified:

- **Alias:** `safwanapps`
- **Owner DN:** `CN=Md. Safwan, OU=Mobile, O=SafwanApps, L=Dhaka, ST=Dhaka, C=BD`
- **SHA-256 (Colon):** `48:D4:5C:C0:30:BC:54:83:F2:E1:08:C6:C1:C6:42:8D:2B:CE:56:AF:E3:63:4A:86:3D:6C:C1:92:3E:7F:64:E2`
- **SHA-256 (Hex):** `48d45cc030bc5483f2e108c6c1c6428d2bce56afe3634a863d6cc1923e7f64e2`
- **Local Path (sibling parent folder):** `..\release.keystore` (referenced by git-ignored `keystore.properties`).
- **Recovery:** If missing on a new machine, download from Google Drive (`sayedmdsafwan@gmail.com`) folder `SafwanApps-Keystore-Backup` (`release.keystore` + `KEYSTORE_BACKUP_INFO.txt`) and verify SHA-256 before building.
- **Security:** NEVER commit `release.keystore`, `*.jks`, `keystore.properties`, or `local.properties`.

---

## 4. Build, Verification & Release Checklist

> **JDK Note:** If system `JAVA_HOME` points to JDK 25+, set `JAVA_HOME` to Android Studio's embedded JBR (JDK 17/21) before running Gradle.

```powershell
# 1. JS syntax check (both APK asset & PWA mirror)
node --check app/src/main/assets/app.js
node --check docs/app.js
node --check docs/sw.js

# 2. Clean release build
.\gradlew.bat clean assembleRelease

# 3. Verify APK signature (must match SafwanApps SHA-256 above)
apksigner verify --print-certs app/build/outputs/apk/release/app-release.apk

# 4. Verify GitHub Pages deployment after pushing `main`
gh api repos/sayedmdsafwan/Fuel-Metrics/pages --jq "{status, html_url}"
```

**Release & Hub Sync Rules:**
1. Bump `versionCode` (+1) and `versionName` incrementally in `app/build.gradle` only when shipping an APK release.
2. Upload signed APK to GitHub Releases as `FuelMetrics-release.apk` (preserves `/releases/latest/download/FuelMetrics-release.apk`).
3. Update `sayedmdsafwan.github.io` (`app.js` fallback version/URL if changed) and visually verify the live PWA & Hub after push.
