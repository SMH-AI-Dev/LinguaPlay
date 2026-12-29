# LinguaPlay — Verification Report

## Current verification (2026-12-29)
- Repository: https://github.com/SMH-AI-Dev/LinguaPlay
- Android application ID: `com.smh.linguaplay`.
- CI run: [#52533178143](https://github.com/SMH-AI-Dev/LinguaPlay/actions/runs/52533178143) — **success**.
- Dependency installation, web build, language catalog audit, Capacitor Android preparation, debug APK, disposable-key release APK, and AAB build: passed.
- Disposable APK and AAB signature verification: passed.
- CI artifact: [linguaplay-android-ci-test](https://github.com/SMH-AI-Dev/LinguaPlay/actions/runs/52533178143/artifacts/18149334448).
- Artifact SHA-256: `52506468f2d9fec0485d64aad683640f0c5bb6fb7ca1042d06786b3abd72d1e9`.

## Permanent signing identity — locally validated
- User confirmed the local keystore exists and successfully ran `keytool -list -v` using alias `linguaplay`.
- Entry type: `PrivateKeyEntry`; RSA 4096-bit; certificate validity: 2026-12-02 through 2054-04-19.
- Expected certificate SHA-256 (normalized): `3683415C7B8B511D7B866DC2ED656E7B606803C77B1616A242B76371FC5351E5`.
- This fingerprint is pinned in the production release workflow to prevent publishing with the wrong signing key.
- GitHub Actions secrets have not yet been confirmed configured.

## Production release workflow
- Added [`.github/workflows/release.yml`](https://github.com/SMH-AI-Dev/LinguaPlay/blob/main/.github/workflows/release.yml).
- Trigger: push a tag matching `linguaplay-v*`.
- The workflow restores the dedicated keystore from GitHub Actions Secrets, verifies the alias, builds a release APK and AAB, checks both signatures against the pinned certificate fingerprint, and publishes them to a GitHub Release.
- This workflow has been committed but has **not yet been executed**; production release is not yet verified.

## Remaining gates
1. Configure the four dedicated LinguaPlay Actions secrets:
   - `LINGUAPLAY_ANDROID_KEYSTORE_BASE64`
   - `LINGUAPLAY_ANDROID_STORE_PASSWORD`
   - `LINGUAPLAY_ANDROID_KEY_ALIAS` = `linguaplay`
   - `LINGUAPLAY_ANDROID_KEY_PASSWORD`
2. Run the release workflow with a deliberate version tag only after the secrets are confirmed.
3. Verify resulting GitHub Release assets, package ID, versionName/versionCode, and certificate fingerprint.
