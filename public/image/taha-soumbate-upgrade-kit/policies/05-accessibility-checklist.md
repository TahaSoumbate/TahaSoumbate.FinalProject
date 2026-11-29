# Accessibility checklist (WCAG 2.2 AA)

The web version is `project-files/public/page/accessibility.html`. Before launch, check each line yourself:

- [ ] Press **Tab** from the top of each page: the "Skip to content" link appears first, every link shows an orange outline.
- [ ] Open the mobile menu and every FAQ with **Enter** / **Space** only.
- [ ] Zoom the browser to **200 %**: nothing is cut off, no sideways scrolling.
- [ ] Phone width (375 px): the directory table becomes stacked cards.
- [ ] Every meaningful `<img>` has a real `alt`; decorative ones have `alt=""`.
- [ ] Only **one `<h1>`** per page; headings go h1 → h2 → h3 without skipping.
- [ ] `<html lang="en">` (change to `fr` / `ar` + `dir="rtl"` for translated pages).
- [ ] Lighthouse (Chrome DevTools → Lighthouse) Accessibility score ≥ 95 on all 3 pages.
- [ ] Categories (Emergency / Listening / Official) are written in words, not just colours.
