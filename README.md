# TALK WITH THE FROGS

A dark chat app with servers, text channels, profiles (banners, bios, pronouns, statuses, IDs), an owner role with server settings, a live member list, typing indicators, friend requests and DMs. It also has a built-in game, **Bloxro**: a blocky 3D multiplayer obstacle course with chat bubbles and a leaderboard.

It also has **Sunday Night Misery** (`snm.js`), a rhythm battle game with story mode, freeplay, 11 original songs and server high scores. Songs are composed and played by code, so there are no audio files. Bloxro has unlockable cosmetics: hats, faces, shirts, back items, trails and pets.

Three more multiplayer 3D games share one engine (`arcade.js`): **Block Pond** (`pond.js`, build a shared block world), **Fruit Tides** (`tides.js`, islands, fruit powers and bosses) and **Last Frog Hopping** (`hop.js`, last one standing). They are original games: all names, characters, maps and art are made for this app.

- `index.html` — the whole app in one file.
- Opened on claude.ai as an artifact, it uses the artifact runtime for shared chat, presence, sign-in and uploads.
- Opened as a website (GitHub Pages), `web-backend.js` stands in for the claude.ai runtime and saves everything to **Nostr**, a free public network of relays. There's no account or server to set up:
  - Messages, profiles, server settings and friends are saved on the relays and cached in your browser.
  - The **first person to open the site becomes the 👑 owner**.
  - Your account is a secret login key kept in your browser. Back it up in **Settings → My account → Copy login key**, and use it to log in on another device.
  - DMs are end-to-end encrypted. Everything else is public on the relays.
  - Live presence and Bloxro multiplayer use short-lived Nostr events that relays don't store.

## Play it as a website (GitHub Pages)

1. Repo **Settings → General → Danger zone → Change visibility → Public**. GitHub Pages on a free account only works for public repos.
2. **Settings → Pages → Build and deployment → Source: Deploy from a branch**. Pick the branch with `index.html` and the `/ (root)` folder, then **Save**.
3. After about a minute, the site is live at `https://n38345159-dev.github.io/Twf/`.

Libraries are bundled in `vendor/` (three.js r128 and nostr-tools 2.26.1).

## App and download

- TALK WITH THE FROGS can be installed as an app (PWA): `manifest.webmanifest`, `sw.js` and `icons/`. In Chrome use the install icon in the address bar, or ⋮ → Cast, save and share → Install page as app.
- `frogs.html` is a single-file copy (the backend and Nostr library are inlined) for downloading. After changing the app, rebuild it with `python3 tools/build_single.py`.

## Owner and co-owners

- The owner can make someone a **Co-owner** from their profile card, or in Settings → Server settings → Roles. Co-owners get the owner's powers in chat and in the games, but they can't ban the owner or pick other co-owners.
- In Block Pond, Fruit Tides and Last Frog Hopping, the owner and co-owners have a **👑 Owner** button (or press O) with powers for themselves, one player or everyone.
