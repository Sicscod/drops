# 59 · 🤷 Works on My Machine

Your laptop says **works ✓**. You hit **deploy 🚀**, the package drops into production and the server rack bursts into flames: **🔥 500 🔥 Internal Server Error**. "but it works on my machine 🤷". So you hit **docker build 🐳**: your whole laptop gets packed into a shipping container called `your-machine:latest`, a whale swims in, carries it down to prod, the fire goes out, the LEDs turn green and the screen says **works on prod ✓ (we ship your machine now)**. One HTML file, no libraries, everything drawn on a canvas (no images).

**Live demo:** https://sicscod.github.io/drops/59-works-on-my-machine/

https://github.com/Sicscod/drops/raw/main/59-works-on-my-machine/demo.mp4

## Change it without coding
```
https://sicscod.github.io/drops/59-works-on-my-machine/?app=my-app&error=503
```
- `app`: the name on the package you deploy
- `error`: the error production throws (default 500)
- `auto=1`: a cursor plays the whole thing by itself (good for screen recordings)

Tap the button (or press Enter) to deploy, then docker build, then start over.

## Make it yours
1. Open [`index.html`](index.html) → **Download raw file** (it's the whole project, one file)
2. Edit the `CONFIG` block: every label (the error, the excuse, the button text, the happy ending), the app name, sound
3. Publish for free: **Settings → Pages → main** (or drop the folder on Vercel)

---
More free code every day → **[@sicscod.drops](https://www.instagram.com/sicscod.drops/)** on Instagram & TikTok

← [All drops](https://sicscod.github.io/drops/)
