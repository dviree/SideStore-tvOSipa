# SNAPSHOT – codebase blueprint

Read this first instead of scanning the repo. Update it when architecture changes.

## What this is
`dviree/SideStore-tvOSipa` – fork of `hubzzzgr/SideStore-tvOS` (itself a fork of
SideStore/SideStore). An **iPhone app ("SideTVstore")** that pairs with an Apple TV
and sideloads/refreshes tvOS apps on it with a personal Apple ID.

- Product name: `SideTVstore` (`Build.xcconfig`), scheme `SideStore`, iOS arm64.
- Version lives in `Build.xcconfig`: `MARKETING_VERSION` (e.g. 0.7.1) and
  `CURRENT_PROJECT_VERSION` (4-digit build, e.g. 0716). Bump the build on every IPA.
- Upstream base: SideStore develop at `4f3d18d` (2026-11-06). Upstream later only
  added iloader pairing-file fixes (`24360495`, `61338251`, 2026-12-06), not merged.

## Layout
- `AltStore/` – main app: UI, `AppDelegate.swift`, `LaunchViewController.swift`
  (splash "Starting…" → `DatabaseManager.start()`), Core Data model
  (`AltStore/Core/Model/`, current model `AltStore 17_8`), settings, UserDefaults
  defaults in `AltStore/Core/Extensions/UserDefaults+AltStore.swift` (`registerDefaults`).
- `SideStore/` – SideStore logic: `AppConstants.swift` (anisette defaults, servers),
  `Core/Anisette/` (AnisetteProvider, AnisetteConfigManager, servers manager),
  `Core/DeviceApi/AppleTV*.swift`, `Core/TVContainer/` (file transfer to TV),
  `Core/tvOS/`, `Views/Settings/…` (User Customizations, Anisette config UI).
- `Packages/TVPairCore/` – Swift package: Apple TV pairing (RemotePairing, PSK-TLS,
  RemoteXPC, Bonjour, TVContainer wire protocol). Has `swift test` protocol tests.
- `Shared/TVLibrary.swift` – per-TV app libraries (see `docs/TV-LIBRARIES.md`).
- `Dependencies/SideSign` – submodule (SideStore/SideSign @ `752d1ef`), which pulls
  `mahee96/AnisetteKit` (local anisette provisioning; source of "Apple PTM/TK" errors).
- `scripts/ci/` – CI helpers (`prepare-tv-binaries.py`, `check-tv-libraries.swift`).

## Sign-in / anisette (state as of 0716, confirmed working)
Apple rejects `macOS;` in X-Mme-Client-Info since 2026-11-20. Fork defaults:
On-Device Anisette OFF, server `https://new.ani.sidestore.io`, rotation OFF,
client info `<MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>`,
UA `akd/1.0 CFNetwork/811.5.4 Darwin/16.7.0`. One-time migration
`AnisetteConfigManager.applySignInDefaultsIfNeeded()` (key `AnisetteSignInDefaults.v1`)
runs from AppDelegate on upgrade.

## Building the IPA
No macOS here → use GitHub Actions workflow `.github/workflows/tvos-iphone.yml`
("Build Apple TV controller IPA"). Trigger:
`gh api -X POST repos/dviree/SideStore-tvOSipa/actions/workflows/tvos-iphone.yml/dispatches -f ref=<branch> -F 'inputs[skip_protocol_tests]=true'`
Runs ~20–25 min (one at a time per ref). Artifact `SideTVstore-unsigned-iphone-arm64`
(unsigned IPA). Artifacts cannot be downloaded from this sandbox (blob host blocked);
user downloads from the run page.
