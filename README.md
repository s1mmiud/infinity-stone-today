# 💎 Your Infinity Stone Today

An 8-bit daily fortune site for Marvel fans. Type your name, snap the gauntlet, and the universe hands you an Infinity Stone, a fortune, and a pixel hero sidekick for the day.

**▶ Play it: [infinity-stone-today.vercel.app](https://infinity-stone-today.vercel.app)**

## What it does

- **One stone per day.** Your name and today's date pick your stone, so you get the same result all day and a new one tomorrow. Compare with your friends.
- **A fortune, a power level, a lucky snack, and something to avoid.**
- **A hero sidekick.** Each stone comes with a pixel hero who jumps up and says something. Tap any hero on the stage to make them talk.
- **Retro feel.** Pixel fonts, CRT scanlines, a spinning portal, a "SNAP!" burst, and 8-bit sounds made in the browser.
- **Share button.** Sends your result to friends, or copies it on desktop.

## How it's built

It's one file, [`index.html`](index.html), with plain HTML, CSS and JavaScript. There's no build step and nothing to install.

- The hero sprites are drawn in code as text grids in `SPRITES`, where each letter is a colour from `PAL`.
- Fortunes, hero names and quips live in the `STONES` list. Snacks and "avoid" items are in `SNACKS` and `AVOIDS`.

## Make your own version

1. Fork or download this repo.
2. Open `index.html` in a browser. That's it.
3. Edit the `STONES` list to add your own fortunes and inside jokes.
4. Deploy free on [Vercel](https://vercel.com): import the repo and leave every setting as it is.

## Disclaimer

This is a fan-made project just for fun. It isn't affiliated with or endorsed by Marvel or Disney. All the pixel art is original.
