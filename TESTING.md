# TESTING

**Project:** The Workday Edit / Issue 01 — Pooja Choudhury Studio  
**Test date:** 2026-12-03  
**Scope:** `index.html`, its bundled raster assets (`assets/logo.png`, `assets/hero.png`), and the three local CTA destination pages (`pages/*.html`).  
**Method:** Headless browser rendering via local `file://` (with the Firefox 375 px check rendered inside a 375 px `<iframe>` over `127.0.0.1` because desktop Windows Firefox enforces a 500 px minimum top-level window width). These are browser-preview results, not email-client tests.

## Browser viewport checks

All six viewport checks passed against the supplied desktop (`desktop_1440.png`/`.svg`) and mobile (`mobile_375.png`/`.svg`) references. At each width, `documentElement.scrollWidth` and `body.scrollWidth` stayed within the viewport (zero horizontal overflow), the 600 px `max-width` container was centered (`leftGap === rightGap`), both images loaded with non-empty `alt` text, all three CTA destination links resolved, zero `<style>` blocks or external stylesheets were present, and inner content alignment remained left-aligned.

| Browser | Version | Width | Overflow, images, links, visual match | Result | Evidence |
|---|---|---:|---|---|---|
| Chrome (Chromium) | 158.0.8127.88 | 375 px | PASS — 0 overflow (`375/375`), `cardWidth: 351` (`12 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets, matches `mobile_375.png` | PASS | [`evidence/chromium_375.png`](evidence/chromium_375.png) |
| Chrome (Chromium) | 158.0.8127.88 | 600 px | PASS — 0 overflow (`600/600`), `cardWidth: 576` (`12 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets | PASS | [`evidence/chromium_600.png`](evidence/chromium_600.png) |
| Chrome (Chromium) | 158.0.8127.88 | 1024 px | PASS — 0 overflow (`1024/1024`), `cardWidth: 600` centered (`212 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets, matches `desktop_1440.png` | PASS | [`evidence/chromium_1024.png`](evidence/chromium_1024.png) |
| Firefox | 161.0.1 | 375 px *(375 px iframe)* | PASS — 0 overflow (`375/375`), `cardWidth: 351` (`12 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets, matches `mobile_375.png` | PASS | [`evidence/firefox_375.png`](evidence/firefox_375.png) |
| Firefox | 161.0.1 | 600 px | PASS — 0 overflow (`600/600`), `cardWidth: 576` (`12 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets | PASS | [`evidence/firefox_600.png`](evidence/firefox_600.png) |
| Firefox | 161.0.1 | 1024 px | PASS — 0 overflow (`1024/1024`), `cardWidth: 600` centered (`212 px` left/right gap), 2/2 images loaded with alt, 3/3 CTA links valid, 0 stylesheets, matches `desktop_1440.png` | PASS | [`evidence/firefox_1024.png`](evidence/firefox_1024.png) |

**Fixes recorded during verification:**
1. Added `margin:0 auto;` to the inner 600 px `<table role="presentation">` in `index.html` after initial 1024 px inspection showed the card aligned flush-left (`text-align:center` on the outer `<td>` does not center a `<table>` in HTML5 standards mode), aligning it with `desktop_1440.png`.
2. Updated CTA button `font-size` from `14px` to `15px` (`line-height:16px`, `42px` total height) and added section HTML comments to match `desktop_1440.svg`, `mobile_375.svg`, and `SUBMISSION_CHECKLIST.txt`.

Machine-readable metrics are recorded in [`evidence/browser_results.json`](evidence/browser_results.json). All three CTA destination pages (`pages/planner.html`, `pages/focus.html`, `pages/reflect.html`) were also opened in Chrome (`158.0.8127.88`) and Firefox (`161.0.1`) and verified for expected `<h1>` headings (`Weekly planner`, `Focus guide`, `Reflection guide`) and zero horizontal overflow (6/6 passed), recorded in [`evidence/cta_results.json`](evidence/cta_results.json).

## W3C Nu HTML checker

- **Check date:** 2026-12-03
- **Tool:** W3C Nu HTML Checker API (`https://validator.w3.org/nu/?out=json`), checker version **26.11.28**
- **Result:** **0 errors and 0 warnings** for `index.html` (and 0 errors, 0 warnings for `pages/planner.html`, `pages/focus.html`, and `pages/reflect.html`).
- **Fixes:** Used `margin:0 auto;` and `role="presentation"` instead of obsolete attributes (`align="center"`, `border="0"`, `cellpadding`, `cellspacing`) so the template passes HTML5 validation cleanly.
- **Evidence:** [`evidence/nu_validation.json`](evidence/nu_validation.json)

## Email compatibility risks

No Gmail, Outlook, or Apple Mail installation or account was used; browser previews do not prove email-client rendering. Send a test campaign through the target ESP to representative accounts before live distribution.

- **Gmail (`NOT_TESTED`):**
  - *Inline styles & max-width:* Gmail supports inline CSS properties and `margin:0 auto;` / `max-width:600px;` on layout tables in most modern surfaces, though Gmail may sanitize markup or rewrite/clip long emails (`>102 KB`, not triggered here). External or `<style>` CSS is stripped or rewritten in some views; this template uses strictly inline CSS.
  - *Image blocking:* Gmail proxies remote images and users may disable auto-loading; non-empty `alt` text (`Pooja Choudhury Studio`, `Weekly planning notebook and coffee`) is provided as fallback.
  - *Local links vs hosted HTTPS:* Relative paths (`pages/*.html`, `assets/*.png`) will fail in Gmail and must be replaced with absolute HTTPS URLs.
- **Outlook (`NOT_TESTED`):**
  - *Inline styles & max-width:* Classic Windows desktop Outlook uses the Microsoft Word rendering engine, which ignores `max-width`, `margin:0 auto;`, `box-sizing:border-box;`, and `border-radius` on `<a>` buttons, and renders padding/`line-height` differently from browsers. If strict 600 px desktop centering and rounded buttons are required in classic Outlook, add conditional `<!--[if mso]>` fixed-width table wrappers and VML CTA buttons without altering the responsive inline baseline.
  - *Image blocking:* Outlook blocks remote images by default until the user trusts the sender; `width` attributes (`240`, `552`) and `alt` attributes are set on `<img>` tags to preserve layout proportions and fallback text.
  - *Local links vs hosted HTTPS:* Relative paths will not resolve in Outlook and must use hosted absolute HTTPS URLs.
- **Apple Mail (`NOT_TESTED`):**
  - *Inline styles & max-width:* macOS Mail and iOS Mail reliably support inline CSS, `max-width:600px;`, `margin:0 auto;`, and fluid `width:100%; height:auto;` images, though Dark Mode color inversion and iOS dynamic type / automatic font scaling (`-webkit-text-size-adjust:100%;` is included) should be checked visually.
  - *Image blocking:* Mail Privacy Protection (MPP) pre-fetches or blocks remote images depending on user privacy settings; `alt` text provides context when images are withheld.
  - *Local links vs hosted HTTPS:* Relative paths only work for local browser preview and must be updated to hosted absolute HTTPS URLs before sending.

## Hosted HTTPS deployment steps (before live send)

1. Upload the contents of this folder (`assets/` and `pages/`) to a stable HTTPS origin.
2. Replace `src="assets/logo.png"` and `src="assets/hero.png"` in `index.html` with their absolute `https://...` URLs.
3. Replace `href="pages/planner.html"`, `href="pages/focus.html"`, and `href="pages/reflect.html"` in `index.html` with their absolute `https://...` URLs.
4. Verify HTTPS accessibility, link-tracking redirects, and test sends across Gmail, Outlook, and Apple Mail before full distribution.
