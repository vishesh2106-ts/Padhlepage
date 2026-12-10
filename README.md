# padhlepage

A quiet, tablet-friendly study workspace. No accounts, shared rooms, cameras, or cloud sync.

## Features
- YouTube lecture player using the official IFrame Player API, with a personal queue and supported playback speeds.
- Personal tasks with priorities and completion/edit/delete controls.
- Study-time tracker driven by YouTube playback state, plus manual start/pause/stop.
- Independent focus/break timer.
- Procedural ambient sound mixer (rain, wind, soft synthesized piano, lo-fi tones, white noise) using Web Audio; no bundled copyrighted music or external audio URLs.
- Saved Google Meet shortcuts.
- Focus layout, three dark themes, and JSON export.

## Run
Open `index.html` in a modern browser or publish the repository with GitHub Pages. YouTube embeds require an internet connection. Audio begins only after a user presses Play, as required by browser autoplay policies.

## Data and limitations
Tasks, queue, preferences, saved meeting links, and accumulated study seconds are stored in this browser's localStorage. They are not synced across devices and are not backed up unless exported. There is no authentication or backend. Study tracking can only observe playback while this page is open; browser shutdown, device sleep, network interruptions, and other tabs can affect measurement. YouTube may show its own permitted player overlays and some videos disable embedding.

This build intentionally excludes all two-person/shared-room functionality, WebRTC, cameras, microphones, shared tasks, and parallel study mode.
