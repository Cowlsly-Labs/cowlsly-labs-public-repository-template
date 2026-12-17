# Worklog

Record UTC timestamp, task, changed files, commit, tests executed/results, blockers, cost impact and next step. Do not record credentials.

- 2026-12-09 UTC: Added the owner-approved beach trio as the canonical README animation. Verified all 204 frames, a 20.4-second loop, and the Git blob checksum. The old GIF remains in history; no logos or runtime changed.
- 2026-12-13T11:28:22Z — Rebranding: Cowlsly Universal Palette Approved
  - Task: Owner approved Cowlsly Universal Palette; updated documentation
  - Changed files:
    - `Cowlsly Labs/Brand/Documentation/COWLSLY_UNIVERSAL_PALETTE.md` — Status changed from "Pending Owner Approval" to "Approved"; added hex values for Ivory Marble (#F5F0EB), Champagne Gold (#D4A843), Charcoal (#1A1A2E), Ruby (#C90016), Emerald (#00A86B)
  - Commit: a359796
  - Tests: N/A (documentation only)
  - Blockers: None
  - Next step: Apply palette to Sovereign_Vault (done), verdrone, verdrone-cred-inspect
- 2026-12-17T07:04Z — Consolidation: document the 6-vs-21 logo split on root and drop the transient signed manifest from the template
  - Task: README/BRAND-NOTES claimed "21 canonical brand assets" on root, but root holds only six owner-artwork logos; the other 15 were deliberately deleted on root by commit 13ad085 (redrawn SVGs/master/outlines/lockups) and exist only on brand/cowlsly-sweep-2. The tracked `.brand-tmp/manifest.txt` holds 21 pre-signed S3 URLs signed 2026-12-08T14:56Z with 3600s expiry (expired ~2026-12-08T15:56Z) and embeds signing key IDs.
  - Changed files:
    - `README.md` — Version 1.1.0 → 1.2.0, Updated date; the "canonical copy of the 21 brand assets" line now states the six owner-artwork logos on root and points to brand/cowlsly-sweep-2 for the full set; the structure block says "six owner-artwork logos … full 21-asset set on brand/cowlsly-sweep-2".
    - `BRAND-NOTES.md` — Added a "Root vs brand/cowlsly-sweep-2" section recording the six-on-root vs 21-on-sweep-2 split, that commit 13ad085 deliberately deleted the redrawn SVGs from root and they must not be restored, and that `.brand-tmp/manifest.txt` is a transient build aid that is intentionally not carried on root (signed URLs expire one hour after issue).
  - Commit: pending (attended run, awaiting commit/push)
  - Tests: Verified inventory — root `brand/logos` = 6 files; `origin/brand/cowlsly-sweep-2` = 21 files; `origin/root` and remote `b545510` in sync. No palette files touched: brand.css, COWLSLY_UNIVERSAL_PALETTE.md and document-presentation-v1.md already used the approved values with zero legacy hex.
  - Blockers: None
  - Next step: Commit and push; delete `.brand-tmp/manifest.txt` on brand/cowlsly-sweep-2 and point the workflow at the local `brand/logos` tree once the owner confirms the transient manifest is retired.
