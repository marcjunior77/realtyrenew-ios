# RealtyRenew — Cloud Mac Build (no Mac needed)

Prepared Dec 7, 2026. **Preparation only — nothing has been pushed, signed in,
created at Apple, or spent.** Kokely still has to do the steps in
"Step-by-step" below (create the GitHub repo, add 4 secrets, press Run).

## The problem
RealtyRenew's only App Store Connect build, 1.0.0 (1) from Aug 13, 2026, is
expired. The listing, App Privacy (Data Not Collected), Free/US-only pricing
and 3 screenshots are already done in App Store Connect, and the license
agreement was accepted Dec 7, 2026. The only blocker left is a fresh signed
iOS build. Xcode only runs on macOS, and Kokely has no Mac (an iPhone cannot
archive an app).

## Recommended route: GitHub Actions (public repo = $0)

| | GitHub Actions | Codemagic |
|---|---|---|
| **How it works** | A workflow file in the repo; GitHub spins up a hosted Mac runner, runs `xcodebuild`, saves a signed .ipa | A `codemagic.yaml` pipeline; Codemagic runs the build on its Mac minis |
| **Cost** | **Public repo: $0** — macOS minutes on standard runners are free, unlimited. Private repo: GitHub Free includes $12/month of compute (≈193 macOS minutes at $0.062/min); after that $0.062/min. One build takes roughly 10–20 min, so a private repo covers about 10–19 builds/month free. | Free for individuals: 500 Mac mini M2 minutes/month, 1 parallel build. After that $0.095/min (M2) / $0.114/min (M4). Fixed plans from $3,990/year. |
| **Apple credentials needed** | Same 4 secrets either way (see below): Team ID + App Store Connect API key (Key ID, Issuer ID, .p8 file) | Same Apple credentials, entered in Codemagic's UI instead of GitHub Secrets. Codemagic can also manage signing through its Apple Developer Portal integration. |
| **Setup effort** | Write one workflow file (already done here), create repo, add secrets, press Run | Create account, connect repo, write `codemagic.yaml`, configure signing in the UI |
| **Why GitHub wins here** | $0 on a public repo, no new account/service to trust, the workflow lives in the repo, and the same repo can later build the Android AAB too. Codemagic's free tier is generous, but its per-minute price after 500 min is higher, and it is a second service to manage. | Better if Kokely later wants a click-through UI, multiple apps, or Codemagic Patch live updates. |

**Recommendation: GitHub Actions, public repository.** The app code contains no
secrets (all credentials live in GitHub Secrets, never in the files), so a
public repo is safe and free. If Kokely prefers the code private, use a private
repo — it still works, and the free $12/month allowance covers a handful of
builds a month.

Prices checked Dec 7, 2026 from GitHub's and Codemagic's published pricing
via public sources. Prices move — check GitHub's billing page before relying
on them for a large number of builds.

## What is in this folder

- `package.json`, `package-lock.json`, `capacitor.config.json` — Capacitor 7.6.11
  project, appId `com.licensecestracker.app`, appName `RealtyRenew`
- `www/index.html` — the exact rebuilt app (md5 `8a3a2c59ea26ab4a785437823e75a9c5`,
  matches `~/workspace/goals/realtyrenew-app/app/realtyrenew.html` and the
  iOS build package)
- `ios/` — the Capacitor iOS project (Xcode project, Podfile, icon, storyboards).
  `ios/App/App/public/` is **not** included on purpose: `npx cap sync ios`
  regenerates it from `www/` on the runner.
- `.github/workflows/ios-build.yml` — the build workflow (see below)
- `MAC-BUILD-README.md` — the original Mac build instructions, kept for
  reference if a Mac ever becomes available
- `icon-1024.png` — the app icon (also inside the Xcode asset catalog)

## The workflow (`.github/workflows/ios-build.yml`)

Trigger: **manual only** — Actions tab → "Build RealtyRenew iOS" → Run
workflow. It never runs on push, so it never burns minutes by accident.

What one run does, in order:
1. Checks out the code on a `macos-26` runner (GitHub-hosted Mac, Xcode
   already installed) and prints the Xcode version.
2. Sets up Node 22, runs `npm ci`, runs `npx cap sync ios`.
3. Runs `pod install` in `ios/App` (CocoaPods is preinstalled on the runner).
4. Writes the App Store Connect API key from the `ASC_API_KEY_P8_BASE64`
   secret to a temp file (never logged, never committed).
5. Archives with `xcodebuild`, signed, with `-allowProvisioningUpdates` —
   **Xcode creates the Apple Distribution certificate and the provisioning
   profile itself** using the API key, so no `.p12` or `.mobileprovision`
   files have to be made by hand. Build number = the run number (so the
   first build is 1.0.0 (2), then (3), … — the expired build was (1)).
6. Exports a signed `.ipa` (`app-store-connect` method, automatic signing)
   and uploads it as a workflow artifact (`RealtyRenew-ios-ipa`, kept 14 days).
7. **TestFlight upload is OFF by default.** It only runs if the
   "upload_to_testflight" box is ticked when starting the run. It uses
   `xcrun altool --upload-app` with the same API key.

## Step-by-step for Kokely

### A. Create the App Store Connect API key (do this first — the .p8 file can be downloaded only once)
1. In a browser, sign in to **App Store Connect** as the Account Holder
   (marcjunior77@yahoo.fr).
2. Go to **Users and Access → Integrations → App Store Connect API → Team Keys**.
3. Click **Generate API Key** (or "+"), give it a name like `RealtyRenew CI`,
   set **Access: Admin** (Admin is needed so Xcode can create the certificate
   and provisioning profile; App Manager can only upload).
4. **Download the `.p8` file immediately** and save it somewhere safe.
   Apple shows it once — if it is lost, the key must be revoked and a new
   one made.
5. On the same page, note the **Key ID** (shown next to the key) and the
   **Issuer ID** (shown at the top of the API Keys page).

### B. Find the Apple Team ID
1. Sign in at **developer.apple.com/account** → **Membership**.
2. Note the **Team ID** (10 characters, letters and digits).
   (The App Store Connect record already exists — Apple ID 6800075569,
   bundle `com.licensecestracker.app` — so no new App ID or app record
   needs creating. If the workflow ever says the bundle ID is not
   registered, check the Team ID and that the bundle ID is registered
   under Certificates, Identifiers & Profiles → Identifiers.)

### C. Create the GitHub repo and push these files
1. On **github.com**, create a new repository, e.g. `realtyrenew-ios`.
   Choose **Public** for $0 builds (the code contains no secrets), or
   Private if preferred (see costs above).
2. Upload the entire contents of this `cloud-build/` folder to the repo
   (web upload works, or `git` from a computer). The repo root must contain
   `package.json`, `www/`, `ios/` and `.github/workflows/ios-build.yml`.
   **Do not** upload `node_modules/` (the runner installs it).

### D. Add the 4 GitHub Secrets — exact names, no values invented here
In the repo: **Settings → Secrets and variables → Actions → New repository secret**.
Add one secret per row. Values come from steps A and B above.

| Secret name (exact) | Value — where it comes from |
|---|---|
| `APPLE_TEAM_ID` | Step B — the 10-character Team ID from developer.apple.com → Membership |
| `ASC_API_KEY_ID` | Step A — the Key ID from App Store Connect → Integrations → App Store Connect API |
| `ASC_API_ISSUER_ID` | Step A — the Issuer ID from the top of the same API Keys page |
| `ASC_API_KEY_P8_BASE64` | Step A — the downloaded `.p8` file, base64-encoded. On a computer run: `base64 -w 0 AuthKey_XXXXXXXXXX.p8` (Linux) or `base64 -i AuthKey_XXXXXXXXXX.p8` (Mac) and paste the whole single line. **Never paste the raw .p8 contents, and never commit the .p8 file to the repo.** |

### E. Run the first build
1. In the repo, go to **Actions → Build RealtyRenew iOS → Run workflow**.
2. Leave "upload_to_testflight" **unticked** for the first run.
3. Wait for the run to finish (roughly 10–20 minutes). A green tick means
   the signed .ipa was built.
4. Download it from the run's **Artifacts** section (`RealtyRenew-ios-ipa`).
5. If it built cleanly, run it again with "upload_to_testflight" **ticked** —
   the .ipa goes straight to App Store Connect / TestFlight. Then, in App
   Store Connect, select the new build for version 1.0.0 and submit for review.

## What can go wrong

- **"Missing secret" / empty API key file:** one of the 4 secrets is
  misspelled or empty. Secret names are case-sensitive — copy them exactly
  from the table above.
- **Signing / "No signing certificate" / "No profiles":** the API key was
  created with App Manager instead of Admin, or the Team ID is wrong, or
  the Apple Developer Program membership has lapsed ($99/year — the
  membership is separate from the build service and is still required).
  Fix: regenerate the key with Admin access and check the Team ID.
- **"Bundle ID not registered" / "No App ID":** the bundle ID in the
  project (`com.licensecestracker.app`) must match the registered App ID
  and the App Store Connect record. Do not change the bundle ID — it is
  already registered for RealtyRenew.
- **Build number already used:** the workflow uses the GitHub run number,
  so re-running it always bumps the build number. If a build number is
  ever entered manually, use a number higher than the last one on
  TestFlight.
- **Pod install / CocoaPods failure:** usually a transient runner issue —
  re-run the workflow. If it persists, the Podfile pins iOS 14.0 and
  Capacitor 7.6.11, which the runner's CocoaPods supports.
- **Xcode version:** the workflow runs on `macos-26` with the Xcode that
  ships on that runner. Apple has said uploads must be built with Xcode 27
  from April 2027 — if a build is rejected for the Xcode version after
  that date, change `runs-on: macos-26` to `runs-on: xcode-27` in the
  workflow file.
- **The .ipa is built but TestFlight upload fails:** the .ipa artifact is
  still saved, so nothing is lost. Check the API key role (upload needs
  App Manager or Admin) and that the app record exists in App Store
  Connect (it does — Apple ID 6800075569).
- **The workflow runs but the app misbehaves on a real iPhone:** the cloud
  build only proves the app compiles and signs. Install the TestFlight
  build on a real iPhone and test adding a license, renewing it, and the
  Pro screen before submitting for review.

## What was verified here (Linux, Dec 7, 2026)

- Workflow YAML parses; trigger is `workflow_dispatch` only; `runs-on:
  macos-26`; all 12 steps listed in order; exactly 4 secrets referenced
  (`APPLE_TEAM_ID`, `ASC_API_KEY_ID`, `ASC_API_ISSUER_ID`,
  `ASC_API_KEY_P8_BASE64`).
- Every path the workflow references exists in this folder:
  `package.json`, `package-lock.json`, `capacitor.config.json`,
  `www/index.html`, `ios/App/App.xcodeproj/project.pbxproj`,
  `ios/App/App.xcworkspace`, `ios/App/Podfile`, AppIcon asset.
- `npm ci --dry-run` succeeds against the lockfile (dependencies install
  cleanly); Capacitor versions are 7.6.11 across cli/core/ios, matching
  the iOS build package; Node 22 is used in the workflow.
- Bundle ID `com.licensecestracker.app`, version 1.0, build 1 in the Xcode
  project; signing style Automatic; deployment target iOS 14.0;
  iPhone+iPad.

## What was NOT verified (cannot be verified on Linux)

- **No macOS build was run.** GitHub's `macos-26` runner, its Xcode
  version, CocoaPods, `xcodebuild` archive/export, and the
  `-allowProvisioningUpdates` signing flow have not been executed — the
  first real proof is the first workflow run. The workflow is written
  from the published patterns for Capacitor + GitHub Actions, but a first
  run may still need a small fix (usually signing or an Xcode version).
- The `xcrun altool --upload-app` TestFlight step is included from the
  documented pattern; `altool` is deprecated in favour of
  `notarytool`/`transporter` in some contexts, but `--upload-app` via
  `altool` remains the documented App Store Connect upload path in the
  sources checked. If Apple rejects it, the fallback is the
  `apple-actions/upload-testflight-build` action or uploading the .ipa
  with Apple Transporter from a computer.
- Costs are from public sources checked Dec 7, 2026 and may change.
