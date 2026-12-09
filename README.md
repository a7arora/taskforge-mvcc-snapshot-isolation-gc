# MVCC Snapshot Isolation and GC TaskForge Run

Standalone archive of the complete TaskForge run for `mvcc-snapshot-isolation-gc` (Stages A through J). This preserves the generated task and the full authoring, implementation, verification, solver-trial, judge, reviser, and experience-card records, including internal artifacts and agent traces.

The original run record is `run.json`. Stage I selected round 4 and recorded the outcome as `retained_best_verifiable`, with difficulty `easy`; the complete artifacts for all rounds are included. `ARTIFACT_INDEX.json` lists every original file with its byte size and SHA-256 digest.

## Download the complete archive

The 5.6 GB archive is attached to the `v1.0.0` GitHub release in five parts named `taskforge-run-part-aa` through `taskforge-run-part-ae`. Download all five parts, concatenate them in alphabetical order as `taskforge-mvcc-snapshot-isolation-gc.tar.gz`, verify the SHA-256 in `BUNDLE_SHA256SUMS.txt`, then extract it with `tar -xzf`. The extracted folder contains all 5,027 original run files plus this archive README and the artifact index.
