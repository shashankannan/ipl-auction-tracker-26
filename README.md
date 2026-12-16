# IPL 2027 Auction Live Tracker

A live, public tracker for the **TATA IPL 2027 Player Auction** (16 December 2026), built and run by **Shashank Kannan**. Every bid was logged by hand in real time from a private control room and pushed to viewers within a second.

**Live site:** https://shashankannan.github.io/ipl-auction-tracker-26/

## The auction in numbers

| | |
|---|---|
| Players sold | 68 |
| Unsold | 64 |
| Total spend | ₹223.25 Cr |
| Bids tracked | 1,058 |
| Biggest buy | Matheesha Pathirana, MI, ₹28 Cr (113 bids) |
| Audience | 329 unique visitors, peak of 48 watching at once |

All 68 sales (player, team and price) were checked against the official results on iplt20.com after the auction and matched exactly.

## What it does

- **Live tab:** the player on the block with IPL 2026 stats, every bid as it happens, SOLD / UNSOLD stamps, results feed and a set-by-set progress view.
- **Teams tab:** purse, slots and overseas slots for all 10 franchises, full squads with official retention values, and a "Pick your strongest 12" builder.
- **Analytics tab:** top buys by role and category, team intent, purse burn, bidding wars, price vs base, a team rivalry grid, underbidders and a bid-by-bid history for every player.
- **Share as image:** any card exports as a branded image in Story, Post, Square or Wide sizes.
- **Control room:** sign-in-protected bid logging with auto bid steps, manual steps, custom bids, late player additions, undo and data export.

## How it is built

- A single HTML page with plain JavaScript, hosted on GitHub Pages.
- Firebase Realtime Database for live sync, Google sign-in for the control room, and presence for the live viewer count.
- Player list, base prices and team purses taken from the official IPL 2027 auction list and iplt20.com, including the late changes announced on 15 December.
