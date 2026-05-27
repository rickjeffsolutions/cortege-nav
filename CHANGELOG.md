# CHANGELOG

All notable changes to CortègeNav will be noted here. I try to keep this updated but no promises.

---

## [2.4.1] - 2026-05-09

- Hotfix for the signal preemption request handler dropping packets when two or more escorts hit the same intersection window (#1337) — this was causing some really bad convoy splits and I'm honestly surprised no one caught it in staging
- Fixed a race condition in the cemetery booking sync that would occasionally double-book interment slots when the API response came back slower than ~800ms
- Minor fixes

---

## [2.4.0] - 2026-03-22

- Rewrote the municipal traffic feed ingestion layer to handle the new NTCIP feed format that three of the larger metro feeds quietly switched to without telling anyone (#892); rerouting mid-convoy should be noticeably more reliable now
- Added configurable buffer windows around interment appointment times so the rerouting engine won't suggest a faster route that still gets you there 4 minutes late
- Police escort schedule exports now include the secondary staging waypoints — dispatch kept having to add these manually which was a whole thing (#441)
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched the convoy vehicle tracker losing heartbeat on lead vehicles when cell handoff happened in known dead zones along the I-77 corridor; fallback now uses the last confirmed heading for up to 90 seconds before alerting
- Stabilized the preemption request queue under high load — was seeing dropped requests during large multi-hearse processions (7+ vehicles) on busy Saturdays
- Minor fixes

---

## [2.2.0] - 2025-08-14

- Initial support for multi-cemetery routing on the same day, which a few funeral home clients had been asking about for a while — the scheduling graph needed a pretty significant rework to handle transfer legs between interment sites (#788)
- Improved the escort officer handoff logic so late-joining police units get current convoy state immediately instead of waiting for the next full broadcast cycle
- Added a basic ops dashboard showing live convoy positions and preemption request status; it's not pretty but it works and everyone seems to like having it