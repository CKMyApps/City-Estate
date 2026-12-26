CITY ESTATE — WEB BUILD 0.9.4 (release candidate)
Created by Christos A. Kazantzoglou • CK My Apps

Play online: https://city-estate.ckmyapps-cityestate.workers.dev/
Offline play: extract the archive and open index.html in a modern browser.
Keep menu.mp3, menu-bg.webp, donate.webp and ckmyapps.png beside index.html.

Two original 32-space boards: New York (USD) and Athens (EUR).
2–4 players, local multiplayer or computer opponents (Easy / Normal / Hard).
Classic: last solvent player wins. Quick: highest net worth after 15 rounds.
20 chance cards, title deeds, property upgrades, mortgages, auction bidding,
cash/property trade offers, four original tokens and wallet denominations.
Trade offers support one unbuilt, unmortgaged property per side plus cash.
Original 18-second generated jazz menu audio, independently switchable SFX.
Browser autoplay restrictions require first interaction before music plays.
Five local save slots; game settings and statistics are stored locally.
Online: private invite codes, named players, reconnect using saved seat token,
presence estimate, voluntary surrender and host-started rematch.
Online state is authoritative on Cloudflare Durable Objects; no live chat.
A disconnected player is not automatically forfeited; they may reconnect.
Online rooms expire after seven days of no game-state changes.
No real-money transactions; displayed notes are game currency only.

Server source: server/worker.mjs, server/engine.mjs (mirrored in index.html).
Cloudflare Worker module deployment uses index.html, logo/QR, menu-bg.webp and menu.mp3
as binary/text modules and a ROOMS Durable Object binding (EstateRoom).
Tests: node server/test.mjs
Verified: room lifecycle, authorization, revision checks, purchase, detention,
names, quick game, surrender, rematch; 30 simulated complete Quick games across
two boards and three difficulty levels. Live menu, roll, auction, deed rendering
smoke-tested in desktop browser. Full multi-device/mobile and long Classic
sessions have not been exhaustively tested.

0.9.1: Clean main menu, centered donation action, original city panorama background.

0.9.2: Installable PWA via supported browsers. Use Settings → Install City Estate,
or the browser's installation menu. iOS: Safari → Share → Add to Home Screen.
Local games work offline after the first successful online cache installation.
Online multiplayer requires internet. Service worker excludes game API requests.
Install requires HTTPS and a compatible browser; file:// direct play remains
available but is not installable. PWA assets: manifest.webmanifest, sw.js,
icon-192.png, icon-512.png, icon-maskable.png, apple-touch-icon.png.

0.9.3: CK My Apps emblem displayed alongside the brand in the header.

0.9.4: Warm forest-green and brass main menu with clear game/action hierarchy and existing City Estate emblem.
