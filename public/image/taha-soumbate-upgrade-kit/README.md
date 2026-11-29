# START HERE — 16 Days Activism 2026 website kit

A 3-page presentation website (Home · Get help · Take action) built to match your two templates.
HTML + CSS + Tailwind only — **no JavaScript** (menus and FAQ use `<details>`).
Your own folder (`taha soumbate`) was not touched: you copy things across yourself.

```
taha-soumbate-upgrade-kit/
├── README.md                       ← you are here
├── project-files/                  ← same structure as your project
│   ├── index.html                  ← Home
│   └── public/
│       ├── css/index.css           ← Tailwind source (output.css already built)
│       ├── fonts/bootstrap-icons/  ← icons, no node_modules needed
│       ├── image/                  ← 8 WebP photos, ribbon.svg logo, favicon, campaign visuals
│       └── page/                   ← getHelp.html, takeAction.html
├── icons/ICONS-GUIDE.md
├── images/IMAGE-GUIDE.md
├── policies/                       ← optional extras, not needed for the presentation
└── research/                       ← optional background notes
```

**Preview first:** open `project-files/index.html` with Live Server — it's already styled.

---

## Step 1 — Save your work
```powershell
git add -A
```
```powershell
git commit -m "Before redesign"
```

## Step 2 — Remove the Tailwind CDN script
Delete this line from every HTML file (it's JavaScript, and you build Tailwind with the CLI anyway):
```html
<script src="https://cdn.jsdelivr.net/npm/@tailwindcss/browser@4"></script>
```

## Step 3 — Copy the files
1. `project-files/public/css/index.css` → your `public/css/index.css`
2. `project-files/public/image/` → into your `public/image/`
3. `project-files/public/fonts/` → into your `public/`
4. `project-files/index.html` → your `index.html`
5. `project-files/public/page/getHelp.html` and `takeAction.html` → your `public/page/`

Want to learn while you do it? Rebuild one section at a time — each section starts with a comment like `<!-- 2. REAL STRENGTH (dark banner) -->`.

## Step 4 — Build the CSS
```powershell
npx @tailwindcss/cli -i ./public/css/index.css -o ./public/css/output.css --watch
```

## Step 5 — Put in your details
Search for `your-organisation` and `5XX` (footer contact) and replace with your email and phone. Add your social links (`href="#"` in the footer) and the `mailto:` on the "Partner with us" button.

## Step 6 — Check before presenting
- Click every link on all 3 pages.
- Shrink the browser to phone size: the menu becomes a ☰ button.
- Chrome DevTools → Lighthouse: run it once, fix anything red.

---

## What makes it attractive to sponsors
- **Strong first screen** — big headline, warm photo, one clear button.
- **Partnership section** — four ways to support + a "Partner with us" button.
- **Real help on the Get help page** — Police 19, SAMU 15, listening line 8350. (Your template image said Police 17; in Morocco it's 19.)
- **Same header and footer on every page**, consistent orange style, works on phone.
