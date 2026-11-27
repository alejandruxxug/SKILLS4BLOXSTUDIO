# What Roblox's homepage rewards (fact-checked 2026-11-23)

Shared reference for `roblox-thumbnail-iterator`, `game-mechanic`, `roblox-playtest`,
`roblox-game-init` and `roblox-art-pass`. Sources: Roblox Creator Hub
([Discovery](https://create.roblox.com/docs/discovery),
[Discovery FAQ](https://create.roblox.com/docs/discovery-faq),
[Thumbnails](https://create.roblox.com/docs/production/publishing/thumbnails),
[Kids and Select](https://create.roblox.com/docs/production/publishing/kids-and-select)), plus
creator videos the developer transcribed (marked **[creator]**: one developer's experience, an example, not
a rule). Roblox changes these often: re-check the pages before quoting a number to a developer.

## Why it matters
- The **Recommended for You** row on Home is where most Roblox traffic comes from (a creator video
  says "more than 90%" [creator]). Ads buy players only while you pay; this row sends new players
  for free every day.
- **A custom thumbnail is required.** "If your game only has a default thumbnail, it is not
  eligible" for homepage recommendations.

## The 8 signals (official), most important first
Averages **per player**, not totals, so a small game players love can beat a giant.

| # | Signal | Group | What it means in practice |
|---|---|---|---|
| 1 | **Play-through rate** | Most important | Of players who *see* the game on Home, how many play. = thumbnail + title |
| 2 | **First-play bounce rate** (negative) | Most important | Leaving in < 60 s counts against you; 61–180 s too. The fun starts in the first seconds |
| 3 | **Play days per user** | Most important | Unique days they play: Day 1, Day 2–7 (out of 6 days), Day 8–28. Give a reason to come back tomorrow |
| 4 | **Playtime per user** | Most important | Capped at **60 min per user, per game, per day**: 10 h of AFK farming counts like 1 h |
| 5 | **Intentional co-play days** | Important | Days they come back *with friends*: joining a friend, invites, private servers. Make it better with a friend |
| 6 | **Qualified play sessions** | Important | Real sessions only; misclicks and instant leaves are filtered. A lying thumbnail gets clicks, not sessions |
| 7 | **Spend days per user** | Important | On *how many days* they spend Robux, not how much: sell things people buy again |
| 8 | **Robux spent per user** | Important | Average per player (non-spenders count in the average) |

Money is not in the top group. Roblox's own advice on order: core gameplay and retention first,
then metadata accuracy, monetization only once retention is strong.

## Who counts
- **Only players who found the game through Recommended for You on Home** count. Players first
  acquired from ads, search, friends, social media (TikTok…), curation or notifications don't feed
  the ranking, even if they later return through Home.
- Those other sources **accelerate consideration** (Roblox tries the game on Home sooner); they
  don't score it.
- A temporary PTR dip is normal when impressions rise (new kinds of players see it).

## Honesty rules (they cost reach if broken)
- Thumbnails, titles and descriptions must reflect the real game. Mismatched metadata reduces
  exposure and causes bounces (signal 2).
- Original imagery only. Games that look "virtually indistinguishable" from others in title and
  visuals get reduced discovery; Roblox favours whoever added the unique metadata first.
- Reusing your own older thumbnail is fine.

## Thumbnails: the official specs
- 16:9, ideally **1920×1080**. jpg / png / gif / tga / bmp. Up to 10 images or videos per game page.
- Keep key text and shapes **off the bottom**: player-count metadata covers it.
- **Thumbnail personalization**: activate **2–5** thumbnails and Roblox runs a multi-armed bandit:
  each one goes to random players, then the winner for each player group gets more impressions
  while the others keep a little traffic. Roblox's tests: **+8.5 %** qualified play-through rate on
  average, some games +50 %. Keep several active instead of picking one winner; test new ones with
  major updates, then leave them alone until the next update.
- The **Thumbnail Performance** table (Creator Hub → Home Page tab, fills after a few hours) has,
  per thumbnail: impressions, qualified plays, average playtime, **qualified play-through rate**
  (qualified plays ÷ impressions) and the winning segment.
- Personalization uploads: under 3 MB, max 1920×1080. There is an experimental Open Cloud API for
  homepage thumbnail variants (create / update / list / delete per universe).
- Gameplay videos on the page: real footage only, no enhanced graphics, no voice-over, no lyrics,
  no "50 % off" claims. 3 video uploads a month.

## Opening a new game to under-16s (Kids & Select accounts)
- Accounts are split into Roblox Kids (5–8), Roblox Select (9–15) and standard (16+).
- A new game reaches Kids and Select only after an evaluation that needs **100 unique plays from
  highly engaged, age-checked players in the last 60 days** (the developer confirmed the drop to 100;
  older videos say 250). It's plays from engaged players, not concurrent players (CCU).
- Also needed: a creator in good standing, age verification + 2-step verification, a Minimal /
  Mild / Moderate (9+) maturity rating, and either a one-time refundable publishing fee per game or
  a Roblox Plus / Premium subscription at least 2 months old.
- An **expedited review** skips the engagement threshold for a one-time refundable **50,000 Robux**
  per game.
- So for a kids' game, the first job is real, engaged players (the right ad finds them); bots
  don't count.

## Creator lessons [creator] (examples, not rules)
- **Read at tile size.** A homepage tile is tiny on a phone. Realistic art, small details and no
  outline turn into a blur. It must read in half a second: 2–3 huge shapes, nothing small.
- **What wins at that size** (from ~500 top thumbnails): **one huge thing**, **a face you can
  read** (expression!), **3 giant words max** ("RUN", "NOOB", "PRO"), a **thick black outline**.
- **The game's real look**, not a cinematic render. If an AI draws a base/pet/map that isn't in
  the game, throw it away: a thumbnail must not lie.
- **AI is no excuse to be lazy.** One-line prompts produce generic, obviously-AI images. Work
  first: what does the game promise? Feed the AI real pieces (the real character, real items, real
  numbers) and long instructions (~700 words: what goes where, how big, the style). Or place the
  pieces yourself and let the AI only polish.
- **Volume per promise.** One creator made 36: 12 per promise (heist / surprise / noob→pro).
- **Test as ads, wait for the real number.** 3 campaigns, one per promise, same budget ($12/day
  each). CTR was 11 % after 2 hours, under 5 % two days later. Early numbers lie. The real result
  after ~200,000 views: 2 % → 4.7 %.
- **Clicks aren't players.** Out of 100 who saw the ad, < 1 played before *and* after. The
  thumbnail only brings people to the door; retention keeps them.
- **Start a game from a mechanic that already works** (merging, digging, pets) from a mobile,
  online or Roblox game, plus your own idea. Never clone a whole game.
- **One core fantasy** a kid really wants ("ride a rocket"). Title and thumbnail promise it; the
  **first 10 seconds** deliver it (7 s in, you're flying). No long tutorial first.
- **Mindset:** players aren't Robux machines. Make a game you'd want your little brother or sister
  to play; the Robux follow.
