# BACKLOG

## > RESUME HERE
- Nothing open. Release v0.7.1-0716 is published and the user confirmed Apple ID
  sign-in works with it (2026-12-12).
- Branch `claude/busy-shannon-urguf5` is not merged to `tvos` yet (user decides).

## Done
- 0.7.1 (0716): automatic sign-in anisette defaults – confirmed working on device.
- CI can publish the IPA as a GitHub release (`inputs[release]=true`).
- Trail-code set up for the repo (team mode).

## Known bugs / open questions
- Launch sometimes hangs on "Starting…" (DatabaseManager.start never returns, no
  error alert). It resolved by itself once; root cause unknown. Suspects:
  `PersistentContainer.loadPersistentStores` continuation, `prepareDatabase`.
- SMS 2FA is broken upstream (Apple route change) – use trusted-device codes.
- Commit `d442b23` (auto-normalize `macOS;` → `Mac OS X;`) was reverted in `5ee5fb3`
  by upstream fork author without a reason; superseded by the 0716 defaults.

## Known sign-in errors → fix
- 503 / `PTM/TK … 401`: `macOS;` client info or On-Device Anisette on.
- -45063 / -45061: On-Device Anisette still on → turn off, restart, Reset adi.pb.
- -22410: old `10.12.6;16G29` identity → client info `26.6;25F84`, Reset adi.pb.
- -29003: Android-ADI anisette server → use mac-based server
  (new.ani.sidestore.io or mac-ani.jkcoxson.com).

## Ideas
- Fallback to `mac-ani.jkcoxson.com` if `new.ani.sidestore.io` fails (rotation is off).
- Consider merging upstream iloader pairing-file fixes (`24360495`) if relevant for TV.
