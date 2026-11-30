# AutoMining Windows development candidate — 1.2.32-miningsp.28 + Rev5 R2

**Review status: source import and integration qualification pending. Not a release.** This branch was created from main at `93158df1bd92d316457114a9c450fd1f8bbbd45e` (AutoMining 1.2.35). The local 1.2.32-miningsp development line is divergent, not a newer semantic version of main. The following describes the local candidate archives, not changes already present in this documentation-only commit.

## Candidate scope

- Windows-native EVEJS 261126.2 and Launcher V1; keep native mining, inventory, rewards, movement, docking and persistence authoritative.
- Preserve mining, hauling, fleet, boosting, drones, anomaly and PvE job modes, client HUD and localization; retain existing settings and state paths.
- No server core or SQLite schema replacements, no Playerbots or Multicore R1–R4 changes, no server saves or credentials.

## Cumulative patch notes

### Mining reliability and resource use
- Native repeating mining and approach propulsion cycles; reuse existing and pending target locks rather than stop/restart working modules.
- Respect successful manual laser deactivation until Resume or a ship/session change; other lasers continue. Server opt-out is retained.
- Failed activation backoff 2/4/8/16 seconds up to configurable 5–30-second cap (default 30). Reuse fitting snapshots during retries. Bounded Stop cleanup, only for automation-owned effects and locks.
- Skip unneeded ore normalization and belt searches, retain ore filters, target claims, mining drone assignment, crystals, compression, hauling and docking retries.
- Routine preferences/statistics save in RAM batches, default 60 seconds (60–600 configurable); critical trip checkpoints remain immediate. No new recurring disk writers.
- Preserve separate Mining SP compatibility and native mining settlement/replay protection. No duplicate SP award logic.

### PvE Phase 1 (.26)
- Optional explicit metadata EWAR prioritization, native raw-DPS compatible fallback ammunition, confirmed supply/capacitor retreat, docked ammunition recovery and opt-in verified resume.
- Five new flags default off: pveEwarPriority, pveSmartAmmo, pveSupplyRetreat, pveCapRetreat, pveRecoveryResume.
- Same-system public nullsec anomaly recovery only; bounded waits, native docking restrictions and manual defense precedence. No automatic purchases, repair API, resistance intelligence or mission recovery expansion.

### PvE Phase 2 (.27)
- Occupied-grid avoidance, bounded in-process site reservations, name allow/deny filters, new high-tier anomaly policies and optional bounded waiting for unvisited sites.
- Optional strict native completion confirmation; unknown state is not completion. This is experimental.
- New settings preserve legacy defaults. No cross-process reservations or multi-system anomaly rotation.

### PvE Phase 3 (.28)
- pveMissionChainLimit defaults to 0, range 0–10 additional missions. Only an already accepted, uniquely eligible ordinary Security combat mission from the same issuing station/system may follow successful native turn-in.
- Reuse the same job ID with a fresh nonce and route state; validate current ship, fitting, consumables, ownership, expiry and objective completion.
- Stop, stale callbacks, ambiguous missions and unconfirmed turn-in cannot authorize the next mission. Native turn-in timeout 60 seconds; chained departure timeout five minutes.
- No automatic request/accept/decline/share, new mission objective types, LP accounting or agent discovery.

### Scheduler Rev5 compatibility R2
- Two source changes: loader.js records GameStore hook installation only after successful registration, preserves three flushers and aggregate failures; partial optional combat/session exports remain retryable.
- lib/droneBay.js uses Set membership rather than repeated array scans; preserves order, duplicates and native stack/singleton quantities.
- Exact stock or reviewed storyline variant of native agentMissionRuntime.js accepted by the standalone hotfix guard. It does not install native mission code. The guard was reviewed before later Playerbots/core changes; do not bypass mismatches.

## Historical validation (not rerun on GitHub)
- .28 archive report: 641 passed, 23 failed, 6 skipped out of 670 Node test entries; same failing names on .27 baseline (633 passed, 23 failed, 6 skipped). Missing native fixture paths; not a clean full suite.
- .28 Python PvE client/deployment/readiness: 31 passed; HUD, nine-language and generated provider checks passed.
- Rev5 R2 isolated report: 54/54 passed, including hook retry, drone semantics and storyline coexistence; 91/91 checks on the reviewed reconstructed native baseline.
- Linux Node 22.16.0 fixture tests, not a Windows live-game qualification. Full native runtime, client, mixed mods and endurance still need verification.

## Merge gates
- [ ] Import the exact local source snapshot and verify archive/overlay hashes.
- [ ] Reconcile main 1.2.35 compatibility gates (261108.1, 261115.2, 261125.3, 261126.2); do not silently regress older supported versions.
- [ ] Review source diff, launcher descriptor/version identity, native fingerprint gates, and client preparation/cleanup. Keep a single active package.
- [ ] Re-run focused and complete suites with required native fixtures; distinguish baseline failures from regressions.
- [ ] Validate Windows Node 26, client build 3724492, mining SP, sustained mining, mission turn-in/chaining, shutdown and save recovery.
- [ ] Verify coexistence with the current Playerbots/Multicore stack, which was not covered by original Rev5 fingerprints.
- [ ] Review actual CPU/RAM/disk and overnight operation; no synthetic benchmark implies whole-server speedup.
- [ ] No automatic merge, tag, release, or CI/CD dispatch.

## Deployment
The local candidate is not automatically installable from this documentation branch. Do not deploy or merge until the source import and compatibility review are complete. Preserve user settings, client preparation receipts and _local/automining; stop Game/Market and clients before any upgrade. Roll back through the supported Launcher lifecycle rather than overwriting ownership files.
