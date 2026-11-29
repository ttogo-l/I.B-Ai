PHINEHAS AI TRADER v2 — ANDROID-READY PAPER-TRADING PROJECT

WHAT IS INCLUDED
1. Responsive mobile dashboard and installable PWA shell.
2. Transparent rules-based educational analysis (SMA 5 vs SMA 12 + momentum).
3. Daily ECB reference-rate retrieval via Frankfurter API. This is NOT live forex data.
   Simulated five-second price ticks are generated locally around the reference anchor.
4. Automatic simulated decisions only, with virtual positions.
5. Risk controls: 1% planned equity risk per position, 3% starting-balance daily stop,
   maximum two concurrent positions, simulated stop-loss and take-profit.
6. Node test suite for core safety/design invariants.

IMPORTANT LIMITS
- This is an educational simulator for practice, not a financial product.
- It has no broker credentials, live order endpoint, deposits, withdrawals or real funds.
- The analysis engine is rules-based, not a trained AI model, and does not predict prices.
- ECB reference rates are daily reference rates, not executable/intraday quotes.
- The displayed short-interval movement is synthetic. Never use it to decide real trades.

RUN LOCALLY
- Open www/index.html in a modern browser. For PWA installation, host the www folder on
  an HTTPS static host, open it in Chrome on Android, then use browser menu > Install app
  or Add to Home screen.
- Run tests with Node.js: npm test.

ANDROID APK BUILD
This package contains the Capacitor Android wrapper configuration, but an APK has NOT
been compiled here. Compiling requires Android Studio/Android SDK + Gradle build tools.
On a computer with Android Studio installed:
  1. npm install
  2. npx cap add android
  3. npx cap sync android
  4. npx cap open android
  5. In Android Studio: Build > Build Bundle(s) / APK(s) > Build APK(s)
A debug APK is then generated under android/app/build/outputs/apk/debug/.
For a release APK, configure a signing key in Android Studio. Do not share signing keys.

DATA SOURCE
Frankfurter API (daily ECB reference data): https://frankfurter.dev/


BUILD THE APK WITHOUT A LOCAL COMPUTER (GitHub Actions)
This project includes .github/workflows/android-apk.yml so GitHub's cloud runner can
compile a debug APK. I cannot trigger that build from this chat because it requires
access to your GitHub account/repository.

Phone-friendly steps:
1. Sign in to GitHub in your phone browser and create a NEW public or private repository.
2. Upload the contents of this ZIP into the repository (keep the .github folder and its
   workflow file; GitHub's web upload interface may hide dot-folders, so enable desktop
   site if necessary).
3. Open the repository's Actions tab and enable Actions if prompted.
4. Select "Build Android APK" and tap "Run workflow" (or push to main).
5. Wait for the workflow to finish successfully.
6. Open that workflow run, scroll to Artifacts, and download
   "Phinehas-AI-Trader-debug-APK". Extract the artifact ZIP to get app-debug.apk.
7. On Android, open the APK and follow Android's install prompts. Only install APKs
   you built from source you trust.

This produces a DEBUG APK for testing, not a Play Store release. It is not signed with
your personal release key. Android may ask you to allow installation from the browser
or file manager used to open it.
