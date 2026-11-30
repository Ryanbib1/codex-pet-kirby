# kirby Codex Pet

[![A postcard from Strawberry Cake Island: kirby waves, catches a berry, and hops. Click to play with kirby.](docs/previews/cake-island.gif)](https://kirby-codex-pet.wangziyanryan0816.chatgpt.site/)

**[去草莓蛋糕岛找 kirby 玩 · Play with kirby](https://kirby-codex-pet.wangziyanryan0816.chatgpt.site/)**

The little pink one with the star hair clip? That's kirby. Tap the postcard to visit, offer it a strawberry, and take a picture together. No sign-in or installation needed.

## A Day With kirby

| Idle | Waving | Jumping | Working | Review |
| --- | --- | --- | --- | --- |
| ![idle](docs/previews/idle.gif) | ![waving](docs/previews/waving.gif) | ![jumping](docs/previews/jumping.gif) | ![running](docs/previews/running.gif) | ![review](docs/previews/review.gif) |

<details>
<summary>Peek at all nine poses</summary>

![kirby's animation contact sheet](docs/contact-sheet.png)

</details>

## Install

Clone the repo, then copy the packaged pet into your Codex pets folder:

```bash
git clone https://github.com/Ryanbib1/codex-pet-kirby.git
cd codex-pet-kirby

mkdir -p "$HOME/.codex/pets/kirby"
cp pet/pet.json pet/spritesheet.webp "$HOME/.codex/pets/kirby/"
```

Restart or refresh Codex if the pet list does not update immediately.

## Files

```text
pet/
  pet.json
  spritesheet.webp

docs/
  contact-sheet.png
  previews/*.gif
```

`pet/` is the installable package. `docs/` contains the GitHub preview assets.

## Animation States

The spritesheet follows the Codex pet state contract:

| Row | State | Frames | Purpose |
| --- | --- | ---: | --- |
| 0 | `idle` | 6 | Calm baseline loop |
| 1 | `running-right` | 8 | Rightward drag movement |
| 2 | `running-left` | 8 | Leftward drag movement |
| 3 | `waving` | 4 | Friendly greeting |
| 4 | `jumping` | 5 | Small celebratory hop |
| 5 | `failed` | 8 | Gentle error reaction |
| 6 | `waiting` | 6 | Waiting for user input |
| 7 | `running` | 6 | Active task-work loop |
| 8 | `review` | 6 | Focused review loop |

Each frame is normalized to a `192x208` transparent cell. The final atlas is `1536x1872` WebP with RGBA transparency.

## Verification

The packaged spritesheet was validated with the hatch-pet atlas validator:

```text
format: WEBP
mode: RGBA
size: 1536x1872
transparent_rgb_residue_pixels: 0
errors: none
warnings: none
```

## Design Notes

- Original pink rounded pet with a distinct pear-shaped silhouette
- Plain soft-pink belly with no symbols, text, stars, circuits, or markings
- Yellow star hair clip as the only accessory
- Bold sticker-style outline and simple high-readability expressions
- No logos, text, UI elements, or copied mascot poses

## Open Source

This project is released under the MIT License. The character and pet assets are original generated artwork intended for personal Codex customization.

This project is not affiliated with, endorsed by, or sponsored by Nintendo, HAL Laboratory, or the Kirby franchise. Any resemblance is limited to broad cute round mascot inspiration, not copied character art.

To publish your fork or local copy, see [GITHUB_PUBLISHING.md](GITHUB_PUBLISHING.md).
