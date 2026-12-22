# Rank Overlay

A stream overlay card for Valorant: current rank, rank emblem, RR with a progress bar, last game RR, session record and your last few competitive results.

`index.html` is the studio where you set it up. `overlay.html` is the card on its own, which is what OBS loads.

## Using it

1. Get a free API key at https://api.henrikdev.xyz/dashboard (Discord sign-in).
2. Open the site, enter your Riot ID, tag, region and the key.
3. Press **Save & test**. It calls the API once and tells you whether it worked.
4. Pick a preset, scale, opacity and panel, and watch the preview. The three test buttons play a win, a loss and a rank up.
5. Press **Copy overlay URL** and paste it into OBS.

In OBS: add a **Browser** source, leave **Local file** unticked, paste the URL, and use the width and height the page shows you (460 x 250 at 100% scale). The page background is transparent.

**Download standalone file** builds a single HTML file with your details and look baked in, for OBS as a local file if the site is ever down.

## No account, no server

Everything runs in your browser. There is no backend and nothing is stored anywhere except your own browser's localStorage. Your key is only sent to the Riot stats API (`api.henrikdev.xyz`), and it lives in the overlay URL you give OBS.

## The API key

The key is sent in an `Authorization` header, not in the request address, so it stays out of request URLs and request logs. It is still inside the overlay URL, because the page is static and calls the API from the browser. Anyone who has that URL can use your key, so treat the URL itself as the secret: keep it out of public posts, public repos and shared scene collections.

## Notes

- Polls `api.henrikdev.xyz/valorant/v3/mmr/{region}/pc/{name}/{tag}` and `v2/mmr-history/{region}/pc/{name}/{tag}` every 60 seconds. Do not shorten that.
- The rank emblem comes from `media.valorant-api.com`. No key, no rate limit. If it cannot load (offline), the card hides it and looks the same as before.
- Session stats (last game RR, session net, win/loss) are kept in localStorage and reset after 12 hours idle. `?reset=1` clears them.
- If a poll fails, the card keeps the numbers it already has and shows nothing. The error line only appears while the card has no data at all, so a bad key or a rate limit never paints an error across a live stream.
- If the match history cannot be fetched, the pill row is dropped rather than showing stale numbers.
- Reduced motion is respected: with `prefers-reduced-motion: reduce` the animations are off.
- The font (Chakra Petch) is embedded, so the card works with no internet for fonts.
- The product name lives in one string: `const SITE` in `index.html`.

## URL parameters for `overlay.html`

`name`, `tag`, `region`, `hist` (1-5), `key`, `preset` (`card` / `strip` / `frame`), `scale` (0.5-1.6), `opacity` (0.2-1), `panel` (`on` / `off`). Also `?demo=1` for the placeholder card and `?test=win|loss|tier|quiet` for animation stills.
