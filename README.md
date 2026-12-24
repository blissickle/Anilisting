# Yoru — mobile-first anime web app

Yoru is a responsive, installable PWA. Its visual direction is a cinematic streaming-service layout inspired by familiar streaming-app patterns; it is not an exact copy of Netflix branding or proprietary interface assets.

## Features

- Mobile-first layout with bottom navigation for Home, Discover, My List and Watch History.
- AniList-powered trending/popular shelves, search, title details and artwork.
- Save/remove anime from My List (stored locally on the device/browser).
- Continue Watching shelf and Watch History with latest episode, total episode count when available, per-episode progress and last-watched date.
- Episode and audio-track selection (sub, dub, hard-sub).
- ZokoAnime iframe playback using its documented AniList embed endpoint, episode navigation, fullscreen, and playback-progress history where the provider emits progress events.
- PWA manifest, service worker and Android install prompt.

## Playback integration limits

Playback uses ZokoAnime’s documented `/stream/{source}/{id}/{episode}/{track}` iframe endpoint with the AniList ID. ZokoAnime owns the video controls inside the iframe. Its published embed documentation describes playback events but does not document parent-page play, pause, or seek commands; therefore the external play/pause and seek controls cannot honestly be presented as functional. Use the built-in controls inside the video for play, pause and seeking. Yoru listens for documented progress/completion events when available, records the latest episode, and passes the saved position back using the documented `time` parameter. Autoplay is disabled by default.

See the provider documentation: https://zokoanime.video/docs

## Run locally

Serve this folder over HTTP (service-worker/PWA installation requires HTTPS or localhost):

```bash
python -m http.server 8000
```

Open `http://localhost:8000`.

## Publish and install

Deploy the contents of this folder to an HTTPS static host (Netlify Drop, Cloudflare Pages or GitHub Pages). Open the resulting HTTPS URL in Chrome on Android and use **Install app** or Chrome's **Add to Home screen** option.

## Data and privacy

My List and Watch History are stored in localStorage on the current browser/device. They do not sync between devices and clearing browser storage removes them. AniList catalogue requests and ZokoAnime playback requests require internet access.

## Rights

Embedding a hosted player does not itself establish that every title is licensed for every territory or distribution method. Confirm the relevant rights and the embed provider's permitted use before public or commercial launch.


## Navigation update
Anime cards now open a dedicated full-screen title details page (not a popup). Selecting Watch opens a separate watch page with the embedded player and a full episode list underneath. Detail and watch routes use URL hashes, so browser back navigation works.
