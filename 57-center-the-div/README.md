# 57 · 😩 Center the Div

A little pink `<div>` with googly eyes and one job: sit in the middle of its parent. You try `margin: auto;` and it only centres left-right. You try `vertical-align: middle;` and it does absolutely nothing (it just shrugs). You try `position: absolute; top: 50%; left: 50%;` and now its **corner** is centred, the rest of it isn't. Then `display: grid; place-items: center;` and it snaps right into the middle, the whole box turns green, confetti, "CENTERED ✓, only took 4 hours". One HTML file, no libraries, everything drawn on a canvas (no images).

**Live demo:** https://sicscod.github.io/drops/57-center-the-div/

https://github.com/Sicscod/drops/raw/main/57-center-the-div/demo.mp4

## Change it without coding
```
https://sicscod.github.io/drops/57-center-the-div/?hue=200&hours=12
```
- `hue`: the colour of the div, 0–360 (e.g. `?hue=200` blue, `?hue=140` green)
- `hours`: how long it "only took" (default 4)
- `auto=1`: a cursor plays the whole thing by itself (good for screen recordings)

Tap the button (or press Enter) to try the next fix, and once more to start over.

## Make it yours
1. Open [`index.html`](index.html) → **Download raw file** (it's the whole project, one file)
2. Edit the `CONFIG` block: add your own failed fixes to `fixes` (the CSS lines, where the div goes, the message), the colour, the button text, sound
3. Publish for free: **Settings → Pages → main** (or drop the folder on Vercel)

---
More free code every day → **[@sicscod.drops](https://www.instagram.com/sicscod.drops/)** on Instagram & TikTok

← [All drops](https://sicscod.github.io/drops/)
