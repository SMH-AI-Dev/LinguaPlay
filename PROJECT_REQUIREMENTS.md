# LinguaPlay — Project Requirements

## Product boundary
- Product name: LinguaPlay.
- Scope: standalone language-learning product. Do not include KlassYar school/classroom management or unrelated school activity catalogs.
- Android application ID: `com.smh.linguaplay`; app name: `LinguaPlay`.
- Stack: React 18, Vite 5, Capacitor 7. Local-first operation; no mandatory account, cloud inference, or API dependency.
- Keep this repository independently buildable and releasable; do not depend on source files from the KlassYar repository.

## Learning content and behavior
- Preserve the 350 language activities/content units and the language-specific activity mechanics.
- Maintain a minimum 400-item content bank for every activity that uses generated question cycles; avoid immediate repeats and ensure cycle coverage.
- Preserve on-device progress and learning state.
- Keep search/filtering, responsive layout, and Persian/English content rendering functional.
- Keep the language catalog audit in CI and treat failures as release blockers.

## Android identity and release
- Keep application ID `com.smh.linguaplay` stable after public release.
- Use a dedicated, long-lived LinguaPlay keystore, different from KlassYar's key and from disposable CI keys.
- Required GitHub Actions secrets: `LINGUAPLAY_ANDROID_KEYSTORE_BASE64`, `LINGUAPLAY_ANDROID_STORE_PASSWORD`, `LINGUAPLAY_ANDROID_KEY_ALIAS`, `LINGUAPLAY_ANDROID_KEY_PASSWORD`.
- Generate/sync the Capacitor Android project in CI, build APK and AAB, and verify both signatures.
- Publish APK/AAB to the matching versioned GitHub Release only when the dedicated production signing secrets are available.
- Keep versionCode monotonic and signing certificate unchanged across public updates.

## Required verification gates
1. Dependency installation succeeds reproducibly (commit a lockfile before switching to `npm ci`).
2. `npm run build` succeeds.
3. `npm run audit:catalog` succeeds.
4. Capacitor Android generation and sync succeed.
5. Debug APK, release APK, and AAB build successfully.
6. APK and AAB signature verification succeeds.
7. Verify application ID, versionName, versionCode, and signing certificate.
8. Upload CI artifacts for inspection; label disposable CI signatures as test-only.
9. Update `TEST_REPORT.md` with exact workflow run, commit, test results, artifact names, and remaining blockers.

## Safety and change discipline
- Never commit JKS/keystore files, Base64 credentials, or passwords.
- Do not use the KlassYar signing identity for LinguaPlay.
- Do not alter the application ID or release key without explicit migration planning.
- Keep all runtime dependencies and build steps inside this repository.
