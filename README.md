# Rankframe

A rank card for your Valorant stream. It shows your rank emblem, your tier, RR out of 100 with a progress bar, the RR change from your last game and your current win or loss streak, sitting over the game in OBS.

Everything runs in your browser. No account, no server, nothing stored anywhere except your own browser.

## Use it

1. Get a free API key at https://api.henrikdev.xyz/dashboard (Discord sign-in).
2. Open the site, enter your Riot ID, tag, region and the key, then press **Save & test**. It calls the API once and tells you whether it worked.
3. Press **Copy overlay URL** and paste it into OBS.

Pick a preset, a theme, scale, opacity and panel while you are there, and use the three test buttons to watch a win, a loss and a rank up play in the preview before you go live. `dark` is the original look and stays the default; the theme you pick travels in the overlay URL, so OBS keeps it. A theme changes the card itself as well as its colours: `light` is a paper sheet with a hairline edge and a red letterhead line, `mono` is hard right angles inside one hairline frame with no glow, `tier` keeps the notch and draws a heavy border in your rank's colour, `quiet` drops the brackets for a soft rounded edge, `glass` is a frosted translucent pane with a circular orbiting medallion, `hud` uses a 4-corner chamfer with a blueprint grid and radar bay, `arcade` adds CRT scanlines and a double pixel bezel, `ribbon` uses a VCT-style broadcast slash with kinetic stripes and a skewed gold gauge, `dossier` is a warm classified file with a dog-ear corner and stamp animation, `orb` splits into a floating rank orb linked to the card body by an energy bridge, `chroma` frames the card with an animated iridescent border and foil sheen, and `terminal` styles the card as a dark IDE window with traffic-light dots, monospace prompt, and a blinking cursor. The card stays 400x182 in every theme, so the OBS numbers never change.

## In OBS

Add a **Browser** source, leave **Local file** unticked, paste the overlay URL, and use width `420`, height `202` at 100% scale. The page background is transparent, so it sits over the game.

If the site is ever down, **Download standalone file** builds one HTML file with your details and look inside it. Point a Browser source at that as a local file instead.

## Your key

Your key is saved in your own browser and it is inside the overlay URL you give OBS, in the part after the `#`. Browsers never send that part of a URL to a server, so loading the page does not carry the key to GitHub or into their request logs; the page uses it only for the call to the Riot stats API, where it travels as an `Authorization` header. But anyone who has that URL has your key: a link you paste, an OBS scene collection you export, or a copy of the page you download carries it with them. Treat the URL as the secret: don't post it, don't put it in a public repo, and don't put it in a shared scene collection.

## How it behaves

- Polls `api.henrikdev.xyz` every 60 seconds, using `v3/mmr` for your rank and `v2/mmr-history` for the last few results. Please don't shorten that.
- If a poll fails, the card keeps the numbers it already has and shows nothing. The error line only appears while the card has no data at all, so a bad key or a rate limit never paints an error across a live stream.
- If the match history cannot be fetched, the result row is dropped rather than showing stale numbers.
- Session stats reset after 12 hours idle. `?reset=1` clears them.
- Rank emblems come from `media.valorant-api.com`, which needs no key. If they cannot load, the card hides the emblem and looks the same as before.
- `prefers-reduced-motion` turns the animations off.
- The font is embedded, so the card does not need the internet for fonts.

## Overlay URL parameters

`name`, `tag`, `region`, `hist` (1-5), `key`, `preset` (`card`, `strip`, `frame`), `theme` (`dark`, `light`, `mono`, `tier`, `quiet`, `glass`, `hud`, `arcade`, `ribbon`, `dossier`, `orb`, `chroma`, `terminal`), `scale` (0.5-1.6), `opacity` (0.2-1), `panel` (`on`, `off`).

For development: `?demo=1` for the placeholder card, `?test=win|loss|tier|quiet` for animation stills, `?sample=Diamond 1` to render a sample rank.

## Files

- `index.html` - the studio: fields, presets, live preview, test buttons, copy URL, standalone download.
- `overlay.html` - the card alone, which is what OBS loads.
