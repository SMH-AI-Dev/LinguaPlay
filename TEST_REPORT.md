# LinguaPlay — Verification Report

## Current verification (2026-12-29)
- Repository: https://github.com/SMH-AI-Dev/LinguaPlay
- Default branch: `main`
- Product scope: independent language-learning app.
- Android application ID: `com.smh.linguaplay`.
- Workflow run: [LinguaPlay CI #52533178143](https://github.com/SMH-AI-Dev/LinguaPlay/actions/runs/52533178143).
- Commit tested: `1301af3772ced53c5d0c50ac7f250bc7b08ff508`.
- Overall job conclusion: **success**.
- Dependency installation, web build, language catalog audit, and Android preparation: passed.
- Debug APK, disposable-CI-signed release APK, and AAB build: passed.
- Disposable release APK signature verification: passed.
- AAB signature verification: passed.
- Artifact uploaded: [linguaplay-android-ci-test](https://github.com/SMH-AI-Dev/LinguaPlay/actions/runs/52533178143/artifacts/18149334448) (10,035,589 bytes; expires 2027-01-12).
- Artifact SHA-256: `52506468f2d9fec0485d64aad683640f0c5bb6fb7ca1042d06786b3abd72d1e9`.

## Signing and release status
- The successful CI run used a disposable test signing key generated inside GitHub Actions.
- This certificate is **not** the permanent LinguaPlay signing identity and must not be used for public distribution.
- The user has confirmed that the permanent local signing keys and corresponding GitHub Actions secrets are not present.
- Permanent signing setup is therefore pending. The repository script `scripts/create-two-android-signing-keys.ps1` creates separate local keys for KlassYar and LinguaPlay; it must be run locally by the user.
- Do not create a public production release until the dedicated LinguaPlay keystore and all four matching GitHub secrets are configured and verified.

## Required evidence before production completion
- Four dedicated LinguaPlay secrets configured:
  - `LINGUAPLAY_ANDROID_KEYSTORE_BASE64`
  - `LINGUAPLAY_ANDROID_STORE_PASSWORD`
  - `LINGUAPLAY_ANDROID_KEY_ALIAS`
  - `LINGUAPLAY_ANDROID_KEY_PASSWORD`
- Production build signed with the permanent key.
- Verified package ID, versionName, versionCode, APK certificate SHA-256, and AAB signature.
- Successful production workflow and GitHub Release URL.
