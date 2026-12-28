<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="logo/orbel-logotype-reverse.svg">
    <img src="logo/orbel-logotype.svg" alt="Orbel" width="260">
  </picture>
</p>

<p align="center"><strong>The logo, colors, icons, mascot and social images of Orbel.</strong></p>

## What Is Here

| Folder | What it holds |
| --- | --- |
| [`DESIGN.md`](DESIGN.md) | The rules of the identity, for a person or an AI agent |
| [`logo/`](logo) | The logo, the symbol, the product logos, the avatar and the favicon |
| [`app/`](app) | The icons of an application, for a store, a phone or the web |
| [`colors/`](colors) | The colors, for the light and the dark theme |
| [`icons/`](icons) | The icons for the ideas behind Orbel |
| [`mascot/`](mascot) | Orbi, the mascot |
| [`profile/`](profile) | One profile picture per social network |
| [`social/`](social) | The share images, the banners and one preview per GitHub repository |

The other Orbel repositories show their images from here. **Do not move or rename a file**: their pages would lose
their image. To change an image, replace the file and keep its name.

## Logo

The logo is an armadillo: a shell that protects what is inside.

| File | When to use it |
| --- | --- |
| [`orbel-logotype.svg`](logo/orbel-logotype.svg) | The main logo, on a light background |
| [`orbel-logotype-reverse.svg`](logo/orbel-logotype-reverse.svg) | The main logo, on a dark background |
| [`orbel-logotype-black.svg`](logo/orbel-logotype-black.svg), [`-white.svg`](logo/orbel-logotype-white.svg) | The main logo in one ink, for print or engraving |
| [`orbel-logotype-stacked.svg`](logo/orbel-logotype-stacked.svg) | The name under the symbol, on a light background |
| [`orbel-logotype-stacked-reverse.svg`](logo/orbel-logotype-stacked-reverse.svg) | The name under the symbol, on a dark background |
| [`orbel-logotype-stacked-black.svg`](logo/orbel-logotype-stacked-black.svg), [`-white.svg`](logo/orbel-logotype-stacked-white.svg) | The name under the symbol, in one ink |
| [`orbel-mark.svg`](logo/orbel-mark.svg) | The symbol alone, on a light background |
| [`orbel-mark-reverse.svg`](logo/orbel-mark-reverse.svg) | The symbol alone, on a dark background |
| [`orbel-mark-mono.svg`](logo/orbel-mark-mono.svg), [`orbel-mark-white.svg`](logo/orbel-mark-white.svg) | The symbol in one ink, black or white |
| [`orbel-mark-small.svg`](logo/orbel-mark-small.svg), [`-reverse.svg`](logo/orbel-mark-small-reverse.svg), [`-mono.svg`](logo/orbel-mark-small-mono.svg) | The symbol at 32 pixels or less: its lines are wider |
| [`orbel-avatar.svg`](logo/orbel-avatar.svg), [`.png`](logo/orbel-avatar.png) | A square avatar |
| [`orbel-favicon.svg`](logo/orbel-favicon.svg), [`.ico`](logo/orbel-favicon.ico) | The icon of a browser tab |
| [`orbel-apple-touch-icon.png`](logo/orbel-apple-touch-icon.png) | The icon of a site saved on a phone |

The logotype, the stacked logotype and the symbol also exist as PNG, with a transparent background, for a tool that does
not read SVG: [`orbel-logotype.png`](logo/orbel-logotype.png),
[`orbel-logotype-reverse.png`](logo/orbel-logotype-reverse.png),
[`orbel-logotype-stacked.png`](logo/orbel-logotype-stacked.png),
[`orbel-logotype-stacked-reverse.png`](logo/orbel-logotype-stacked-reverse.png),
[`orbel-mark.png`](logo/orbel-mark.png) and [`orbel-mark-reverse.png`](logo/orbel-mark-reverse.png).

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

### Product Logos

A product keeps the main logo, with its name after it in a lighter weight. The five languages use the main logo.

| Logo | File |
| --- | --- |
| <picture><source media="(prefers-color-scheme: dark)" srcset="logo/products/orbel-station-reverse.svg"><img src="logo/products/orbel-station.svg" alt="Orbel Station" height="44"></picture> | [`orbel-station.svg`](logo/products/orbel-station.svg), [`-reverse.svg`](logo/products/orbel-station-reverse.svg) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="logo/products/orbel-capsule-reverse.svg"><img src="logo/products/orbel-capsule.svg" alt="Orbel Capsule" height="44"></picture> | [`orbel-capsule.svg`](logo/products/orbel-capsule.svg), [`-reverse.svg`](logo/products/orbel-capsule-reverse.svg) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="logo/products/orbel-cli-reverse.svg"><img src="logo/products/orbel-cli.svg" alt="Orbel CLI" height="44"></picture> | [`orbel-cli.svg`](logo/products/orbel-cli.svg), [`-reverse.svg`](logo/products/orbel-cli-reverse.svg) |
| <picture><source media="(prefers-color-scheme: dark)" srcset="logo/products/orbel-docs-reverse.svg"><img src="logo/products/orbel-docs.svg" alt="Orbel Docs" height="44"></picture> | [`orbel-docs.svg`](logo/products/orbel-docs.svg), [`-reverse.svg`](logo/products/orbel-docs-reverse.svg) |

## Application Icons

| File | Where it goes |
| --- | --- |
| [`app-icon.svg`](app/app-icon.svg) | The source of every icon below, and of the desktop app |
| [`app-icon-foreground.svg`](app/app-icon-foreground.svg) | The symbol without its background |
| [`app-store-1024.png`](app/app-store-1024.png) | App Store |
| [`play-store-512.png`](app/play-store-512.png) | Google Play |
| [`android-background.svg`](app/android-background.svg), [`-foreground.svg`](app/android-foreground.svg), [`-monochrome.svg`](app/android-monochrome.svg) | The three layers of an Android icon |
| [`web-192.png`](app/web-192.png), [`web-512.png`](app/web-512.png), [`web-maskable-512.png`](app/web-maskable-512.png) | A web application |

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
[`tokens.dark.json`](colors/tokens.dark.json) for the dark theme. [`tokens.css`](colors/tokens.css) gives the same colors as
CSS variables, for both themes.

## Icons

The icons are drawn in black, on a 24 pixel grid. Each one has a second file, ending in `-reverse.svg`, for a dark
background. The `orbit` icon stands for Orbel itself.

| <picture><source media="(prefers-color-scheme: dark)" srcset="icons/ai-reverse.svg"><img src="icons/ai.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/api-reverse.svg"><img src="icons/api.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/cache-reverse.svg"><img src="icons/cache.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/capsule-reverse.svg"><img src="icons/capsule.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/check-reverse.svg"><img src="icons/check.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/database-reverse.svg"><img src="icons/database.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/docs-reverse.svg"><img src="icons/docs.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/lock-reverse.svg"><img src="icons/lock.svg" alt="" width="24"></picture> |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| `ai` | `api` | `cache` | `capsule` | `check` | `database` | `docs` | `lock` |
| <picture><source media="(prefers-color-scheme: dark)" srcset="icons/mcp-reverse.svg"><img src="icons/mcp.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/orbit-reverse.svg"><img src="icons/orbit.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/resource-reverse.svg"><img src="icons/resource.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/route-reverse.svg"><img src="icons/route.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/session-reverse.svg"><img src="icons/session.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/ship-reverse.svg"><img src="icons/ship.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/terminal-reverse.svg"><img src="icons/terminal.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/version-reverse.svg"><img src="icons/version.svg" alt="" width="24"></picture> |
| `mcp` | `orbit` | `resource` | `route` | `session` | `ship` | `terminal` | `version` |

The icon of a message has its own shape and color:

| <picture><source media="(prefers-color-scheme: dark)" srcset="icons/alert-info-reverse.svg"><img src="icons/alert-info.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/alert-success-reverse.svg"><img src="icons/alert-success.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/alert-warning-reverse.svg"><img src="icons/alert-warning.svg" alt="" width="24"></picture> | <picture><source media="(prefers-color-scheme: dark)" srcset="icons/alert-danger-reverse.svg"><img src="icons/alert-danger.svg" alt="" width="24"></picture> |
| :---: | :---: | :---: | :---: |
| `alert-info`<br>To know | `alert-success`<br>It worked | `alert-warning`<br>Take care | `alert-danger`<br>It failed |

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

## Social Images

| File | When to use it | Size |
| --- | --- | --- |
| [`og-image.png`](social/og-image.png) | The image of a shared link | 1200 × 630 |
| [`og-image-orbi.png`](social/og-image-orbi.png) | The same, with Orbi | 1200 × 630 |
| [`github-profile-banner.png`](social/github-profile-banner.png) | The top of the GitHub profile | 1280 × 320 |
| [`github-social-orbi.png`](social/github-social-orbi.png) | A GitHub preview, with Orbi | 1280 × 640 |
| [`x-header.png`](social/x-header.png) | The top of the X profile | 1500 × 500 |
| [`x-header-orbi.png`](social/x-header-orbi.png) | The same, with Orbi | 1500 × 500 |
| [`linkedin-banner.png`](social/linkedin-banner.png) | The top of a LinkedIn profile | 1584 × 396 |
| [`instagram-post.png`](social/instagram-post.png) | An Instagram post | 1080 × 1080 |

### GitHub Previews

One image per repository, 1280 × 640, named after it. Use `orbel.png` for any other repository. A framework is on black,
a project to start from is on white, and a tool shows Orbi.

| | |
| :---: | :---: |
| <img src="social/github/php-framework.png" alt="php-framework" width="380"><br>[`php-framework.png`](social/github/php-framework.png) | <img src="social/github/php.png" alt="php" width="380"><br>[`php.png`](social/github/php.png) |
| <img src="social/github/go-framework.png" alt="go-framework" width="380"><br>[`go-framework.png`](social/github/go-framework.png) | <img src="social/github/go.png" alt="go" width="380"><br>[`go.png`](social/github/go.png) |
| <img src="social/github/rust-framework.png" alt="rust-framework" width="380"><br>[`rust-framework.png`](social/github/rust-framework.png) | <img src="social/github/rust.png" alt="rust" width="380"><br>[`rust.png`](social/github/rust.png) |
| <img src="social/github/node-framework.png" alt="node-framework" width="380"><br>[`node-framework.png`](social/github/node-framework.png) | <img src="social/github/node.png" alt="node" width="380"><br>[`node.png`](social/github/node.png) |
| <img src="social/github/kotlin-framework.png" alt="kotlin-framework" width="380"><br>[`kotlin-framework.png`](social/github/kotlin-framework.png) | <img src="social/github/kotlin.png" alt="kotlin" width="380"><br>[`kotlin.png`](social/github/kotlin.png) |
| <img src="social/github/cli.png" alt="cli" width="380"><br>[`cli.png`](social/github/cli.png) | <img src="social/github/station.png" alt="station" width="380"><br>[`station.png`](social/github/station.png) |
| <img src="social/github/capsule.png" alt="capsule" width="380"><br>[`capsule.png`](social/github/capsule.png) | <img src="social/github/docs.png" alt="docs" width="380"><br>[`docs.png`](social/github/docs.png) |
| <img src="social/github/doctrine.png" alt="doctrine" width="380"><br>[`doctrine.png`](social/github/doctrine.png) | <img src="social/github/homebrew-tap.png" alt="homebrew-tap" width="380"><br>[`homebrew-tap.png`](social/github/homebrew-tap.png) |
| <img src="social/github/art.png" alt="art" width="380"><br>[`art.png`](social/github/art.png) | <img src="social/github/orbel.png" alt="orbel" width="380"><br>[`orbel.png`](social/github/orbel.png) |

To set one, open **Settings** in the repository, then **Social preview**, then **Edit**.
