---
name: roblox-thumbnail-iterator
description: >
  Grow a Roblox game's thumbnails by evolution: take the current best thumbnail (the winner in
  Roblox's Thumbnail Performance table or an ad test), work out WHY it wins, breed a generation
  of new variants from it (one change each, grouped by the game's promises, built from real game
  pieces, never lying about the game), check every one at real homepage-tile size, let the
  developer shortlist, test them (thumbnail personalization 2–5 active, or ads per promise with
  equal budgets), wait for the stable number, judge on qualified plays not just clicks, log the
  results, and make the winner the parent of the next generation. Grounded in Roblox's official
  homepage signals (references/roblox-discovery.md). Use this whenever the user wants a new,
  better, or more clickable thumbnail or game icon, wants thumbnail variants or A/B tests, asks
  why their click-through / play-through rate is low, says "the best thumbnail creates new
  versions", or wants to iterate on thumbnails, even if they never say "iterator". Not for
  in-game art (roblox-art-pass) or retention problems inside the game (roblox-playtest).
---

# Roblox thumbnail iterator

The idea: **the best thumbnail is the parent of the next ones.** Every round starts from the
current winner, makes a generation of children that each change one thing, tests them, and the new
winner becomes the next parent. Over a few generations the thumbnail climbs instead of being
redrawn from scratch each time.

Read `references/roblox-discovery.md` once per session. It holds the fact-checked rules this skill
leans on: play-through rate is the #1 homepage signal, a default thumbnail is never recommended,
only Home-acquired players count, personalization runs 2–5 thumbnails, the honesty rules. Facts
marked [creator] there are one developer's experience: use them as starting points, not laws.

## 0. Ground yourself

Find, quickly:
- **The game's promise(s).** The core fantasy a kid wants ("ride a rocket", "steal the egg while
  the guardian sleeps", "noob → pro"). Look in the hub / Game Design notes. If there's none, ask
  (one `AskUserQuestion` round): what does a player get to *do* in the first 10 seconds? Usually
  2–3 promises.
- **The real pieces.** Actual characters, monsters, items, UI numbers and the game's real look:
  Studio screenshots (`screen_capture`), approved art in the Style Guide / Figma ✅ Approved,
  existing renders. The thumbnail is built from these.
- **The style.** Palette, fonts, outline rules from the Style Guide. The thumbnail must look like
  the game it opens.
- **The current winner(s) and their numbers.** Ask for (or read, if they pasted it) the Thumbnail
  Performance table: impressions, qualified plays, average playtime, qualified PTR per thumbnail.
  Or ad CTR + plays per campaign. No numbers yet (new game) → generation 0: the "parent" is the
  promise itself.
- **The lineage log** (`docs/Art/Thumbnails/Thumbnails – log.md` or wherever the project keeps
  art logs). Create it on the first run.

## 1. Read the winner: why does it win?

Score the parent against the tile checklist (and say which items it already nails):

| Check | Pass when |
|---|---|
| **Half-second read** | At real tile size (see §3) you can say what it is in half a second |
| **One huge thing** | One subject fills ~40–60 % of the frame; 2–3 big shapes total, nothing small matters |
| **A face** | A readable face with a clear expression (fear, smug, shock) when the game has one |
| **Words** | 0–3 giant words, thick, outlined; never a sentence |
| **Outline + contrast** | Thick dark outline on the subject; subject vs background contrast holds in greyscale |
| **Honest** | Every element exists in the game, in the game's real look |
| **Safe area** | Nothing important in the bottom ~15 % (player-count metadata covers it) |
| **Unique** | Doesn't look like the top games in its genre side by side |

Then name the **genes**: the 3–5 things that probably make it win (the subject, the expression,
the color split, the word, the camera angle). Children keep most genes and mutate one.

## 2. Breed a generation

Plan the generation as a table first and show it to the developer before drawing:

| # | Promise | Parent | What changes (one axis) | Kept genes |
|---|---|---|---|---|
| G2-01 | heist | G1-04 | the word: "STEAL" → "RUN" | guardian face, gold egg, red/teal split |

- **Mutation axes** (one per child): the hook/moment shown, subject pose or expression, the words
  (or none), colors / background, camera angle and crop, the secondary element, outline weight.
- **Mix:** ~70 % close children of the winner (one change each), ~20 % crossovers (the winner's
  genes + the best idea from the runner-up), ~10 % wildcards from a promise that isn't winning yet,
  so the search doesn't get stuck.
- **Volume:** for ads testing, ~6–12 per promise; for personalization only, 4–8 total is plenty
  (only 2–5 go live).
- **How to make them** (route like `roblox-art-pass`): place real pieces yourself (Studio
  screenshot with a posed scene / Blender render of the real models / Figma composition), then
  polish. When an AI image tool is used, never a one-line prompt: give it the real pieces as
  references and a long brief (~700 words: what goes where, how big, the style, the outline, the
  words, what NOT to add). Keep each child's brief next to the image so the next generation can
  reuse it.
- **Trash anything that lies.** If the AI invents a base, pet, map or effect that isn't in the
  game, it's out, however good it looks. Lying thumbnails win clicks and lose bounce rate and
  sessions, which are ranked higher.
- Export 1920×1080 PNG, under 3 MB.

## 3. Check at real size

Make one **contact sheet** (an HTML page or PNG): every child at three sizes: full, a phone
homepage tile (~150–180 px wide), and a tiny ~100 px one, plus a greyscale tile. Put the parent
in the corner for comparison. Squint test: anything unreadable at tile size is fixed or cut before
the developer sees it. Note each child's checklist misses in one line.

## 4. The developer picks

Show the contact sheet (the project's review board: Figma 🧪 Reviews, or open the HTML in the
browser) and ask one grouped question: which 2–5 go live (personalization) or into the ad test.
Recommend a pick with one line of why. Their answer, in their words, goes in the log.

## 5. Test

**Uploading thumbnails or starting ads is public and may cost money: confirm with the developer
first**, every time. Two routes:

- **Thumbnail personalization (free, the default).** Keep 2–5 active (the parent stays active as
  the control). Roblox's bandit sends each one to random players, then favours each group's
  winner. Read the Thumbnail Performance table after a few days of traffic. Decide on **qualified
  play-through rate**, then check **average playtime** (a thumbnail whose players bounce is a
  liar). The developer uploads in Creator Hub unless an Open Cloud key with the (experimental)
  thumbnail scope is set up.
- **Ads (paid, faster, for new games with little Home traffic).** One campaign per promise, same
  budget each, same audience. Don't read the first hours: early CTR is inflated (one creator saw
  11 % at 2 h, < 5 % two days later, 4.7 % final after ~200k views). Wait for a stable number over
  days and a big sample. Compare CTR **and** plays per 100 impressions: more clicks with the same
  plays means the thumbnail is fine and the game's first minute is the problem (hand that to
  `roblox-playtest` / retention work). Ad players don't feed the homepage ranking; they only get
  Roblox to try the game on Home sooner.

## 6. Log and promote

Append to the lineage log:

| Gen | Id | Parent | Change | Promise | Impressions | Qualified PTR / CTR | Avg playtime | Verdict |
|---|---|---|---|---|---|---|---|---|

- The winner becomes the **parent** of the next generation. Write down which genes it carries.
- Keep the runner-up active too (personalization likes variety).
- Losers stay in the log with why they lost: a gene that lost three times is retired.
- Next generation: with the next major update (Roblox advises testing new thumbnails with major
  updates, then holding until the next one), or when the winner's PTR drifts down.

## Being honest

- Thumbnails only fix the door. If PTR is fine but bounce rate is high or playtime is short, say
  so: the next job is the first 60 seconds of the game, not another thumbnail.
- Don't promise a number. Roblox's own average from personalization is +8.5 % PTR; one creator's
  2 % → 4.7 % CTR doubled clicks but not plays.
- Never copy another game's thumbnail or characters; near-identical visuals reduce discovery.
- A game with a default thumbnail isn't recommended at all: if that's the case, a first custom
  thumbnail beats any amount of iteration.
