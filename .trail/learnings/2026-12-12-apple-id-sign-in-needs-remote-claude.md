---
title: Apple ID sign-in needs remote anisette with the Mac OS X client profile
author: Claude
date: 2026-12-12
branch: claude/busy-shannon-urguf5
cost: { minutes: 17, tokens: 488009 }
id: l-d1200677
scope: repo
status: active
src: agent
touches:
  - SideStore/AppConstants.swift
  - SideStore/Core/Anisette/AnisetteConfigManager.swift
  - SideStore/Core/Anisette/AnisetteProvider.swift
  - AltStore/Core/Extensions/UserDefaults+AltStore.swift
  - ".github/workflows/tvos-iphone.yml"
  - BACKLOG.md
  - SNAPSHOT.md
---

Since 2026-11-20 Apple's GSA edge answers 503 when the client info says "macOS;", and on-device anisette provisioning then fails with "Apple PTM/TK endpoint returned HTTP 401" or -45063 (pending ADI session). Upstream SideStore, SideSign and AnisetteKit have no code fix; users fix it in settings.

## Decided
- Ship the working settings as defaults and apply them once on upgrade, so a fresh IPA signs in without manual steps.

In the code:
- AppConstants.Anisette.defaultClientInfo = "<MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>", defaultUserAgent = "akd/1.0 CFNetwork/811.5.4 Darwin/16.7.0", Servers.defaultServerURL = "https://new.ani.sidestore.io".
- registerDefaults: useOnDeviceAnisette false, disableAnisetteRotation true.
- AnisetteConfigManager.applySignInDefaultsIfNeeded() (key AnisetteSignInDefaults.v1), called from AppDelegate; clears adi.pb only when no Apple ID is signed in.
- AnisetteProvider.fetchRemote prepends menuAnisetteURL when the synced server list lacks it, because with rotation off an unknown URL would fall back to index 0.
- The IPA release is created inside the build workflow, because a Claude cloud session cannot download Actions artifacts (the artifact blob host is blocked) and so cannot upload the IPA itself.

- Dispatch the workflow with inputs release=true (and skip_protocol_tests=true when the code was already tested): gh api -X POST repos/dviree/SideStore-tvOSipa/actions/workflows/tvos-iphone.yml/dispatches -f ref=<branch> -F 'inputs[release]=true'
- Tag is v<MARKETING_VERSION>-<CURRENT_PROJECT_VERSION> from Build.xcconfig.
- Turn the always-on background service off by default and once on upgrade. It looped silent audio (or continuous GPS in location mode) from launch, so the controller never slept. Upstream SideStore keeps it on to hold its local VPN/minimuxer alive; this fork talks to the Apple TV over the network and does not need that.

- registerDefaults: isBackgroundServiceEnabled false.
- BackgroundServiceManager.disableAlwaysOnServiceIfNeeded() (key BackgroundServiceDisabledForBattery.v1), called in AppDelegate right after registerDefaults.
- There is no settings toggle for it; setEnabled/switchTo have no callers.
- The owner asked to turn GPS off completely. The location keepalive can no longer start, the app never asks for location permission, and the location background mode is gone, so iOS cannot run it in the background.

- BackgroundLocationService.start() only stops and returns false; prepare() returns false without requesting authorization.
- BackgroundServiceManager.service(for: .location) returns the audio service.
- Info.plist: removed "location" from UIBackgroundModes and the NSLocationWhenInUse/AlwaysAndWhenInUse usage descriptions.

## Tried and ruled out
- Only swapping "macOS;" for "Mac OS X;" (commit d442b23, reverted in 5ee5fb3): leaves on-device anisette on and the old adi.pb, so sign-in still fails.
- Old identity "Mac OS X;10.12.6;16G29" gives -22410.

## Watch out
- Android-ADI anisette servers fail with -29003; keep a Mac-based server (new.ani.sidestore.io or mac-ani.jkcoxson.com).
- "Reset to Defaults" in the UI now returns these values, not upstream's.
- SMS 2FA is broken upstream; use trusted-device codes.
- Confirmed working on a device with build 0716 (2026-12-12).
- gh release create fails if the tag already exists: bump CURRENT_PROJECT_VERSION before releasing again.
- Runs for the same ref queue one at a time (concurrency group), so a new dispatch waits for the previous build.
- Scheduled background refresh (BackgroundTaskManager, BGTask/fetch) is separate and still works; verify refresh still runs on a device.
- Location mode used distanceFilter 4 m with pausesLocationUpdatesAutomatically false: never re-enable it as an always-on default.
- Do not bring back location as a keepalive; if a feature ever needs location, re-add the usage description with it.
- Phones that already granted location keep that entry in iOS Settings until reinstall; the app just never uses it.
