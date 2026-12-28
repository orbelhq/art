<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/orbel-logotype-reverse.svg">
    <img src="logo/orbel-logotype.svg" alt="Orbel" width="260">
  </picture>
</p>

<p align="center"><strong>The logo, icons, mascot and images of Orbel.</strong></p>

## What Is Here

| Folder | What it holds |
| --- | --- |
| [`logo/`](logo) | The logo, the symbol, the avatar and the favicon |
| [`icons/`](icons) | The icons for the ideas behind Orbel |
| [`mascot/`](mascot) | Orbi, the mascot |
| [`profile/`](profile) | One profile picture per social network |
| [`social/`](social) | Banners and link previews |

The other Orbel repositories show their images from here. **Do not move or rename a file**: their pages would lose
their image. To change an image, replace the file and keep its name.

## Logo

| File | When to use it |
| --- | --- |
| [`orbel-logotype.svg`](logo/orbel-logotype.svg) | The main logo, on a light background |
| [`orbel-logotype-reverse.svg`](logo/orbel-logotype-reverse.svg) | The main logo, on a dark background |
| [`orbel-mark.svg`](logo/orbel-mark.svg) | The symbol alone, on a light background |
| [`orbel-mark-reverse.svg`](logo/orbel-mark-reverse.svg) | The symbol alone, on a dark background |
| [`orbel-mark-mono.svg`](logo/orbel-mark-mono.svg) | The symbol in one color, for print |
| [`orbel-avatar.svg`](logo/orbel-avatar.svg), [`.png`](logo/orbel-avatar.png) | A square avatar |
| [`orbel-avatar-light.svg`](logo/orbel-avatar-light.svg), [`.png`](logo/orbel-avatar-light.png) | The same avatar, when what surrounds it is dark |
| [`orbel-favicon.svg`](logo/orbel-favicon.svg) | The icon of a browser tab |
| [`orbel-apple-touch-icon.png`](logo/orbel-apple-touch-icon.png) | The icon of a site saved on a phone |
| [`orbel-orb-3d.png`](logo/orbel-orb-3d.png) | The symbol in 3D, for announcements, on a light background only |

- Keep an empty space around the logo, at least as wide as its orange dot.
- Do not show the logo under 80 pixels wide, or the symbol under 16.
- Do not stretch, turn, recolor or redraw it, and do not add a shadow or an outline.
- Write **Orbel** with a capital letter in a sentence.

To show the logo in the README of an Orbel repository:

```html
<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/orbelhq/art/main/logo/orbel-logotype-reverse.svg">
  <img src="https://raw.githubusercontent.com/orbelhq/art/main/logo/orbel-logotype.svg" alt="Orbel" width="260">
</picture>
```

## Colors and Fonts

| Color | Value | Role |
| --- | --- | --- |
| Ink | `#11131A` | Text, dark backgrounds, the logo on a light background |
| Cream | `#F6F3EC` | Light backgrounds, the logo on a dark background |
| Orange | `#F2561C` | The dot of the logo, and one accent at a time |
| Dark orange | `#B8400F` | Orange text on a light background |
| Teal | `#0F7A6E` | Success |

The images use [Sora](https://fonts.google.com/specimen/Sora) for text and
[JetBrains Mono](https://fonts.google.com/specimen/JetBrains+Mono) for code.

## Icons

The icons are drawn in ink, on a 24 pixel grid, for a light background.

| <img src="icons/ai.svg" alt="" width="24"> | <img src="icons/api.svg" alt="" width="24"> | <img src="icons/cache.svg" alt="" width="24"> | <img src="icons/capsule.svg" alt="" width="24"> | <img src="icons/check.svg" alt="" width="24"> | <img src="icons/database.svg" alt="" width="24"> | <img src="icons/docs.svg" alt="" width="24"> | <img src="icons/lock.svg" alt="" width="24"> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `ai` | `api` | `cache` | `capsule` | `check` | `database` | `docs` | `lock` |
| <img src="icons/mcp.svg" alt="" width="24"> | <img src="icons/orbit.svg" alt="" width="24"> | <img src="icons/resource.svg" alt="" width="24"> | <img src="icons/route.svg" alt="" width="24"> | <img src="icons/session.svg" alt="" width="24"> | <img src="icons/ship.svg" alt="" width="24"> | <img src="icons/terminal.svg" alt="" width="24"> | <img src="icons/version.svg" alt="" width="24"> |
| `mcp` | `orbit` | `resource` | `route` | `session` | `ship` | `terminal` | `version` |

## Orbi

Orbi goes with the logo and never replaces it: do not use it as an avatar or a favicon. Every pose has a transparent
background. To draw a new one, start from the [model sheet](mascot/source/orbi-model-sheet.png)
or from the [original image](mascot/source/orbi-robot.png).

| <img src="mascot/orbi.png" alt="orbi" height="130"> | <img src="mascot/orbi-front.png" alt="orbi-front" height="130"> | <img src="mascot/orbi-three-quarter.png" alt="orbi-three-quarter" height="130"> |
| :---: | :---: | :---: |
| `orbi.png` | `orbi-front.png` | `orbi-three-quarter.png` |
| <img src="mascot/orbi-side.png" alt="orbi-side" height="130"> | <img src="mascot/orbi-back.png" alt="orbi-back" height="130"> | <img src="mascot/orbi-happy.png" alt="orbi-happy" height="130"> |
| `orbi-side.png` | `orbi-back.png` | `orbi-happy.png` |
| <img src="mascot/orbi-focused.png" alt="orbi-focused" height="130"> | <img src="mascot/orbi-surprised.png" alt="orbi-surprised" height="130"> | <img src="mascot/orbi-thumbs-up.png" alt="orbi-thumbs-up" height="130"> |
| `orbi-focused.png` | `orbi-surprised.png` | `orbi-thumbs-up.png` |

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

## Social Images

| Where | File | Size |
| --- | --- | --- |
| Preview of a GitHub repository | [`github-social-orbi.png`](social/github-social-orbi.png) | 1280 × 640 |
| Top of the GitHub organization page | [`github-profile-banner.png`](social/github-profile-banner.png) | 1280 × 320 |
| Link preview, dark | [`og-image.png`](social/og-image.png) | 1200 × 630 |
| Link preview, with Orbi | [`og-image-orbi.png`](social/og-image-orbi.png) | 1200 × 630 |
| X header, dark | [`x-header.png`](social/x-header.png) | 1500 × 500 |
| X header, with Orbi | [`x-header-orbi.png`](social/x-header-orbi.png) | 1500 × 500 |
| LinkedIn banner | [`linkedin-banner.png`](social/linkedin-banner.png) | 1584 × 396 |
| Square post | [`instagram-post.png`](social/instagram-post.png) | 1080 × 1080 |
