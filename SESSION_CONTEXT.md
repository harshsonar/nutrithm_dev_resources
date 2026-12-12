# Nutrithm — Session Context (Prompt 8 onward)

Handoff summary for humans and AI agents. Spec: `MAIN_PROMPT.md`. Running log: `DEVELOPMENT_LOG.md`.

## Where the project stands
- MAIN_PROMPT STEP 1 (dependencies), STEP 2 (architecture) and STEP 3 (implementation) are delivered. We are in **post-implementation fixing / first local run**.
- Workflow rule from the user: **one step at a time, wait for review**. Keep the dev log short (key technical context only). Explain things simply (user is new to Flutter/Dart).

## Major updates this session

### 1. Flutter app compiles
- Had 148 compile errors: generated code targeted older package APIs. Fixed for Riverpod 3 (`flutter_riverpod/legacy.dart` for StateNotifier, `.value` not `.valueOrNull`, `ref.invalidate`), google_sign_in 7 (`GoogleSignIn.instance`, `initialize(serverClientId:)`, `authenticate()`), flutter_local_notifications 23 (named args), `CardThemeData`.
- `flutter analyze`: 0 errors / 0 warnings. Backend `tsc --noEmit`: clean.
- Added `GOOGLE_SERVER_CLIENT_ID` to Flutter `.env` (needed for Google ID token on Android).

### 2. No exact nutrients in UI (spec §4/§13)
- New `lib/core/nutrition/nutrient_levels.dart`: converts stored macros → Low/Moderate/High (protein/carbs/fat by share of macro energy; fibre by g/100g).
- New `lib/shared/widgets/nutrient_level_chips.dart`: the only UI path for nutrient display.
- Removed kcal/gram displays from meal review, parsed food card, food item tile, add-plan-item sheet. Numbers are still stored in DB.

### 3. Secrets / env
- `nutrithm_app/assets/.env` is gitignored and untracked (user fixed). **It still exists in git history** (`initial setup`, `fixing build errors` commits) — rotate keys if that repo was pushed.
- Renamed to Supabase's new key names everywhere (code, env files, docs):
  - `SUPABASE_ANON_KEY` → `SUPABASE_PUBLISHABLE_KEY` (`sb_publishable_...`, Flutter + backend)
  - `SUPABASE_SERVICE_ROLE_KEY` → `SUPABASE_SECRET_KEY` (`sb_secret_...`, backend only)
  - `anonKey:` in `Supabase.initialize` is supabase_flutter's own param name — kept, receives the publishable key.
- Backend `.env` created by the user from `.env.example`.
- Firebase Admin error "Failed to parse private key" = placeholder key in `FIREBASE_PRIVATE_KEY`. Non-fatal. Either leave the `FIREBASE_*` vars empty (mock mode) or paste the real key from the service-account JSON (one line, quoted, with `\n`). The service-account JSON lives in `nutrithm-resources/` — never commit it.

### 4. Android build working
- Network blocks GitHub release downloads (Gradle zip). Gradle 9.3.1 zip downloaded from Tencent mirror, SHA-256 verified against official, stored at `C:\Users\hsonar\Personal\Projects\nutrithm-resources\gradle-9.3.1-all.zip`.
- **Local-only change:** `android/gradle/wrapper/gradle-wrapper.properties` → `distributionUrl=file:///…/nutrithm-resources/gradle-9.3.1-all.zip`. Revert to `https://services.gradle.org/distributions/gradle-9.3.1-all.zip` before sharing/committing.
- Flutter's "Java 25 / Gradle incompatibility" message was **misleading**. Real errors were:
  - libs need compileSdk 37 → `compileSdk = 37` + `android.suppressUnsupportedCompileSdk=37` in `gradle.properties` (AGP 9.1.0 officially tops at 36).
  - flutter_local_notifications needs core library desugaring → enabled, `desugar_jdk_libs:2.1.5`.
- `flutter build apk --debug` succeeds. JDK = Android Studio's bundled JBR 25.
- First build took ~28 min (cold Gradle cache, ~2.8 GB, slow network); later builds ~4 min.
- `flutter doctor` notes: cmdline-tools missing, Android licenses not accepted.

## How to run locally
1. Run Supabase migrations `001`–`014` in order (SQL editor) — **not yet done**.
2. Backend: `cd nutrithm_backend` → `npm install` → `npm run start:dev` (port 3000).
3. Flutter `assets/.env`: real `SUPABASE_URL`, `SUPABASE_PUBLISHABLE_KEY`; emulator uses `NEST_API_BASE_URL=http://10.0.2.2:3000`.
4. Start emulator → `cd nutrithm_app` → `flutter run`.
5. Google sign-in needs the debug SHA-1 registered on the Android OAuth client.

## Open findings (not fixed)
1. Push notifications can't fire — nothing writes `notification_jobs`; Flutter `addPrepTask` insert is blocked by RLS.
2. `user_bmi` view lacks `security_invoker = true` (privacy leak). *User: ignore for now.*
3. Food search uses `ILIKE`, not `pg_trgm` similarity.
4. Router ignores `onboarding_completed`.
5. FCM token never sent to backend (`NotificationService` has no `ApiClient`).
6. Reminder times hardcoded; timezone unused.
7. `012_rls_policies.sql` not idempotent.
8. `AI_PROVIDER` unused; Gemini hardwired.

## Next step
User runs the app on the emulator and reviews. Then pick the next fix from the open findings.
