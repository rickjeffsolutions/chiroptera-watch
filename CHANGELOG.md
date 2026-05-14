# CHANGELOG

All notable changes to ChiropteraWatch are documented here.

---

## [2.4.1] - 2026-04-30

- Fixed a nasty edge case in the echolocation fingerprint classifier that was misidentifying *Tadarida brasiliensis* calls as *Perimyotis subflavus* under high-wind noise conditions (#441). Should've caught this earlier.
- Curtailment schedule export now correctly handles multi-turbine arrays where roost buffers overlap across adjacent wind roses — the old logic just picked one and silently dropped the other.
- Minor fixes.

---

## [2.4.0] - 2026-03-11

- Rewrote the NEPA packet generator from scratch. The old template engine was held together with string concatenation and regret. New version uses a proper document model and handles Section 7 consultation addenda without manual intervention (#892).
- Added support for EU Habitats Directive Annex IV species — specifically better handling for the *Rhinolophus* genus call profiles which were getting clipped during the FFT windowing step.
- Permitting portal push now retries with exponential backoff instead of just... failing quietly and hoping you noticed (#1337).
- Performance improvements.

---

## [2.3.2] - 2025-11-18

- Seasonal roost activity buffer calculations were off by one day at DST boundaries. Classic. Fixed (#1204).
- Improved call fingerprint confidence scoring — low-quality recordings from third-party detectors (looking at you, older Anabat units) no longer drag down the species classification accuracy metrics for the whole site survey.

---

## [2.2.0] - 2025-08-04

- First pass at the automated curtailment window scheduler. It works, mostly. Generates cut-in speed adjustments per turbine per night based on aggregated activity indices and nightly temperature curves. Took way longer than expected because bat activity data is *messy*.
- Ingestion pipeline now accepts raw Kaleidoscope `.kcs` exports in addition to the Wildlife Acoustics CSV format — got enough requests for this that it finally made the cut.
- Added a basic audit log so permit reviewers can trace exactly which detector files fed into a given filing packet. Regulators like paper trails.
- Bunch of dependency updates, nothing exciting.