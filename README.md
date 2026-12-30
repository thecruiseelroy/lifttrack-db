# LiftTrack Cloud Exercise & Workout Database

Live GitHub-backed data repository for the **LiftTrack** Android app (thin-shell architecture).

## Files
- `exercises.json` — **1537 pre-trained exercises** (joint anchor, motion plane, minimum ROM, eccentric gating, load, rest timer, aliases, and 3D MP4 demo video links).
- `programs.json` — **4 curated workout programs** synced straight into LiftTrack.
- `manifest.json` — Dataset version and counts.

## Live Editing
Edit `exercises.json` or `programs.json` directly on GitHub and tap **Sync** in LiftTrack on your phone or tablet — no APK rebuild required!

## Raw API Endpoints
- `https://raw.githubusercontent.com/thecruiseelroy/lifttrack-db/main/manifest.json`
- `https://raw.githubusercontent.com/thecruiseelroy/lifttrack-db/main/exercises.json`
- `https://raw.githubusercontent.com/thecruiseelroy/lifttrack-db/main/programs.json`

## Attribution
- Exercise metadata & 3D preview references: [MoveKit Exercise Database](https://github.com/movekit-dev/exercise-database) (CC BY 4.0)
- Additional exercise metadata & instructions: [Free Exercise DB](https://github.com/yuhonas/free-exercise-db) (Unlicense)
