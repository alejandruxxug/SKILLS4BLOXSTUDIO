# Illustrations, game icon, thumbnails

| Asset | Size | Notes |
|---|---|---|
| Game icon | 512×512 | Readable at tiny sizes: one subject, big shapes, strong contrast, little or no text |
| Thumbnails | 1920×1080 (16:9), < 3 MB | Up to 10 on the page; 2–5 active for personalization. The first sells the game. Show the core moment (the promise), not a menu. Nothing key in the bottom ~15 % (player count covers it). **A custom one is required to be recommended on Home at all** |

**Thumbnails and icons are iterated with `roblox-thumbnail-iterator`** (the winner breeds the next
generation, tested on Roblox's Thumbnail Performance table or ads). Its
`references/roblox-discovery.md` has the fact-checked homepage rules. The tile checklist, in short:
it reads in half a second at phone tile size; one huge thing; a readable face; 3 giant words max;
a thick dark outline; the game's **real** look (no cinematic renders, no AI-invented bases or pets:
a thumbnail must not lie); original, not lookalike. When an AI image tool helps, feed it real game
pieces and a long brief (what goes where, how big, the style); never a one-line prompt.
| Logo / title art | as needed | Usually Figma; export PNG with transparency |

Tools, in order:
1. **Figma**: compose from in-game screenshots, the game's 3D renders (Blender renders or Studio
   captures) and drawn shapes. Best when the art should match the UI.
2. **Canva** (if connected): layouts, image generation, background removal. Check generated
   images against the Style Guide and Roblox's community rules.
3. **SVG by hand** + a render script: clean flat illustrations and logos.

Roblox moderates every uploaded image; avoid text that imitates Roblox UI, real brands, or
misleading claims ("FREE ROBUX"). Generated or third-party images: log the source in the art log.
