# RealtyRenew — iOS build package

Rebuilt RealtyRenew (license compliance tracker) as a Capacitor iOS project, ready to
build/archive on a Mac and upload to App Store Connect. Nothing has been submitted
to Apple; no Apple sign-in was done here.

## What this is
- App: **RealtyRenew**, version **1.0.0** (marketing version 1.0, build 1)
- Bundle ID: **com.licensecestracker.app** — must match the existing App Store
  Connect record (Apple ID 6800075569, iOS 1.0.0, status "Prepare for Submission")
- Web app source: `~/workspace/goals/realtyrenew-app/app/realtyrenew.html`
  (43 KB single-file app, already verified on the test page)
- Capacitor 7.6.11 (`@capacitor/core`, `@capacitor/cli`, `@capacitor/ios`)
- iOS deployment target 14.0, iPhone + iPad (`TARGETED_DEVICE_FAMILY = "1,2"`),
  Automatic signing, no team/certificate set here — Kokely signs in on the Mac.
- App icon: `icon-1024.png` (1024×1024, RGB, no transparency) — pale mint-green
  rounded square with a dark-green house line drawing, in the spirit of the
  original icon. Installed at
  `ios/App/App/Assets.xcassets/AppIcon.appiconset/AppIcon-512@2x.png`.

## Layout
```
ios-build/
  capacitor.config.json   appId com.licensecestracker.app, appName RealtyRenew, webDir www
  package.json / package-lock.json
  www/index.html          exact copy of realtyrenew.html (md5 8a3a2c59ea26ab4a785437823e75a9c5)
  ios/App/App.xcodeproj   Xcode project
  ios/App/App.xcworkspace OPEN THIS in Xcode
  ios/App/App/public/index.html   synced copy of the web app (same md5)
  ios/App/Podfile         Capacitor pods (pod install not run on Linux — see Mac steps)
  icon-1024.png           source icon
```

## Verification (done on Linux, Dec 7, 2026)
- `npx cap add ios` and `npx cap sync ios` both clean (sync finished, no errors).
- md5 matches across source, `www/index.html` and
  `ios/App/App/public/index.html`: `8a3a2c59ea26ab4a785437823e75a9c5`.
- Bundle ID `com.licensecestracker.app` in `project.pbxproj` and
  `capacitor.config.json`; display name `RealtyRenew` in `Info.plist`;
  marketing version 1.0, build 1, deployment target 14.0, iPhone+iPad.
- Icon present in the AppIcon asset catalog, 1024×1024, RGB, no transparency.
- NOT verified here: `pod install` (CocoaPods unavailable on Linux),
  `xcodebuild` (unavailable on Linux), any compile/archive, real-device
  behaviour. Those are Mac steps below.

## Mac steps (do these on a Mac with Xcode installed)
1. Copy this whole `ios-build/` folder to the Mac.
2. `cd ios-build/ios/App && pod install`
   (installs Capacitor pods; creates `ios/Pods/` and `Podfile.lock`).
3. Open `ios/App/App.xcworkspace` in Xcode (NOT the `.xcodeproj`).
4. Sign in to Xcode with the Apple Developer account (the account that owns
   App Store Connect app 6800075569). Select the team in Signing & Capabilities.
   Confirm the bundle ID is `com.licensecestracker.app` and the version is 1.0.0.
5. Choose a real iPhone/iPad (or simulator first) and Run to test: Dashboard,
   Licenses add/edit/renew, Team, Settings, Pro screen with the three tiers
   (Individual $4.99 / Team $29 / Brokerage $99 — proposed prices, no payment
   wired in the app).
6. Product → Archive. In the Organizer, Distribute App → App Store Connect →
   Upload. Wait for the build to finish processing in App Store Connect
   (TestFlight), then select it for version 1.0.0.
7. TestFlight first: install the fresh build on a real iPhone and re-check the
   same flows before submitting for review.

## Still missing for submission (from the Dec 7, 2026 App Store Connect check)
- [ ] Account Holder accepts the updated Apple Developer Program License Agreement
      (blocks any submission until done).
- [ ] Fresh build uploaded and selected for iOS 1.0.0 (this package is the
      route to it; the only previous build, 1.0.0 (1) from Aug 13, 2026, expired).
- [ ] App Privacy / data-collection labels completed (page showed "Get Started").
- [ ] Pricing and Availability set up (no price, no territories selected).
- [ ] Screenshots attached for review (Asset Library has only 3 iPhone
      screenshots, IMG_5765–5767; no iPad screenshots, no app preview).
- [ ] Subtitle, keywords and promotional text filled in; description is only
      "Document expiration tracker and reminder" (40 chars).
- [ ] Age Ratings reviewed after Apple's questionnaire update.
- [ ] Confirm support URL (realrenew.com) and privacy policy URL
      (https://jamsvibration.com) are both correct and live.
- [ ] Confirm the pricing tiers in the app are final before submission
      (Individual Pro $4.99/mo, Team $29/mo up to 10 members, Brokerage
      $99/mo unlimited — approved by Kokely Dec 7, 2026, as proposed prices;
      App Store in-app purchases are not wired yet — that is a separate step
      if Pro is to be sold through the App Store).

## Notes
- The app stores all data on-device (localStorage). No backend, no account,
  no analytics in the rebuild.
- The launch screen is still the default Capacitor splash — replace it if a
  branded launch screen is wanted before submission.
- If the web app changes later, copy the new file to `www/index.html` and
  run `npx cap sync ios` (on the Mac, or here on Linux) to update
  `ios/App/App/public/index.html`.
