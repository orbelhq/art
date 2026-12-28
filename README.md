<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/orbel-logotype-reverse.svg">
    <img src="logo/orbel-logotype.svg" alt="Orbel" width="260">
  </picture>
</p>

<p align="center"><strong>The logo, colors, icons and mascot of Orbel.</strong></p>

## What Is Here

| Folder | What it holds |
| --- | --- |
| [`logo/`](logo) | The logo, the symbol, the avatar and the favicon |
| [`colors/`](colors) | The colors, for the light and the dark theme |
| [`icons/`](icons) | The icons for the ideas behind Orbel |
| [`mascot/`](mascot) | Orbi, the mascot |
| [`profile/`](profile) | One profile picture per social network |

The other Orbel repositories show their images from here. **Do not move or rename a file**: their pages would lose
their image. To change an image, replace the file and keep its name.

## Logo

The logo is an armadillo: a shell that protects what is inside.

| File | When to use it |
| --- | --- |
| [`orbel-logotype.svg`](logo/orbel-logotype.svg) | The main logo, on a light background |
| [`orbel-logotype-reverse.svg`](logo/orbel-logotype-reverse.svg) | The main logo, on a dark background |
| [`orbel-logotype-stacked.svg`](logo/orbel-logotype-stacked.svg) | The name under the symbol, on a light background |
| [`orbel-logotype-stacked-reverse.svg`](logo/orbel-logotype-stacked-reverse.svg) | The name under the symbol, on a dark background |
| [`orbel-mark.svg`](logo/orbel-mark.svg) | The symbol alone, on a light background |
| [`orbel-mark-reverse.svg`](logo/orbel-mark-reverse.svg) | The symbol alone, on a dark background |
| [`orbel-mark-mono.svg`](logo/orbel-mark-mono.svg) | The symbol in one color, for print |
| [`orbel-avatar.svg`](logo/orbel-avatar.svg), [`.png`](logo/orbel-avatar.png) | A square avatar |
| [`orbel-favicon.svg`](logo/orbel-favicon.svg), [`.ico`](logo/orbel-favicon.ico) | The icon of a browser tab |
| [`orbel-apple-touch-icon.png`](logo/orbel-apple-touch-icon.png) | The icon of a site saved on a phone |

- Show the logo in black on white, or in white on black. Never use another color.
- Do not stretch, turn or redraw it, and do not add a shadow or an outline.
- Write **Orbel** with a capital letter in a sentence.

To show the logo in the README of an Orbel repository:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/orbelhq/art/main/logo/orbel-logotype-reverse.svg">
  <img src="https://raw.githubusercontent.com/orbelhq/art/main/logo/orbel-logotype.svg" alt="Orbel" width="260">
</picture>
```

## Colors

Orbel is black and white. Green, amber and red only appear in the icon of a message: it worked, take care, it failed.
Each icon has its own shape, with a word next to it, so the message is clear without the color.

| Color | Value | Role |
| --- | --- | --- |
| Black | `#0C0C0D` | Text, the main button, the dark background |
| White | `#FFFFFF` | The light background, text on black |
| Gray | `#9A9BA0` | The band of the armadillo, never text |
| Skin | `#F7D7C3` | Orbi only |

Every color of a screen, with its role, is in [`tokens.json`](colors/tokens.json) for the light theme and
[`tokens.dark.json`](colors/tokens.dark.json) for the dark theme.

## Icons

The icons are drawn in black, on a 24 pixel grid, for a light background.

| <img src="icons/ai.svg" alt="" width="24"> | <img src="icons/api.svg" alt="" width="24"> | <img src="icons/cache.svg" alt="" width="24"> | <img src="icons/capsule.svg" alt="" width="24"> | <img src="icons/check.svg" alt="" width="24"> | <img src="icons/database.svg" alt="" width="24"> | <img src="icons/docs.svg" alt="" width="24"> | <img src="icons/lock.svg" alt="" width="24"> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `ai` | `api` | `cache` | `capsule` | `check` | `database` | `docs` | `lock` |
| <img src="icons/mcp.svg" alt="" width="24"> | <img src="icons/orbit.svg" alt="" width="24"> | <img src="icons/resource.svg" alt="" width="24"> | <img src="icons/route.svg" alt="" width="24"> | <img src="icons/session.svg" alt="" width="24"> | <img src="icons/ship.svg" alt="" width="24"> | <img src="icons/terminal.svg" alt="" width="24"> | <img src="icons/version.svg" alt="" width="24"> |
| `mcp` | `orbit` | `resource` | `route` | `session` | `ship` | `terminal` | `version` |

## Orbi

Orbi is an armadillo too. Show it once per screen, and never in place of the logo. Each pose has a second file, ending
in `-reverse.svg`, for a dark background.

| <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-hello-reverse.svg"><img src="mascot/orbi-hello.svg" alt="Orbi: hello" height="110"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-cheer-reverse.svg"><img src="mascot/orbi-cheer.svg" alt="Orbi: cheer" height="110"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-search-reverse.svg"><img src="mascot/orbi-search.svg" alt="Orbi: search" height="110"></picture> |
| :---: | :---: | :---: |
| `orbi-hello.svg`<br>Says hello | `orbi-cheer.svg`<br>Celebrates a success | `orbi-search.svg`<br>Looks for something |
| <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-sleep-reverse.svg"><img src="mascot/orbi-sleep.svg" alt="Orbi: sleep" height="110"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-protect-reverse.svg"><img src="mascot/orbi-protect.svg" alt="Orbi: protect" height="110"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="mascot/orbi-surprised-reverse.svg"><img src="mascot/orbi-surprised.svg" alt="Orbi: surprised" height="110"></picture> |
| `orbi-sleep.svg`<br>Nothing to do | `orbi-protect.svg`<br>Security | `orbi-surprised.svg`<br>Something went wrong |

## Profile Pictures

| Network | File | Size |
| --- | --- | --- |
| GitHub, Packagist | [`github.png`](profile/github.png) | 1024 × 1024 |
| X | [`x.png`](profile/x.png) | 400 × 400 |
| LinkedIn | [`linkedin.png`](profile/linkedin.png) | 400 × 400 |
| Instagram | [`instagram.png`](profile/instagram.png) | 1080 × 1080 |
| Threads | [`threads.png`](profile/threads.png) | 1080 × 1080 |
| Facebook | [`facebook.png`](profile/facebook.png) | 720 × 720 |
| YouTube | [`youtube.png`](profile/youtube.png) | 800 × 800 |
| Discord | [`discord.png`](profile/discord.png) | 512 × 512 |
| Bluesky | [`bluesky.png`](profile/bluesky.png) | 1000 × 1000 |
