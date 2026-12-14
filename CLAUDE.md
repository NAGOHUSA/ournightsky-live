# Our Night Sky 24/7 live stream page

This repo IS the live stream. The Oracle Cloud server `ons-stream` (129.80.80.194, Ubuntu, Always Free A1)
pulls `main` every 2 minutes and shows `index.html` full-screen to YouTube.

## How to ship an update
1. Edit `index.html`, `supporters.js`, `meteors/meteors.js` or add media files.
2. **Bump `version.js`** (`window.ONS_BUILD='<new unix timestamp>'`). The page only reloads on the stream when this value changes.
3. Commit and push to `main`. It is live within ~2-3 minutes. No server login needed.

## Rules
- Never commit secrets. The YouTube stream key and the YouTube API key (`ytkey`) live only in `/etc/ons/stream.env` on the server.
- Page settings come from the URL query (`music`, `ytchan`, `ytkey`, `scene`, `mode`, ...), set in `PAGE_QUERY` on the server.
- Keep files under 50 MB each (GitHub limit 100 MB).
- `server/` holds the server scripts; changes to `server/run-stream.sh` are installed automatically and restart the stream.
- The page is 1920x1080, streamed at 1280x720, 24 fps, keyframe every 2 s. Heavy animations raise CPU (2 Arm cores).
