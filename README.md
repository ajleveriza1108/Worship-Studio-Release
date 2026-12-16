# Worship Studio Releases

<!-- WS-RELEASE-NOTES:BEGIN -->
## Latest owner-test update: 0.15.38

# Worship Studio 0.15.38

OWNER PRERELEASE - no activation, not for commercial use.
Presentation and monitor reliability
- Retains 0.15.37 presentation corrections, HDMI routing and F7 lifecycle safeguards, lower-third and alert layout fixes.
- Adds offline Wheel of Names, winner history, optional logo and sound, and restores the underlying presentation when hidden.
- Keeps OBS music countdowns independent of general timers; retains hymn navigation and browser ESC fade-out.
Song editor
- Uniform 14 logical-pixel editing font preserves presentation markup. Enter and typing follow the caret through both scroll areas.
OBS preview recovery
- Retries discovery every five seconds. WebSocket screenshots continue until fresh camera frames arrive and return if camera frames stop.
- Optional existing FFmpeg DirectShow capture selects only OBS Virtual Camera on Windows. No new required dependency.
- Delivered frame rate is measured, not guaranteed. Windows OBS capture and physical HDMI smoke checks remain required.
- Signed owner-channel update only; no new installer or commercial licensing changes.

[View this release](https://github.com/ajleveriza1108/Worship-Studio-Release/releases/tag/owner-test-v0.15.38) | [Release history](https://github.com/ajleveriza1108/Worship-Studio-Release/releases)

<!-- WS-RELEASE-NOTES:END -->
