# TV Indonesia Hub

SCTV-first personal TV web hub.

## Current implementation

- Responsive dark interface designed for Android and desktop.
- SCTV is the first channel in the interface.
- Official SCTV and Vidio destinations are linked as provider-hosted playback options.
- HTML5/HLS.js player can test an HTTPS HLS URL supplied by the project owner, where that source is authorized for web playback and permits browser access (CORS).
- No private stream discovery, token extraction, cookie reuse, DRM circumvention, or access-control bypass is implemented.

## SCTV integration status

The public official SCTV live page is available at https://www.sctv.co.id/live-streaming. A public, verified direct HLS endpoint or supported third-party embed/API has not yet been established. The website therefore does not claim that SCTV is already playing inside its own player.

Vidio's current published terms state that embedding Vidio content on another website or app requires prior written approval. Use the Vidio-hosted page unless the required integration permission/access is provided: https://support.vidio.com/support/solutions/articles/43000689191-syarat-ketentuan-vidio

Vidio documents Catch Up support for SCTV, but the available replay schedule and playback are controlled by the provider: https://support.vidio.com/support/solutions/articles/43000703205-bagaimana-cara-menonton-tayangan-ulang-livestreaming-atau-catch-up-

## Run

Open `index.html` in a modern browser. For production, serve it over HTTPS. The HLS.js library is loaded from jsDelivr.

## Next steps

1. Obtain the provider-approved SCTV web integration method (official embed/API or an authorized HLS source with required CORS settings).
2. Test playback on Android Chrome and desktop browsers.
3. Add the provider's authorized replay schedule/API and date/time selection.
4. Add further channels only after their sources and playback rights are confirmed.

## Design credit

The interface direction follows Unslop principles. Unslop by Damir Sokolovsky ([@heydamir](https://x.com/heydamir)), licensed under CC BY 4.0.
