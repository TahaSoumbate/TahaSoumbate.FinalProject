# Image guide

The new images are in `project-files/public/image/`. They are your own Gemini images, converted to **WebP** (20–50 KB each instead of several MB) so the site loads fast.

## Old file → new file
| Your old file (`public/image/`) | New file | Used on | Alt text |
|---|---|---|---|
| `Gemini_Generated_Image_syacax…jfif` | `hero-community.webp` | Home hero | Two women and a man looking ahead together in warm evening light |
| `Gemini_Generated_Image_582tf5…jfif` | `men-real-strength.webp` | Home dark banner (black & white via `grayscale`) | decorative → `alt=""` |
| `Gemini_Generated_Image_965oei…jfif` | `support-listening.webp` | Not used (spare) | A woman with a headset listening attentively |
| `Gemini_Generated_Image_a8ymt1…jfif` | `hope-woman.webp` | Get help hero | A woman in a headscarf looking ahead with a calm, hopeful expression |
| `Gemini_Generated_Image_g5harm…jfif` | `hands-together.webp` | Take action closing banner | decorative → `alt=""` |
| `Gemini_Generated_Image_s7lknq…jfif` | `community-sunset.webp` | Take action hero | A group of people standing together at sunset |
| `image_94689c65.jpg` | `cta-raised-hands.webp` | Home CTA banner (`alt=""`) + Take action partnership card | People raising their hands together in solidarity |
| `Gemini_Generated_Image_e2sxhv…jfif` | `optional-leaves-decoration.webp` | Not used (purple, off-palette) | — |

## New campaign visuals (`public/image/campaign/`)
- `poster-1080x1350` (Instagram post), `story-1080x1920` (story), `banner-1920x1080` (web/YouTube) — `.webp` to show on the page, `.png` for people to download.
- `solidarity-figures.svg` / `.webp` — the women illustration, use anywhere as decoration.

## Rules
- Use `<img>` tags with `width`, `height` and `alt` — not CSS `bg-[url(...)]` for important images (screen readers can't read backgrounds).
- Add `loading="lazy"` to every image below the first screen.
- Say the images are AI-generated (see `policies/03-image-consent-and-ai-images.md`).
- Keep the old `.jfif` files until everything works, then delete them.
