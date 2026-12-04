# TV Indonesia Hub

A lightweight, mobile-first directory for watching Indonesian television through broadcaster and platform destinations.

## Current build

- SCTV-first landing experience with a searchable multi-channel directory.
- Broadcaster/provider destinations are opened in a separate browser tab. Channels without a confirmed individual URL are directed to Vidio's live-channel directory, not represented as a dedicated channel stream.
- Current directory entries: SCTV, Indosiar, TVRI Nasional/World, Kompas TV, Metro TV, tvOne, CNN Indonesia, CNBC Indonesia, Trans TV, Trans7, iNews, RCTI, MNCTV, GTV, ANTV, NET., Moji, BTV, Garuda TV, Nusantara TV, JakTV, and RTV (23 entries).
- HLS.js / native HLS test player for HTTPS `.m3u8` sources supplied by the rights holder or an authorized provider.
- URL validation requires HTTPS and a `.m3u8` path.
- Responsive layout and low-dependency UI intended for Android browsers.

## Playback status

**SCTV in-page integration now loads the broadcaster's own player-only page inside the hub.** The official page is indexed with `player_only=true`, but this environment cannot verify browser framing or actual playback. If SCTV sends anti-framing headers or requires a browser session, the iframe may remain blank; the official-site fallback remains available. No direct SCTV HLS endpoint has been connected.

The HLS player is a technical integration point only. A stream must be supplied by the provider/rightsholder, allow browser playback and CORS, and be tested on the target device.

## Catch-up / replay

Vidio documents Catch Up availability for SCTV and other selected channels. Users must choose the program/time on Vidio. This project does not yet have an authorized replay schedule API or embedded replay playback.

- SCTV on Vidio: https://www.vidio.com/live/204-sctv-tv-stream
- Vidio Catch Up guide: https://support.vidio.com/support/solutions/articles/43000703205-bagaimana-cara-menonton-tayangan-ulang-livestreaming-atau-catch-up-

Vidio's published terms require prior written approval for embedding its content on another website or app. Until that approval and integration method are provided, the project links to Vidio rather than embedding or extracting its player.

## Run

Open `index.html` in a modern browser. For production, serve it over HTTPS. HLS.js is loaded from jsDelivr.

## Next integration requirements

1. Verify the official SCTV player-only iframe on Android Chrome; if framing is blocked, request the broadcaster's approved embed/API or authorized HLS endpoint.
2. Written approval for any third-party player embedding where required.
3. Android Chrome playback test using the provider's test stream and CORS configuration.
4. Authorized Catch Up schedule/API access before adding date/time replay controls.
5. Confirm each additional channel's official endpoint and access conditions before claiming in-page playback.

## Design credit

The interface direction follows Unslop principles. Unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed under CC BY 4.0.
