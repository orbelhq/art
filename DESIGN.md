---
version: alpha
name: Orbel
description: Black and white, one armadillo, and the code in front.
omitted:
  - section: spacing
    reason: Set later, with the design of the site and the documentation.
  - section: rounded
    reason: Set later, with the design of the site and the documentation.
  - section: motion
    reason: Set later, with the design of the site and the documentation.
colors:
  primary: "#0C0C0D"
  on-primary: "#FFFFFF"
  band: "#9A9BA0"
  orbi-skin: "#F7D7C3"
  light:
    page: "#FFFFFF"
    raised: "#FFFFFF"
    sunken: "#F4F4F5"
    text: "#0C0C0D"
    text-muted: "#5F6065"
    divider: "#E4E4E6"
    control: "#7A7B80"
    action: "#0C0C0D"
    action-hover: "#2C2C30"
    on-action: "#FFFFFF"
    info: "#0C0C0D"
    success: "#0F7A4A"
    warning: "#F5B301"
    danger: "#C4161C"
  dark:
    page: "#0C0C0D"
    raised: "#161618"
    sunken: "#1F1F22"
    text: "#FFFFFF"
    text-muted: "#A6A7AC"
    divider: "#2C2C30"
    control: "#7A7B80"
    action: "#FFFFFF"
    action-hover: "#E4E4E6"
    on-action: "#0C0C0D"
    info: "#FFFFFF"
    success: "#2FBF7F"
    warning: "#FFD24A"
    danger: "#FF5A4F"
typography:
  display:
    fontFamily: Geist
    fontSize: 84px
    fontWeight: 650
    lineHeight: 0.92
    letterSpacing: -0.045em
  support:
    fontFamily: Geist
    fontSize: 34px
    fontWeight: 420
    lineHeight: 1.25
    letterSpacing: -0.01em
components:
  button-primary:
    backgroundColor: "{colors.light.action}"
    textColor: "{colors.light.on-action}"
  button-primary-hover:
    backgroundColor: "{colors.light.action-hover}"
    textColor: "{colors.light.on-action}"
  button-primary-dark:
    backgroundColor: "{colors.dark.action}"
    textColor: "{colors.dark.on-action}"
  button-primary-dark-hover:
    backgroundColor: "{colors.dark.action-hover}"
    textColor: "{colors.dark.on-action}"
  button-secondary:
    backgroundColor: "{colors.light.sunken}"
    textColor: "{colors.light.text}"
  button-secondary-dark:
    backgroundColor: "{colors.dark.sunken}"
    textColor: "{colors.dark.text}"
  alert:
    backgroundColor: "{colors.light.sunken}"
    textColor: "{colors.light.text}"
  alert-dark:
    backgroundColor: "{colors.dark.sunken}"
    textColor: "{colors.dark.text}"
---

# Orbel

The rules of the Orbel identity, for a person or an AI agent. The images are in this repository, and the
[README](README.md) lists them.

## Overview

Orbel is a framework to build production APIs, one domain at a time. The people who read our pages came for code, so
the design stays behind it: black, white, a lot of space, and one animal.

The armadillo carries a shell made of bands. The shell protects what is inside, as Orbel protects an application, and
each band is a part with its own place, like a domain.

- **Simple:** if an element can go, it goes.
- **Clear:** one idea per screen, one main button per screen.
- **Calm:** no gradient, no shadow, no glow, no decoration.

## Colors

The drawing makes the brand, not a color. Every color has a role: use the role, never the value.

- **Black (#0C0C0D):** the text, the main button and the dark background.
- **White (#FFFFFF):** the light background, and the text on black.
- **Band gray (#9A9BA0):** the band of the armadillo. Never a text.
- **Skin (#F7D7C3):** Orbi only.

The page is white in the light theme and near black in the dark theme. A screen is at least 60% background, about 30%
text and gray areas, and at most 10% solid black.

Green, amber and red only say what happened, and only inside an icon. The text of the message stays black on gray.

The front matter of this file holds the main roles. The full list is in `@colors/tokens.json` for the light theme and
`@colors/tokens.dark.json` for the dark theme. `@colors/tokens.css` gives the same roles as CSS variables.

## Typography

- **Geist** for titles and text.
- **Geist Mono** for code and commands.

The name in the logo is already drawn as shapes, so the logo needs no font. The two levels in the front matter are
those of the social images. The sizes of the site and the documentation are not set yet.

## Layout

Spacing is not set yet. Until then, align everything on the left, and leave one large empty area instead of many small
gaps.

## Elevation & Depth

There is no shadow. An area is set apart by a gray background or by a thin line, never by both.

## Shapes

The shapes come from the shell: large round curves cut by a clean band. The radius of a button or a card is not set yet.

## Voice & Content Strategy

- **Tone:** simple, short, exact. Say what it does, then stop. No exclamation mark, no superlative.
- **Name:** write "Orbel" with a capital letter in a sentence. Only the logo is in lowercase.
- **Products:** Orbel Station, Orbel Capsule, Orbel CLI. The mascot is Orbi.
- **Buttons:** a verb and what it does, such as "Create a project". Never "OK".
- **Errors:** say what failed, then what to do next.
- **Slogan:** "You write the rules. Your API keeps them."
- **Line under the slogan:** "The open source framework for production APIs"

## Components

### Logo

| Place | File |
| --- | --- |
| A page, a README | `@logo/orbel-logotype.svg`, or `@logo/orbel-logotype-reverse.svg` on a dark background |
| A square | `@logo/orbel-mark.svg` |
| 32 pixels or less | `@logo/orbel-mark-small.svg` |
| Print in one ink | `@logo/orbel-logotype-black.svg` |
| Station, Capsule, the command line, the documentation | The files in `logo/products/` |

Keep an empty space around the logo as wide as the letter "o". Do not show the logotype under 80 pixels wide: use the
symbol instead.

### Buttons

One solid button per screen: black in the light theme, white in the dark theme. The others are gray.

### Links

A link has the color of the text, so it is always underlined.

### Focus

The outline for the keyboard has the color of the text, and sits 2 pixels away from the element.

### Alerts

Each message has its own shape and a word, so it is clear without seeing the color.

| Message | Shape | File |
| --- | --- | --- |
| To know | Circle with an "i" | `@icons/alert-info.svg` |
| It worked | Circle with a check | `@icons/alert-success.svg` |
| Take care | Triangle with an exclamation mark | `@icons/alert-warning.svg` |
| It failed, or it will delete | Octagon with a cross | `@icons/alert-danger.svg` |

### Icons

A 24 pixel grid, a 1.75 pixel line with round ends, no fill, one color. An icon goes with a word.

### Orbi

One Orbi per screen, never in place of the logo, and never on an error that costs data or money.

| Moment | File |
| --- | --- |
| Welcome | `@mascot/orbi-hello.svg` |
| Success | `@mascot/orbi-cheer.svg` |
| Search | `@mascot/orbi-search.svg` |
| Security | `@mascot/orbi-protect.svg` |
| Nothing to show | `@mascot/orbi-sleep.svg` |
| Something went wrong | `@mascot/orbi-surprised.svg` |

### Social images

- **A framework:** the shell, very large, on black.
- **A project to start from:** the whole armadillo, on white.
- **A tool:** Orbi, on white.

The name is large, at the bottom left, with one short line under it. The logo is at the top left.

## Do's and Don'ts

- Do show the logo in black on white, or in white on black.
- Do use the file that ends in `-reverse` on a dark background.
- Do check both themes.
- Don't stretch, turn, redraw or recolor the logo.
- Don't add a color to a button, a link or a background.
- Don't write a text in the band gray.
- Don't draw a button in a social image.
- Don't put a version number in an image.
