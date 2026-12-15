# WiseSell AI Android Production Release Checklist

This checklist distinguishes a successful CI build from a production-ready Android release.

## 1. Firebase project

Firebase project: `gen-lang-client-0645056984`  
Android application ID: `com.aistudio.wisesell.kpzqvm`  
Firebase Android app ID: `1:692632401182:android:d184e4e80c44de8c7e050f`

- [ ] In Firebase Console, open Authentication → Sign-in method and enable Email/Password.
- [ ] Create the Cloud Firestore database in the intended production region.
- [ ] Review and publish the repository's `firestore.rules` rules in Firestore → Rules.
- [ ] Create at least one test account and verify registration, sign-in, password reset and sign-out.
- [ ] Verify a signed-in account can create/read/update only its own business profile, products, customers and sales.
- [ ] Configure Firebase App Check before broad public release.
- [ ] Restrict the Firebase API key by the Android application ID and signing certificate fingerprints where applicable.
- [ ] Configure Android SHA-1 and SHA-256 fingerprints in Firebase when required by enabled Firebase services.

## 2. Android release signing

The CI workflow includes an optional secure production-signing path. A CI-validation APK built without the complete signing configuration is not a production-signed release. Do not publish it as a verified production release.

- [ ] Create and securely back up an Android upload/release keystore.
- [ ] Record the keystore alias and passwords in a password manager.
- [ ] Never commit the keystore, `key.properties`, or passwords to Git.
- [ ] Configure GitHub Actions repository secrets for the keystore and signing credentials.
- [ ] Update the Android Gradle signing configuration to use those secrets.
- [ ] Verify the generated APK/AAB is signed with the expected certificate.
- [ ] Keep a protected backup of the signing key. Losing the key can block future updates, depending on the Play App Signing setup.

Suggested GitHub Actions secret names (the workflow must explicitly consume them before they have any effect):
- `ANDROID_KEYSTORE_BASE64`
- `ANDROID_KEYSTORE_PASSWORD`
- `ANDROID_KEY_ALIAS`
- `ANDROID_KEY_PASSWORD`

The mobile CI workflow now has an optional secure signing path:
- It checks whether all four secrets are configured without printing their values.
- If none are configured, it builds and uploads a CI-validation APK only; this artifact is not a production release.
- If all four are configured, it writes the keystore and `android/key.properties` only on the ephemeral runner, configures Gradle release signing, verifies the APK certificate, builds an AAB, verifies the AAB signature, and uploads the signed AAB.
- If only some signing secrets are configured, the workflow fails closed instead of silently producing an unsigned or debug-signed release.
- `android/key.properties` and `android/app/upload-keystore.jks` are excluded by `.gitignore`. Never paste signing credentials into chat, commit them, or upload them as ordinary repository files.

The signing configurator supports the generated Gradle Kotlin DSL and Groovy DSL files. A successful unsigned CI run does not test the signing branch; that branch is only validated after the four repository secrets are configured.

## 3. App and device testing

- [ ] Install the signed release APK on a physical Android device.
- [ ] Test on supported Android versions and different screen sizes.
- [ ] Test registration, login, logout, password reset and offline/network error states.
- [ ] Test business profile, product CRUD, customer CRM and sales recording.
- [ ] Confirm stock and revenue calculations with known test data.
- [ ] Test notification permission and delivery on a physical device if push notifications are enabled.
- [ ] Test app restart, session persistence, slow networks and empty/error states.
- [ ] Remove test accounts and test data from production before launch.

## 4. Store and operational readiness

- [ ] Set the final app version and build number.
- [ ] Build and test an Android App Bundle (AAB) for Google Play.
- [ ] Prepare app icon, screenshots, store listing, privacy policy and support contact.
- [ ] Complete Google Play Data safety and content declarations accurately.
- [ ] Review Firestore rules, API key restrictions, crash reporting and backup/retention policies.
- [ ] Run a final release build from the exact commit intended for release.

## Current verified state

The latest inspected run for branch `feature/flutter-mobile-foundation` is run #237 on commit `b9fab078ae0a3a4028a6738021a4518efe0d210d`; it completed successfully on 2026-12-13. The Cloudflare Worker check, Android scaffolding, signing configurator smoke test, launcher icon generation, Firebase Android configuration identity check, Flutter dependency installation, formatting verification, static analysis, application tests and CI-validation APK build all passed with no failed jobs or steps. The workflow detected no complete production-signing configuration, so release signing, APK certificate verification, signed AAB build/verification and signed AAB upload were skipped. The CI-validation APK artifact (ID 16657768575; SHA-256 `5e1733edff55b13655fb2dcf42c0a1def903662d29c9ad2102b1eed41d1c1670`) was uploaded; it is not a verified production release. The checked-in Firebase configuration identifies the project and Android application ID above, but this run does not confirm live Firebase Authentication settings or published production Firestore rules. Production signing and keystore backup, physical-device testing, push-notification registration/delivery if enabled, and Play Store AAB/store listing/privacy/Data safety preparation remain pending.
