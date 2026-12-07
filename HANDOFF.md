# Shree — handoff / resume notes

Read this with [`SPEC.md`](SPEC.md). SPEC describes *what the app is* (product, features, data model). This file describes *how it was built, where it stands, and how to pick it up in a new session*.

> **Private surprise gift.** Keep the `iShishiri/shree_app` repo **private** — the recipient (Reetu) must not find it. Do not post links or screenshots publicly.

## What it is (one line)
A private two-person app: a native **Android app** for Reetu + a small **web admin page** for Shishir, backed by **Supabase**. See SPEC for the full feature plan (daily notes, open-when letters, timeline, memory jar, reminders, to-do home-screen widget, chat, shared lists).

## Stack as actually built
- **Android app** — Kotlin + Jetpack Compose (Material3), home-screen to-do widget via **Glance**.
  - `compileSdk`/`targetSdk` 35, `minSdk` 26, Java 17, `versionCode` 1 / `versionName` 0.1.
  - Package / applicationId: `com.shishir.shree`.
  - Supabase Kotlin SDK `3.1.1` (postgrest + realtime + storage), Ktor OkHttp client, kotlinx-coroutines.
  - Supabase **Auth is not wired up yet** — the `androidx.browser` module is deliberately excluded in `app/build.gradle.kts` until login is added (would need an AGP bump).
- **Web admin** — `web/index.html` (single file, Shishir adds to iPhone home screen).
- **Backend** — Supabase project `chbrjktgdjtstdhlwehy`.
  - Client uses the **publishable (anon) key**, hardcoded in `android/app/src/main/java/com/shishir/shree/data/Supabase.kt`. This is safe to commit — row-level security is the real guard. **Keep the service-role/secret key out of the repo.**
  - Schema: [`supabase_schema.sql`](supabase_schema.sql); RLS policies: [`supabase_policies.sql`](supabase_policies.sql). Run these in the Supabase SQL editor to recreate the backend.

## Repo layout
```
SPEC.md                 product spec (source of truth for features)
HANDOFF.md              this file
supabase_schema.sql     DB tables
supabase_policies.sql   RLS policies
android/                the Android app (open THIS folder in Android Studio)
web/index.html          Shishir's admin page
_iconbuild/             icon artwork tooling (gitignored — local only)
shots/                  dev screenshots (gitignored — local only)
.tools/                 bundled Gradle (gitignored — local only)
```

## Build / run
1. Open the **`android/`** folder in Android Studio (not the repo root).
2. A bundled Gradle lives in `.tools/gradle-8.9` (local only); Android Studio's own Gradle also works.
3. `android/local.properties` is gitignored (machine-specific SDK path) — Android Studio regenerates it; a new machine just needs the Android SDK installed.
4. Build a debug APK, sideload to the phone (no Play Store — see SPEC "Distribution").
5. Backend: if starting fresh, create a Supabase project, run the two SQL files, and put its URL + publishable key in `Supabase.kt`.

## How it was built (commit history, oldest→newest)
1. Initial commit — Android app + Supabase + project docs.
2. Home-screen to-do widget (Glance).
3. Styled the widget to match the app (bordered frame, sticker-card to-dos).
4. Widget tap-to-complete a to-do.
5. Fixed tap-to-complete: instant, cached, no crash.
6. Fixed widget first-load "loading" + app→widget refresh.
7. Added the web admin (Shishir's side): daily notes + open-when letters.
8. Sync widget on app toggle by pushing the app's list (no re-fetch). ← latest

## Current state (as of this handoff, 2026-12-07)
- Working, pushed, clean tree; last code work was **Oct 19 2026**.
- **Built so far:** to-do list + home-screen widget (Glance) with tap-to-complete and app↔widget sync; web admin for daily notes and open-when letters.
- **Not yet built** (from the SPEC Tier-1 list): timeline, memory jar, reminders (text + voice), "on this day" widget, live chat, shared lists, scheduled daily notes firing locally; plus all Tier-2/3.
- **Not verified:** the app has not been re-built/compiled as part of this handoff — treat "it builds" as unconfirmed until you run it.
- ⚠️ The SPEC's gift target was ~mid-Nov 2026, which has **passed**. Confirm with Shishir whether it was gifted and what the current priority is before planning next work.

## To resume in a new chat
Point the new session at this file + `SPEC.md`, confirm the gift status and next feature from the "Not yet built" list, then open `android/` in Android Studio. The SPEC's **Open questions** (app display name, daily-note time, anniversary/birthday dates, starter content) are still open.
