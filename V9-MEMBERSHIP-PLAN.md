# AYO CHORDS V9 — Member Profile & XP System

## Release safety
- Development branch: `v9-development`, created from `v8-development`.
- Do not modify `main` or publish to the live GitHub Pages URL during development.
- Preserve existing Firebase Auth users, public songs, chord images, Setlists, backup/restore, and offline caches.
- Use the existing Firebase Auth UID as the only member identity. Never identify a member by email, IP, or device.

## Thai membership levels
Thresholds are cumulative lifetime XP:
| Level | Thai display name | Minimum XP |
|---|---|---:|
| 1 | สมาชิกใหม่ | 0 |
| 2 | นักดนตรี | 50 |
| 3 | นักดนตรีมือโปร | 200 |
| 4 | นักดนตรีระดับสูง | 500 |
| 5 | ศิลปิน VIP | 1,000 |

Level is always derived from trusted XP total; do not store a client-editable level or trust a level value sent by the browser. Show current XP, next threshold, remaining XP, and progress percentage. At VIP show a completed progress state.

## XP earning policy (initial V9 defaults)
| Activity | XP | Award condition |
|---|---:|---|
| Add a song | +1 | A genuinely new song has successfully committed to Cloud |
| Create a Setlist | +1 | A genuinely new Setlist has successfully committed to Cloud |
| Active app use | +1 per 30 active minutes | Foreground app with authenticated user activity; maximum 4 XP per UTC day |
| Approved community participation | +1 | Only for a defined, verifiable contribution; do not award for likes or repeated taps |

Anti-abuse rules:
- No XP for duplicate songs, edits, failed writes, imports/migrations, retries, or offline-only pending writes.
- Each award has a deterministic unique event key, so retries cannot award twice.
- Active time counts only while the app is visible and the member is interacting; pause when hidden, idle, signed out, or offline. Persist short heartbeat/session segments safely; do not trust a single client-supplied duration.
- Daily cap for active-time XP is 4. Song and Setlist XP are separate and do not count toward this time cap.
- Never backfill XP for pre-existing songs or Setlists in the first release.
- Keep an auditable ledger with event type, target ID/day, points, server timestamp, and source metadata.

## Firestore data model
Keep the existing `users/{uid}` account namespace and add:
- `users/{uid}/membership/summary`
  - `xpTotal` (server-authoritative integer)
  - `levelId` (derived server-side)
  - `createdAt`, `updatedAt`
  - `activeMinutesToday` and `activeXpToday` only if needed for display; authoritative counters remain server-controlled.
- `users/{uid}/xp_events/{eventId}`
  - `type`: `song_created | setlist_created | active_time | community_contribution`
  - `targetId` or `activityDate`
  - `points`, `createdAt`, `metadata`
  - Document ID/event key is deterministic to enforce idempotency.
- `users/{uid}/activity_days/{YYYY-MM-DD}`
  - server-managed active seconds/minutes, awarded active XP, last heartbeat, updatedAt.
- Optional public profile projection, only if a member directory is added later:
  - displayName, photoURL, levelId, publicSince; never expose email or private account data.

Trusted award path:
1. Client completes an eligible action and calls a trusted backend endpoint/Cloud Function.
2. Backend verifies Firebase Auth UID, successful target document ownership/creation, duplicate constraints, and idempotency key.
3. Backend writes the XP event and updates summary in one transaction.
4. Client listens to the summary and ledger; UI never increments XP optimistically as authoritative state.
5. Firestore rules deny client writes to membership summary, XP events, and activity-day counters. Existing song and Setlist rules remain intact.

Important: this repository currently contains a static HTML/PWA client. The trusted backend/Cloud Functions deployment and Firebase rules must be added and tested before awarding real XP. Client-only scoring is not secure and must not ship.

## Screen flow
1. Header/profile entry: avatar or initials + Thai level label; tap opens profile.
2. Member profile:
   - Avatar and editable display name (photo upload only if supported by existing auth/profile flow).
   - Thai membership level and level-specific frame/border.
   - Total XP, progress bar, next level and remaining XP.
   - Statistics: songs contributed, Setlists created, active time.
   - Recent XP history with date, activity description, and points.
3. Level-up celebration:
   - Trigger only when server-confirmed level increases.
   - Show new Thai level, earned XP, subtle celebration animation, and new profile frame.
   - Do not replay on every app launch; store last acknowledged level transition.
4. Empty/loading/offline/error states:
   - Existing profile without membership data starts at สมาชิกใหม่ / 0 XP.
   - Offline shows last synced values and a clear pending/sync status; never award points offline.
   - Failed profile load offers retry without blocking existing song/Setlist features.

## Visual language
- Match current AYO CHORDS dark green/black and gold theme.
- Use Thai labels throughout membership UI.
- Give each level a distinct restrained accent/frame; keep the core app interface unchanged.

## Implementation and release gates
1. Add profile entry and responsive profile screen without changing existing song/Setlist flows.
2. Add trusted backend award functions and restrictive Firestore rules.
3. Add idempotent XP awards for successful song and Setlist creation.
4. Add active-time tracking with visibility/idle handling and 4 XP/day cap.
5. Add verified community-contribution event only after its eligible action is specified.
6. Test existing and new accounts, Google/Facebook/email auth, duplicate taps, retries, offline/online transitions, UTC day rollover, multiple devices, and concurrent awards.
7. Test iPhone Safari and Android Chrome.
8. Review security rules and backend logs; only then merge/release. Do not deploy V9 to the live URL until all gates pass.

## Current status
- `v9-development` branch created from `v8-development`.
- First profile UI stage implemented in `index.html`: profile tab, Firebase Auth display name/email/photo, and display-name editing through Firebase Auth.
- Service worker cache bumped to `ayo-chords-shell-v16` so the profile screen can be fetched as a new app shell.
- XP values shown in the profile are clearly marked as initial placeholders; no real XP is awarded yet.
- Backend/Cloud Functions, Firestore security rules for membership, XP ledger, active-time tracking, automated tests, and device testing remain pending.
- This is development-only. It has not been deployed to the live app.
