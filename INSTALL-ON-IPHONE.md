# Install Nättiä Sähkö on your iPhone

This is your React tracker packaged as an iOS app with Capacitor. The interface is bundled in the app; fetching prices requires an internet connection. Supports iOS 15 or later.

## First installation

1. Open `ios/App/App.xcodeproj` in Xcode.
2. Connect your iPhone to this Mac, unlock it, and accept Trust This Computer if prompted.
3. In Xcode, select the App project, then the App target, then Signing & Capabilities.
4. Enable Automatically manage signing and select your Apple team. If no team appears, add your Apple account in Xcode Settings → Apple Accounts.
5. Select your iPhone in the run destination menu and press Run (⌘R).
6. If asked, enable Developer Mode on your iPhone under Settings → Privacy & Security, restart, and confirm it. If iOS asks you to trust the developer, follow its instructions in Settings → General → VPN & Device Management.

Apple's instructions: https://developer.apple.com/documentation/xcode/running-your-app-on-simulated-or-physical-devices

A free Apple account supports personal development installation; its provisioning is temporary and may require reinstalling from Xcode. TestFlight or App Store distribution requires Apple Developer Program membership and a separate distribution setup. This project has not been submitted to either.

## Update the app

From this folder:

```sh
npm ci
npm run ios:sync
npm run ios:open
```

Then press Run in Xcode again. `ios:sync` rebuilds and copies the web interface into the iOS project. Keep `ios/` and the lockfile in source control, but exclude generated public bundles and node_modules as configured in .gitignore.

## Changes from your web app

- Capacitor 8 iOS project, using Swift Package Manager.
- Bundled interface with native HTTP enabled for the existing HTTPS API.
- iPhone safe-area spacing and decimal input sizing.
- Contract price saved between launches; existing theme preference retained.
- Refresh when returning to the app or when network connectivity resumes.
- Home-screen icon based on your existing green lightning logo.

## Validation

- Production web build and ESLint passed.
- Xcode iOS Simulator and physical iPhone builds passed.
- Signed development build passed using the existing Apple team on this Mac. Installed on the confirmed iPhone 15 and successfully launched with Apple devicectl.
- Launched in an iPhone 17 simulator and verified that live price cards render.

Physical-device installation requires Apple signing and device approval. An unsigned simulator build cannot be installed on an iPhone.

## Dependency security update — 25 October 2026

Applied compatible audit fixes and a scoped `xcode → uuid` override to 11.1.1, preserving Capacitor 8. The override is needed until upstream Xcode tooling replaces its uuid 7 dependency. The patched release is documented at https://github.com/uuidjs/uuid/releases/tag/v11.1.1. Reassess the override when upgrading that tooling.

Validation: full npm audit reports zero vulnerabilities; ESLint, production build, Capacitor iOS sync, Xcode project parsing/serialization and 1,000 UUID generations, and the Xcode simulator build passed. The updated app was subsequently built, signed, installed on the iPhone 15, and successfully launched.
