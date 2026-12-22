# Wink Nine Digital Media — Website (01 Editorial Flow)

A single-page, responsive website for Wink Nine Digital Media. It runs from plain files, with no build step: open `index.html` in a browser, or upload the folder to any web host.

## Files

| Path | What it is |
|---|---|
| `index.html` | The whole site: HTML, CSS and JavaScript in one file |
| `assets/wink-nine-logo.png` | Official Wink Nine logo (header, hero animation, About section, footer, favicon) |
| `assets/ad-*.png` | The six ad screenshots shown in "Nature of Work We Do" |
| `design-source/Main.dc.html` | The original design file from the Claude design canvas (needs the canvas to run; for reference only) |

## Technology used

**Front end**
- HTML5: semantic sections, landmarks, labels and ARIA attributes for accessibility
- CSS3: Flexbox, CSS Grid, multi-column (masonry) layout, `clamp()` fluid type, media queries for phone layouts, `backdrop-filter` on the sticky header
- CSS keyframe animations: the hero story (enquiry → Wink Nine → ads → customers), the scrolling social feed background, the moving marquee, hover effects
- Vanilla JavaScript (ES2017, no frameworks): Nature of Work gallery, lightbox (click to enlarge, arrow keys, Esc), FAQ accordion, phone menu, enquiry form submission with `fetch`
- Inline SVG icons (no icon library)
- Google Fonts: **Archivo** (headings) and **Inter** (body text)

**Accessibility and performance**
- `prefers-reduced-motion` support: all animations stop for visitors who turn motion off
- Lazy-loaded gallery images, no external JavaScript libraries, a single HTML file
- Keyboard-friendly buttons, focus returns after closing the lightbox

**SEO**
- Page title, meta description and Open Graph tags for link previews

**Forms**
- The enquiry form posts to **Formspree** (a hosted form-to-email service). It needs a free account to work (see below).

**Design and tooling**
- Designed on the Claude design canvas; images from the brand logo and the provided ad screenshots

## Before going live

1. **Connect the form:** create a form at formspree.io, copy its ID, and replace `YOUR_FORM_ID` in the `<form action="https://formspree.io/f/YOUR_FORM_ID">` line of `index.html`. Enquiries then arrive by email.
2. **Fill the placeholders:** replace `[hello@yourdomain.com]` and the budget ranges (`[Range 1]`, `[Range 2]`, `[Range 3]`).
3. **Shrink the logo:** `wink-nine-logo.png` is about 1.5 MB. Exporting a smaller PNG or WebP (around 600 px wide) will make the page load faster.
4. **Ad screenshots:** the six ads are other brands' ads from the Meta Ad Library and are labelled as such. Replace them with Wink Nine's own work when available, by editing the `ADS` list near the bottom of `index.html`.
5. **Add analytics** if wanted, for example Google Analytics or the Meta Pixel, by pasting their snippet into `<head>`.
6. **Host it:** upload the folder to Netlify, Vercel, GitHub Pages, Hostinger or any web host.

## Not included yet

The brief also asks for a private admin dashboard for uploading photos and editing text. That needs a back end or a CMS (for example a headless CMS such as Sanity or Decap CMS, or WordPress). It is not part of this static site.
