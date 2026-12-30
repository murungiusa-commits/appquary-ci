# App Quary CI

Public helper repository that runs GitHub Actions tests and APK builds for the
private App Quary repositories:

- `murungiusa-commits/appquary-mobile` — five Expo apps (Customer, Developer, Admin, Owner, Finance)
- `murungiusa-commits/appquary` — the Next.js website

It contains **workflows only**; source code stays private and is checked out at run
time with the `CI_TOKEN` repository secret.

## Workflows

| Workflow | What it does |
| --- | --- |
| `mobile-tests.yml` | Typecheck, lint, unit tests and Playwright web E2E for all five apps (screenshots uploaded as artifacts) |
| `web-e2e.yml` | Typecheck, production build and Playwright E2E for the website (screenshots uploaded as artifacts) |
| `android-emulator.yml` | Builds the x86_64 customer APK and drives it on a real Android emulator (launch, search, profile, sign-in, invalid login), saving screenshots + logcat |
| `build-apks.yml` | Builds all five apps for arm64-v8a and armeabi-v7a as CI-signed APK artifacts |

> **Signing note:** APKs built here are signed with an ephemeral CI key for testing.
> Production APKs must be built from the private `appquary-mobile` workflow with the
> release keystore secrets once the account's GitHub Actions billing/spending limit
> allows private-repo jobs to run again.
