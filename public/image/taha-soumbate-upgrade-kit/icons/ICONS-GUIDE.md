# Icons guide — Bootstrap Icons (already installed in your project)

You already have `bootstrap-icons` 1.13.2 in `node_modules`. Nothing to download.

## How to load it (in `<head>`)
The kit already contains the font in `project-files/public/fonts/bootstrap-icons/` (copied from your `node_modules`, MIT licence included). Copy that folder into your `public/`.
- In `index.html`: `<link rel="stylesheet" href="./public/fonts/bootstrap-icons/bootstrap-icons.min.css" />`
- In `public/page/*.html`: `<link rel="stylesheet" href="../fonts/bootstrap-icons/bootstrap-icons.min.css" />`

## Logo
`public/image/ribbon.svg` — the orange awareness ribbon used in the header and footer (also the favicon). It's a simple drawing, not an official UN logo.

## How to write an icon
```html
<i class="bi bi-telephone" aria-hidden="true"></i>
```
- Always add `aria-hidden="true"`: the icon is decoration, the text next to it says the meaning.
- Size and colour with Tailwind: `text-2xl text-brand-700`.
- An icon alone in a link (social icons) needs a label: `<a href="…" aria-label="Instagram"><i class="bi bi-instagram" aria-hidden="true"></i></a>`.

## Icons used in the kit
| Where | Icons |
|---|---|
| Header | `bi-box-arrow-up-right`, `bi-chevron-down`, `bi-list` |
| Home — why it matters | `bi-people-fill`, `bi-bank2`, `bi-heart-fill`, `bi-globe-europe-africa` |
| Home — objectives | `bi-shield-fill-check`, `bi-person-heart`, `bi-symmetry-vertical`, `bi-megaphone-fill` |
| Checklists | `bi-check-circle-fill` |
| Get help — services | `bi-telephone-fill`, `bi-headset`, `bi-building`, `bi-heart-pulse-fill`, `bi-bank2`, `bi-house-heart-fill`, `bi-hospital-fill`, `bi-patch-check-fill` |
| FAQ | `bi-plus-lg` (turns into × when open) |
| Take action | `bi-megaphone-fill`, `bi-people-fill`, `bi-mortarboard-fill`, `bi-heart-fill`, `bi-arrow-right-circle-fill`, `bi-hand-thumbs-up-fill`, `bi-download` |
| Buttons & video | `bi-arrow-right`, `bi-play-fill`, `bi-envelope-fill` |
| Footer | `bi-envelope-fill`, `bi-geo-alt-fill`, `bi-telephone-fill`, `bi-youtube`, `bi-twitter-x`, `bi-facebook`, `bi-linkedin` |

Find more at icons.getbootstrap.com — search a word, copy the class name.

## Favicon
`project-files/public/image/favicon.svg` — orange square with "16". Copy it to `public/image/`.
