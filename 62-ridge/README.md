# 62 · 🏔️ Ridge

A login screen where your **fingerprint turns into a mountain range**. Tap "Continue with fingerprint": the print fills with light, its lines curl into a ring, the ring gets a check, and then the same lines fly down, land as mountain ridges and the sun comes up. Real email and password fields, one HTML file, no libraries.

**Live demo:** https://sicscod.github.io/drops/62-ridge/

https://github.com/Sicscod/drops/raw/main/62-ridge/demo.mp4

## Change it without coding
```
https://sicscod.github.io/drops/62-ridge/?name=Delly
```
- `name`: who gets the "Good morning"

## Make it yours
1. Open [`index.html`](index.html) → **Download raw file** (it's the whole project, one file)
2. Edit the `CONFIG` block: app name, glow colour, the five mountain colours, how long the scan takes
3. The animation itself is the `unlock(t)` function right under it: change the timings there
4. This is only the interface. To log people in for real, call your own auth in the `touch` and `login` click handlers

---
More free code every day → **[@sicscod.drops](https://www.instagram.com/sicscod.drops/)** on Instagram & TikTok

← [All drops](https://sicscod.github.io/drops/)
