<div align="center">

# ⚔️ Aethelgard — Two Games

<!-- visual:start -->
<p align="center">
  <img src="assets/readme/card.svg" alt="aethelgard-games — Two free Aethelgard browser games — a visual novel (The Books) and a role-playing game (Chronicles of Fate)." width="100%">
</p>
<!-- visual:end -->

[![License: PolyForm Noncommercial 1.0.0](https://img.shields.io/badge/license-PolyForm%20Noncommercial%201.0.0-2e7d32)](LICENSE)

**Two free browser games in one world — a visual novel and a fantasy RPG.**
No install, no account, no build step. Just open and play.

[![Landing page](https://img.shields.io/badge/🏰%20LANDING%20PAGE-drsamonline.github.io-6b1f2a)](https://drsamonline.github.io/aethelgard-games/)
[![All projects](https://img.shields.io/badge/All%20projects-drsamonline.github.io-2dd4bf)](https://drsamonline.github.io/)
[![Live demo](https://img.shields.io/badge/▶%20LIVE%20DEMO-play%20both%20games-b8860b)](https://drsamonline.github.io/aethelgard-games/play/)
[![The Books](https://img.shields.io/badge/📖%20The%20Books-visual%20novel-2dd4bf)](https://drsamonline.github.io/aethelgard-games/play/books/)
[![Chronicles](https://img.shields.io/badge/⚔️%20Chronicles-RPG-8b5cf6)](https://drsamonline.github.io/aethelgard-games/play/chronicles/)

**Landing page:** <https://drsamonline.github.io/aethelgard-games/> · **Live demo:** <https://drsamonline.github.io/aethelgard-games/play/>

**Download:** [The Books — Windows (.exe)](https://github.com/drsamonline/aethelgard-games/releases/latest/download/aethelgard-games-books-portable.exe) &nbsp;·&nbsp; [The Books — Android (.apk)](https://github.com/drsamonline/aethelgard-games/releases/latest/download/aethelgard-games-books.apk) &nbsp;·&nbsp; [Chronicles — Windows (.exe)](https://github.com/drsamonline/aethelgard-games/releases/latest/download/aethelgard-games-chronicles-portable.exe) &nbsp;·&nbsp; [Chronicles — Android (.apk)](https://github.com/drsamonline/aethelgard-games/releases/latest/download/aethelgard-games-chronicles.apk)

*Created by [Dr. Sohil Momin](https://github.com/drsamonline).*

</div>

---

<!-- shot:start -->

![Screenshot](docs/shot.png)

<!-- shot:end -->

## ▶️ Play

| | Game | What it is | Play |
|---|---|---|---|
| 📖 | **Aethelgard — The Books** | A visual novel in three books. A soldier who will not stop, a healer who was left to burn, and the Mire between them. **36 chapters · 7 endings.** Every choice moves four hidden counters; the ending is their *shape*, not a score. | **[▶ Read the story](https://drsamonline.github.io/aethelgard-games/play/books/)** |
| ⚔️ | **Aethelgard: Chronicles of Fate** | A deep, single-player fantasy RPG. **8 classes · 8 races · 2 full campaigns** (the hero's *Chronicles* and the villain's *The Crown's Shadow*), crafting, settlement building, an underworld of crime, an endless dungeon, and a wiki you can hover. Installable as an offline app. | **[▶ Enter the world](https://drsamonline.github.io/aethelgard-games/play/chronicles/)** |

Both are plain HTML, CSS and JavaScript — no server, no framework, no dependencies. They work offline once loaded.

## 🗂️ What's in this repo

This is a **deployment repo**: it holds the built, playable copies of both games so GitHub Pages can serve them.

```
index.html        the landing page that links to both games
books/            Aethelgard — The Books      (visual novel)
chronicles/       Aethelgard: Chronicles of Fate (RPG)
.nojekyll         tells GitHub Pages to serve the files as-is
```

Each game folder is a complete, self-contained static site — you can copy `books/` or `chronicles/` anywhere and serve it.

## 🧱 The engines

Both games are built on small, dependency-free engines, released on their own so you can build something else with them:

| Engine | Powers | Repository |
|---|---|---|
| **Saga** — a visual-novel engine | *The Books* | [drsamonline/AethelgardVN](https://github.com/drsamonline/AethelgardVN) |
| **Aethelgard** — a browser RPG engine | *Chronicles of Fate* | [drsamonline/Aethelgard-Engine](https://github.com/drsamonline/Aethelgard-Engine) |

## 🛠️ Run locally

Each game reads its own files over `http`, so serve the folder — opening `index.html` by double-click will not work in most browsers.

```bash
git clone https://github.com/drsamonline/aethelgard-games.git
cd aethelgard-games

# the visual novel
python3 -m http.server 8000 --directory books
#   → http://localhost:8000

# the RPG
python3 -m http.server 8001 --directory chronicles
#   → http://localhost:8001
```

## 📜 Licence

| what | licence |
|---|---|
| Both engines — code, stylesheet, tools, mod system | **MIT** — open source; fork it and build your own game |
| The *Aethelgard* story, characters, scene scripts and artwork | © Dr. Sohil Momin, **all rights reserved** — free to play, free to make and share mods; not for resale |

**Free to play. Free to mod.** Play both games for nothing, and write and share
your own mods. The story, characters and artwork stay © Dr. Sohil Momin —
please don't sell them or present them as your own. The engines are open source
(MIT), and anything you build with them is yours.

The engines live in their own repos:
[saga-vn-engine](https://github.com/drsamonline/saga-vn-engine) (visual novel) and
[aethelgard-rpg-engine](https://github.com/drsamonline/aethelgard-rpg-engine) (RPG).

<div align="center">

*If Aethelgard entertains you, star the repo ⭐ — it helps other adventurers find it.*

</div>

## Support

<img src="docs/assets/support-portrait.jpg" width="72" height="72" alt="Dr. Sohil Momin" align="left" style="border-radius:50%;margin-right:1rem">

Free, offline, accountless — and staying that way. If it earned its keep:

| | |
|---|---|
| UPI (India) | `drsohilboi@ybl` — payee Dr. Sohil Momin, open amount, or scan [the QR](docs/assets/upi-qr.svg) |
| GitHub Sponsors | [github.com/sponsors/drsamonline](https://github.com/sponsors/drsamonline) |
| Ko-fi | [ko-fi.com/matneo](https://ko-fi.com/matneo) |
| PayPal | [paypal.me/drsohilmomin](https://paypal.me/drsohilmomin?locale.x=en_GB&country.x=IN) |
| My books | [Amazon author store](https://www.amazon.com/stores/author/B08ZT331LY/allbooks?ccs_id=aed72b9f-71d9-41dc-adee-e9368a317acc) |
| More apps | [drsamonline.github.io](https://drsamonline.github.io/) |
| Email | [sohilmomin2000@gmail.com](mailto:sohilmomin2000@gmail.com) |

Nothing is gated behind it: no accounts, no tracking, no network requests.