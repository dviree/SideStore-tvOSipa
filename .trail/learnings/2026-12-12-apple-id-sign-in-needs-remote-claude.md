---
title: Apple ID sign-in needs remote anisette with the Mac OS X client profile
author: Claude
date: 2026-12-12
branch: claude/busy-shannon-urguf5
cost: { minutes: 1, tokens: 1551 }
id: l-d1200677
scope: repo
status: active
src: agent
touches:
  - SideStore/AppConstants.swift
  - SideStore/Core/Anisette/AnisetteConfigManager.swift
  - SideStore/Core/Anisette/AnisetteProvider.swift
  - AltStore/Core/Extensions/UserDefaults+AltStore.swift
---

Since 2026-11-20 Apple's GSA edge answers 503 when the client info says "macOS;", and on-device anisette provisioning then fails with "Apple PTM/TK endpoint returned HTTP 401" or -45063 (pending ADI session). Upstream SideStore, SideSign and AnisetteKit have no code fix; users fix it in settings.

## Decided
- Ship the working settings as defaults and apply them once on upgrade, so a fresh IPA signs in without manual steps.

In the code:
- AppConstants.Anisette.defaultClientInfo = "<MacBookPro13,3> <Mac OS X;26.6;25F84> <com.apple.AuthKit/1 (com.apple.akd/1.0)>", defaultUserAgent = "akd/1.0 CFNetwork/811.5.4 Darwin/16.7.0", Servers.defaultServerURL = "https://new.ani.sidestore.io".
- registerDefaults: useOnDeviceAnisette false, disableAnisetteRotation true.
- AnisetteConfigManager.applySignInDefaultsIfNeeded() (key AnisetteSignInDefaults.v1), called from AppDelegate; clears adi.pb only when no Apple ID is signed in.
- AnisetteProvider.fetchRemote prepends menuAnisetteURL when the synced server list lacks it, because with rotation off an unknown URL would fall back to index 0.

## Tried and ruled out
- Only swapping "macOS;" for "Mac OS X;" (commit d442b23, reverted in 5ee5fb3): leaves on-device anisette on and the old adi.pb, so sign-in still fails.
- Old identity "Mac OS X;10.12.6;16G29" gives -22410.

## Watch out
- Android-ADI anisette servers fail with -29003; keep a Mac-based server (new.ani.sidestore.io or mac-ani.jkcoxson.com).
- "Reset to Defaults" in the UI now returns these values, not upstream's.
- SMS 2FA is broken upstream; use trusted-device codes.
- Not yet confirmed on a device (build 0716).
