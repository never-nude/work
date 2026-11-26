# Shared project handoff — work

Setup date: 2026-09-19. This section records repository setup, not a full application audit.

## Repository identity

- Repository: https://github.com/never-nude/work
- Default branch observed: `main`.
- Scope: this repository only. Related versions are not automatically interchangeable.

## Evidence and current state

README identifies this repository as the static GitHub Pages site for kushman.work.

README.md was inspected for project context (observed blob `9dea26be041a740ae2c33b9825635d249a555dd8`). Its existing statements are not new runtime verification.

## Handoff setup

- Task: shared Codex context across this chat and two computer checkouts.
- Owner of this documentation task: ChatGPT Codex session.
- Setup branch: `codex/shared-handoff-20260919`.
- Changes: AGENTS.md session-start/session-finish rules plus this status record; application code unchanged.
- Validation: checked availability of root instructions and status; preserved existing documents/history. No application runtime tests were performed for this documentation-only task.
- Delivery: check the setup pull request in GitHub for merge status. If these changes are on the remote default branch, they are integrated there; this does not establish deployment success or local computer synchronization.

## Unverified local work

Neither computer's checkout, uncommitted changes, unpushed commits, local paths, running tasks, nor separate Codex conversations has been inspected. Do not mark either machine synchronized based on these files alone.

## Next session

1. Read AGENTS.md and existing project instructions.
2. Inspect the local remote/branch and preserve pending work; fetch and safely integrate the shared default branch.
3. Record discovered unfinished work, its branch, actual validation, and next step here. Reconcile it with remote history before implementation.
4. At task completion, update this handoff and publish it through the existing repository workflow when authorized.

## Future handoff fields

Task / owner / branch:
Completed:
Validation actually performed:
Open issues / blockers:
Next step:
Delivery (local, pushed, merged, deployment verified):

---

## 2026-09-29 — Sniffari Phase 0 + Phase 1 (Claude Code, cloud session)

Task / owner / branch: Sniffari dog-walk route planner, new project in `sniffari/`. Claude Code cloud session. Branch `claude/loving-wozniak-aqkmrr` (draft PR against `main`).
Completed:
- Phase 0 plan with open questions: `sniffari/docs/PLAN.md`.
- Phase 1: Overpass tile fetch + IndexedDB cache, graph build, edge features (Flatbush), all factor functions + exclusions, profiles, edge scoring, Web Worker pipeline, MapLibre street-quality heatmap with a tap-to-inspect breakdown, synthetic fixture, `fixture:fetch` and `calibrate` scripts.
Validation actually performed: `npm test` (77 passing), `npm run typecheck`, `npm run build`; dev and production builds driven in headless Chromium on `?fixture=synthetic` (heatmap renders, inspector works on phone and desktop layouts).
Open issues / blockers:
- This environment's network policy blocks overpass-api.de, nominatim.openstreetmap.org and tiles.openfreemap.org, so live data, the real White Plains fixture and the basemap style were NOT verified.
- `sniffari/` sits inside the kushman.work Pages repo; merging to `main` would publish an unbuilt dev page at /sniffari/. Decide on a dedicated repo before merging.
- Brand artwork (app icon + logo) was shared in chat only; drop the PNGs into `sniffari/public/brand/`.
- Model decisions awaiting Mike: see PLAN.md §6.
Next step: locally, `cd sniffari && npm install && npm run fixture:fetch && npm run dev`, open `/?fixture=white-plains`, review the heatmap, answer PLAN.md §6, start filling `fixtures/ground-truth.json`. Phase 2 (loop routing) waits for go-ahead.
Delivery: pushed to the feature branch; not merged; not deployed.

### 2026-09-29 (later) — scoring changes from Mike's review
Completed: traffic veto (busy streets score low), terrain factor from Terrarium elevation tiles (worker fetch+cache, saved by `fixture:fetch`, decoded in `calibrate`), separately-mapped sidewalks rule, tertiary crossings, dog parks neutral with an opt-in toggle, grass rewards nearby green, new default "Everyday" profile. SPEC.md/PLAN.md updated with the decisions.
Validation: 94 tests passing, typecheck + build pass, synthetic fixture re-screenshotted (Main St now red). Elevation tiles (s3.amazonaws.com) not reachable from this environment — terrain verified only with synthetic slopes.
Next step: unchanged — run `npm run fixture:fetch` locally and review White Plains.

### 2026-09-29 (later) — "Optimize route in view"
Completed: A* router with busy-crossing node costs (only when going across a busy road), loop generator (16 bearings × 3 radii, two-waypoint triangles, reuse penalty, spur trimming, top-3 with <40% overlap), one-way "somewhere else" with alternatives, route scoring (length-weighted q, crossings blend, retrace/fit penalties, amenity bonus, why line, warnings), worker `plan` message, UI: floating Optimize button, walk length/pace/finish panel, end-point picking, route cards with breakdowns, routes drawn over a dimmed heatmap.
Validation: 103 tests passing; typecheck + build; both flows driven in headless Chromium on the synthetic fixture (loop and somewhere-else).
Open: not tried on real White Plains data (network-blocked here); GPS start untested in headless (falls back to the pin); POIs along routes not yet listed.

### 2026-09-30 — phone alpha prep + Mike's field notes
Completed: street scores follow the map view (auto-load on pan/zoom, circle = loaded area); locate-me button (GPS, IP fallback) + live position dot; address search button; long-press / right-click drops a pin with reverse-geocoded address → Start here / Finish here; "Somewhere else" opens a finish picker (tap, search, or crosshair); unnamed footways described from surroundings ("Sidewalk · Main Street", "Path in Cottage Green"); planning area = view ∪ start ∪ finish + margin; finish never snaps onto the start corner. Capacitor iOS project (`sniffari/ios`), location permission, placeholder icon, `npm run ios`, docs/IOS.md.
Validation: 107 tests; typecheck/build; flows driven in headless Chromium on the synthetic fixture. The iOS project was generated on Linux and has NOT been built in Xcode yet.
Next: on the Mac, `npm run ios` and Run on the iPhone (docs/IOS.md); TestFlight if the paid developer account is available.

### 2026-09-30 — route export + in-app navigation
Completed: "Open in Google Maps" (8 stopovers at the route's turns; close, not exact), "Apple Maps" for one-way walks (directions to the finish only — Apple's URLs take no stops), and in-app turn-by-turn ("Start walk"): instructions from street changes/turns, progress by projecting GPS onto the route (loop-safe), off-route warning, arrival, screen wake lock, map follows the walker. US units in navigation.
Validation: 115 tests; typecheck/build/cap sync; simulated GPS walk in headless Chromium through every turn, an off-route detour and arrival.
Open: real-device GPS behaviour and wake lock inside the iOS WebView untested.

### 2026-09-30 — first on-device run fixes
Mike ran the app on his iPhone: basemap OK, but no street colours, "Planning…" forever, radius not controllable, no haptics.
Fixed: streets only load once location is known and re-check coverage after each load (the first load was for downtown and never refreshed); walk circle = centre of the visible map, drag/pinch to move/resize, planning uses it; request timeouts with endpoint failover; stall watchdog; always-visible status pill with Retry/Cancel; Capacitor haptics (pin drop, route ready, turns, off-route, arrival); zoom sized for a 30-min walk.
Validation: 116 tests; simulated live flow in Chromium with a mocked Overpass (located → one load → routes).
Next priority from Mike: live location sharing between users (needs backend — decisions pending).

### 2026-09-30 — Pack: live walk sharing (Supabase)
Decisions (Mike): backend yes; Supabase; friends + friends-of-friends (strangers/redditors deferred for safety); paid Apple Developer account available; dogs are the only identity — no owner names.
Completed: migration (profiles=dogs, friendships via one-time invite codes, walks with audience friends|fof, device tokens, RLS), notify-walk Edge Function (APNs, "🐕 Ricky is walking" / "Ricky's walk ended"), client (email-code sign-in, dog name, invites, pack list, share selector per walk, live position with 150 m start/finish privacy zones, friends' live dots, push registration), AppDelegate + entitlements for push. Setup: sniffari/docs/SOCIAL.md.
Validation: 23 RLS/audience checks on a real Postgres 16 (supabase/tests/run.sh); 124 unit tests incl. APNs JWT signing; full pack flow in Chromium against a mocked Supabase (Luna's live dot, go live fof, insert/notify/end).
Not verified: a real Supabase project and real APNs delivery (need Mike's setup).

---

## 2026-11-19 — GoLive iOS app (Claude Code cloud session)

Task / owner / branch: New iOS app `GoLive/` (one-press YouTube live streaming). Owner: Claude Code cloud session. Branch: `claude/intelligent-mccarthy-ikawlj`.
Completed: SwiftUI app source, Xcode project (`GoLive/GoLive.xcodeproj`, HaishinKit 2.3.0 via SPM), `GoLive/run.sh` build+install script, `GoLive/README.md` setup guide, CI compile check (`.github/workflows/golive-build.yml`). The static site files are untouched.
Validation actually performed: unsigned iOS device build (`xcodebuild`, Xcode 26, macOS runner) succeeded at commit `1577db0` — workflow run 44431484409. The first run failed only because the runner used Xcode 16.4; HaishinKit 2.3.0 requires the iOS 26 SDK, so building needs Xcode 26+. Not run on a physical iPhone and not tested against a real YouTube channel from this session — no Mac or phone was attached.
Open issues / blockers: Needs the owner's Google Cloud OAuth client ID (iOS type, bundle ID `work.kushman.GoLive`) and a first on-device run; `run.sh` device/team auto-detection is untested on real hardware.
Next step: Follow `GoLive/README.md` on a Mac with the iPhone connected; report any on-device issue.
Delivery (local, pushed, merged, deployment verified): pushed to the branch above with a draft PR; not merged; nothing deployed.

### 2026-11-19 update — GoLive first on-device run

Completed: sign-in hardening and strict client-ID validation (commit `930fe0c`, CI build green). Owner created the Google Cloud project, enabled YouTube Data API v3, and made an iOS OAuth client; the OAuth app is in Testing mode with the owner as a test user (Google sign-in expires every 7 days until the app is published, which needs a homepage and privacy policy URL on the Branding page).
Validation actually performed: owner's Mac built, signed, installed, and launched the app on their iPhone via `GoLive/run.sh` (seen in their terminal output). Whether sign-in and an actual YouTube broadcast succeeded was reported only as "job well done" — not independently observed from this session.
Next step: set the Action Button (Settings → Action Button → Shortcut → GoLive → Go Live); decide whether to merge the draft PR; optionally publish the OAuth app to stop the weekly re-sign-in.
Delivery: pushed to `claude/intelligent-mccarthy-ikawlj`, draft PR open, not merged.

### 2026-11-20 update — stabilization on by default

Completed: `Stabilization` setting (Off / Steady / Smoother / Smoothest), default Steady = iOS 26 `.lowLatency`, falling back to `.standard` (chosen because cinematic modes buffer ~1 s of frames that would be lost if the phone is destroyed). `SyncGate` between mixer and RTMP stream keeps audio/video aligned under stabilization delay; an adversarial review found a pre-arm race (stale frame could set the video zero) — fixed by keeping the gate closed until armed.
Validation actually performed: CI compile only (see PR checks). Not run on device; which stabilization modes the iPhone 17 Pro supports at 720p/1080p is unverified (the app checks at runtime and steps down).
Next step: owner pulls and rebuilds; check a Smoother/Smoothest stream for lip sync.

### 2026-11-21 update — first verified live stream

Validation actually performed: owner streamed from the iPhone with the diagnostics build (`c64a3d7`); the app log showed YouTube "ingest active, health good", LIVE 7 s after start, 70 s of 1080p at ~30 fps / 6 Mbps, clean end. Replay appeared on the channel ("Processing will begin shortly"). On this phone the 1080p format offers `.standard` stabilization, not `.lowLatency`.
Completed since: in-app Diagnostics log + stream-health polling (`12ca45f`/`c64a3d7`); leftover empty broadcasts deleted on launch (`ed00331`). An "Upcoming" placeholder from an earlier interrupted start predates that tracking and must be deleted by hand once.
Open: the earlier "stuck at Upcoming" report did not reproduce; cause unknown (possibly checked before the ~7 s flip). Smoother/Smoothest lip-sync not yet checked on device.
Delivery: pushed; draft PR open; not merged.

### 2026-11-21 wrap-up — owner confirmed "works"

State: GoLive merged to `main` via never-nude/work#5 (squash) at the owner's request on 2026-11-21; app code as of `fe61cad`, CI green. Owner streamed live with this build and confirmed it works. Merging to `main` also publishes the `GoLive/` files through GitHub Pages (no secrets in them).
Shipped since first on-device run: stabilization setting (default Steady: iOS 26 `.lowLatency`, else `.standard`; on the owner's iPhone at 1080p the active mode logged as `.standard`); SyncGate for audio/video start alignment (closed until armed); full RTMP onMetaData restored by priming the stream with one pre-publish sample of each (`2f6e1b7`, adversarially verified against HaishinKit 2.3.0); in-app Diagnostics log + YouTube ingest health polling; deletion of empty leftover broadcasts on launch; run.sh refuses stale builds and has `--console`.
Findings: the owner's pull history (`Updating 930fe0c..12ca45f` at 7:16 PM local on 11-20) shows Live streams 7 and 8 were made by the pre-stabilization build; their replays sat in "Processing will begin shortly" exactly like stream 9 (new build). Research: nothing in YouTube docs ties replay processing to short/vertical/1080p streams or onMetaData; the app already sets the documented recipe for immediate replay (recordFromStart default true + enableDvr true). Treat "Processing" as a YouTube-side queue unless a replay is still unplayable after ~24 h or reports failed/terminated.
Environment: www.youtube.com was added to the "Storage Monitor" cloud environment's allowed hosts to read a video's oEmbed (watch pages hit Google's bot check from the cloud IP).
Open / next: re-check the 11-20 replays; if any stay stuck ~24 h, consider adding post-stream polling of videos.list (status, processingDetails) to Diagnostics. Optional ideas not built: keep streaming audio while the app is backgrounded/locked (needs background audio mode); save a local copy as backup. Merging the PR is the owner's call.
