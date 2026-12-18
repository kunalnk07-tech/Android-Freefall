# Freefall for Android (`freefall-android`)

A fully standalone native Android port of [`walidboulanouar/freefall`](https://github.com/walidboulanouar/freefall) built in **Kotlin + Jetpack Compose (Material 3 Dark-First)** — **no PC, no ADB, and no Termux required**.

---

## Option A: Zero-Setup Cloud APK Build (GitHub Actions)

You do not need Android Studio installed to get an installable APK:

1. Push the `freefall-android/` folder to a new GitHub repository (private or public).
2. Open the **Actions** tab on GitHub → select **Build Freefall Android APK** → click **Run workflow** (it also runs automatically on every push to `main`).
3. Wait ~2–3 minutes for `gradle testDebugUnitTest assembleDebug` to finish.
4. Download **`freefall-android-debug-apk`** from the workflow run's **Artifacts** section and unzip `app-debug.apk`.
5. Transfer `app-debug.apk` to your Android phone and tap it to install.

---

## Option B: Build Locally (Android Studio or CLI)

**Requirements:** JDK 17, Android SDK (API 35), Gradle 8.10.2 (or Android Studio Ladybug / Meerkat+).

```bash
cd freefall-android
gradle testDebugUnitTest
gradle assembleDebug
```

The installable APK is generated at:
`app/build/outputs/apk/debug/app-debug.apk`

---

## First-Time Android Setup & Android 13+ Restricted Settings

When sideloading an APK outside the Play Store, Android 13+ blocks Accessibility Services by default until you unlock restricted settings once:

1. Open **Freefall** → go to the **Setup** tab.
2. Tap **Open Freefall App Info** inside the amber Android 13+ tip banner.
3. Tap the **⋮** menu in the top-right corner of App Info → tap **Allow restricted settings** → confirm with fingerprint/PIN.
4. Return to Freefall **Setup** and complete the 5 checklist cards:
   - **Accessibility Service** → enable **Freefall Screen Agent**
   - **Display Over Other Apps** → allow **Freefall** (powers *The Drop* floating companion)
   - **Screen Capture** → approve the Android `MediaProjection` prompt
   - **Microphone & Notifications** → grant voice capture and the persistent Emergency Stop notification
   - **Battery Optimization Exemption** → keep the overlay and capture stream alive

---

## Try the Zero-Key Offline Demo (`fake:demo`)

Before entering any API keys:
1. Open the **Control** tab and tap **Run Offline Demo (`fake:demo`)**.
2. *The Drop* launches on screen, transitions through **Thinking → Working → Done**, previews target coordinates in **Dry-Run** mode (zero touches posted), and records per-step latency in the live **Action & Telemetry Log**.

---

## Plugging In Your Own Models (Gemini, OpenAI, Anthropic, OpenRouter)

1. Open the **Models** tab.
2. Choose your **Planner Model** vendor (e.g., **Google Gemini** `gemini-2.5-flash`, **OpenAI** `gpt-4.1-mini`, **Anthropic** `claude-3-5-haiku-latest`, **OpenRouter**, or any **Custom OpenAI-compatible** endpoint).
3. Optionally configure a separate lightweight **Fast Decision Model** (e.g., `gemini-2.0-flash-lite` or `gpt-4.1-nano`) for low-latency safety/step checks, or leave it on **Offline (`local`)** for instant zero-cost heuristic checks.
4. Paste your API key (encrypted at rest via Android Keystore `AES256-GCM`) and tap **Save Configuration**.
5. Tap **Run Doctor Ping** to verify credentials and measure round-trip latency in milliseconds.

---

## Safety & Emergency Kill Switch

- **Excluded Apps (Vault tab):** Google Pay, PhonePe, Paytm, BHIM, and Play Store are excluded by default — screen capture and execution automatically pause whenever an excluded app is in the foreground.
- **Deterministic Safety Gate:** High-risk actions (UPI/banking, deleting data, uninstalling apps, security/accessibility settings, sending messages, passwords/OTPs) trigger *The Drop*'s solid-amber **Safety Confirmation Card** (`Approve` / `Cancel & Stop`) even if a model reports low risk.
- **Instant Kill Switch:** Tap *The Drop* while it is thinking/working — or tap **Emergency Stop** in the persistent notification — to abort immediately.
