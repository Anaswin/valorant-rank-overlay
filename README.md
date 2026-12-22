# Valorant rank overlay

A stream overlay card that shows your current Riot rank, RR, last-game RR change and session stats.
Setup page at the root, OBS overlay at `overlay.html`.

- `index.html` - setup screen: Riot ID, tag, region, HenrikDev API key. Saves in the browser, shows a live preview, copies the overlay URL, and can download a standalone copy of the overlay with your details baked in.
- `overlay.html` - the card only. Reads `?name=&tag=&region=&key=` from the URL, then falls back to values saved in the browser, then to demo data.

## OBS

1. Add a **Browser** source.
2. Leave **Local file** unticked and paste the overlay URL.
3. Width `460`, height `220`.
4. Scale it down in the scene (60% is about right at 1080p) and position it.

The page background is transparent, so it sits over the game.

## The API key

The key travels in the overlay URL, because the page is static and calls the API from the browser. Anyone who has that URL can use your key. Keep the URL out of public posts, public repos and shared scene collections.

Get a key at https://api.henrikdev.xyz/dashboard (free, Discord sign-in).

## Notes

- Polls `api.henrikdev.xyz/valorant/v3/mmr/{region}/pc/{name}/{tag}` every 60 seconds. Do not shorten that.
- Session stats (last game RR, session net, win/loss) are kept in localStorage and reset after 12 hours idle.
- `?reset=1` clears them.
- Reduced motion is respected: with `prefers-reduced-motion: reduce` the animations are off.
- Font (Chakra Petch) is embedded, so the card works with no internet for fonts.
