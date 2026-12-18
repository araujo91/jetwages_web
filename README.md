# JetWages web

Static marketing and support pages for JetWages (GitHub Pages–style layout).

## Main files

- **`index.html`** — Live marketing landing: hero, how it works, features, screenshots, privacy, FAQ, and App Store / Google Play links. The top bar uses the Apple and Android marks in **`graphics/`**. The hero, closing section, and footer still use the badges in **`graphics/badges/`**. Screenshots come from **`screenshots/MainPage/`** and **`graphics/Instructions/`**. App terminology is Pie View, Basic / Sector / Commission / Extras / Deductions.
- **`index.css`** — Stylesheet for the live landing page (extracted from the page; not inlined). Shares the site design tokens (light/dark).
- **`fonts.css`** and **`fonts/`** — Self-hosted DM Sans and Space Grotesk (SIL Open Font License). The landing page, payslip cleaner, and share calculator load these instead of the Google Fonts stylesheet.
- **`constants-init.js` / `constants.js`** — Site URLs, `data-const` link resolution, and the landing-page airline checker. Support levels live in `constants.js` (`airlineGroups`, `airlineCountrySupport`).
- **`theme.js`** — Colour theme helper for pages that use the shared `.theme-toggle` control. The live landing embeds its own Auto → Light → Dark toggle in-page.
- **`instructions.html`** / **`instructions.css`** — One-page feature guide (Start, Pay, Roster, A day, The month, Other crew, Look after it). On a wide screen the section buttons stay in a row under the header. On a phone they collapse into an “On this page” menu. Shots live under **`graphics/Instructions/`**: welcome and phone setup, Home, Friends QR, pay and tax settings, leave across several days, Pie View, Stats, Sales Comparison, Distance Calculator, the Settings list, backup, and the Swap board steps in **`graphics/Instructions/swap/`**. Sections that still need a shot keep a named placeholder.
- **`screenshots/MainPage/`** — Landing gallery images (welcome, calendar, stats, pie).
- **`privacy-policy.html`**, **`terms.html`**, **`licenses.html`** — Supporting pages with their own CSS (`privacy-policy.css` is shared by privacy and terms; **`licenses.css`**) using the same design tokens.
- **`incognito.html`** — Payslip cleaner for the airline form. The PDF stays in the browser. Typed personal values are replaced with placeholders, then the cleaned file is checked at `https://incognito.jetwages.com` (that check is not stored). If that check cannot be reached, the download stays off. Link: [jetwages.com/incognito.html](https://www.jetwages.com/incognito.html).
- **`shares.html`** — Standalone share-scheme takeover calculator. A JetWages banner at the top and bottom links to [jetwages.com](https://www.jetwages.com/), with App Store and Google Play badges. Enter a monthly SAYE amount for SAYE24, SAYE25 and SAYE26, pick an expected Effective Date month, and enter a BAYE / Performance share count. SAYE is the Court Sanction exercise (the former Choice A). The estimated outcome for SAYE lists amount saved, cash for shares, cost of shares, profit on shares, savings returned, and compensation. BAYE / Performance is the share count × £7.15 and has no compensation line. The full calculation is one table: each SAYE scheme, then a BAYE / Performance column, then a total that includes that payout. Amounts stay in `localStorage` under `saye-calc-v3` (older saves were a list of monthly amounts; a new save also keeps the share count). Figures are before tax and assume every SAYE contribution was paid.
- **`privacy-policy.md`** — Markdown source of the privacy & data policy (keep in step with the HTML).

## Archive (kept in git, not published)

- **`_archive/`** — Previous landing and privacy pages (`index.html`, `index.css`, `privacy-policy.html`), kept for reference only.
- On **GitHub Pages** (Jekyll), folders that start with `_` are **not published**, so these files stay in the repo but are not available online. Do **not** add a root `.nojekyll` file, or the archive would become public.
- Archived HTML includes `noindex, nofollow` as a backup if the folder is ever served by a non-Jekyll host. Asset paths point at the live site root via `../`.

## Design-system colour palette

All page stylesheets (`index.css`, `instructions.css`, `licenses.css`, `privacy-policy.css`) share the same CSS variables. Theme follows **`prefers-color-scheme`**, and can be forced with **`data-theme="light"`** or **`data-theme="dark"`** on `<html>`.

| Token | Role |
| --- | --- |
| `--bg` | Page background |
| `--panel` | Cards / elevated surfaces |
| `--text` / `--muted` | Body / secondary text |
| `--brand` / `--brand-2` | Primary CTAs & links / hover |
| `--primary-muted` | Soft selected / chip states |
| `--green` / `--red` / `--accent` | Success / error / highlight |
| `--grad-a` → `--grad-b` | Chart / hero gradients; also `.btn-grad` fill |
| `--surface-muted` | Quiet surfaces |
| `--border` / `--border-muted` | Dividers |
| `--on-primary` | Text on brand (or accent) fills — navy in light, `#0d2130` in dark |

## Latest change

- **Top bar store marks:** the landing header links to the App Store and Google Play with `graphics/Apple_logo_black.svg` and `graphics/Android_robot.svg`. The black Apple mark is used because it reads on the white bar; in a dark theme it is drawn white. The grey Apple file is not used. Those pictures stay store links. Credit sits in the landing footer and on `licenses.html`: Apple logo, original Rob Janoff, public domain, via Wikimedia Commons; Android robot, Google Inc., CC BY 3.0, via Wikimedia Commons. The hero, closing section, footer badges, and share calculator still use `graphics/badges/`. Store pictures have a fixed width and height so the row stays side by side and the closing pair stays centred. On a narrow screen the hero badges are centred above the “See how it works” button.

- **Store listings:** the landing page and the share calculator no longer ask people to sign up. The hero, closing section, and footer use the App Store and Google Play badges (`graphics/badges/`). The top bar uses the Apple and Android marks described above. App Store: [apps.apple.com/gb/app/jetwages/id6748040428](https://apps.apple.com/gb/app/jetwages/id6748040428). Google Play: [play.google.com/store/apps/details?id=com.jetwages.app](https://play.google.com/store/apps/details?id=com.jetwages.app&hl=en_GB). The same addresses are `appStore` and `googlePlay` in `constants.js`.

- **Phone layout:** on a narrow screen the top bar uses slightly smaller type, on the landing page and on the instructions page. The instructions section buttons collapse into an “On this page” menu so the guide stays on screen. Choosing a section still jumps to Start, Pay, Roster, A day, The month, Other crew, or Look after it, and the closed menu names the section in view.

- **Instructions:** the Fingerprint or Face ID block is removed. The section buttons are one size and stay under the header while the page scrolls, so a tap still jumps to Start, Pay, Roster, A day, The month, Other crew, or Look after it.

- **Instructions:** welcome, set up this phone, Pay, Tax, leave across several days, and Backup now use screenshots. The worked-off patterns section is gone from the page, including the Settings list line.

- **Instructions:** the second screenshot set is on the page. Range, a calendar year before and after tax, Stats, Sales Comparison, the Friends QR, Distance Calculator, and the Settings list replace those placeholders. The November month pie replaces the October before-tax shot, and the Home day-off pair replaces the earlier Friends corner and swipe. Sign-in, pay and tax settings, roster patterns, fingerprint, and backup still need a shot.

- **Instructions:** Home, Pie View, and Swap board screenshots from the new set are on the instructions page. Day-by-day Home, the Friends corner and swipe, before-tax and after-tax Pie View, and the Swap steps (month, post or offer, rest check, your post, accept or reject, airline confirmed) replace the matching placeholders. The older Pie View shot stays in `graphics/Instructions/` and is no longer used on the page.

- **November pages on the secured site:** the one-page instructions, the 15 November privacy policy, the 17 November terms (a subscription lasts 1 month or 1 year, renews unless cancelled at least 24 hours before the period ends, and a store refund can be requested within 14 days), and the matching landing links now sit on the pages that already host the fonts and send the content-security policy. The payslip cleaner stays on PDF.js 4.10.38, and the cleaned download stays off when the leftover check cannot be reached.

- **Site headers and fonts:** published pages send a referrer policy and a content-security policy in the document. DM Sans and Space Grotesk are files in `fonts/`. GitHub Pages cannot set `Strict-Transport-Security` or `X-Frame-Options`; those still have to be added on the Cloudflare zone for `www.jetwages.com`, with `frame-ancestors 'none'` on the content-security policy.

- **Payslip cleaner** (`incognito.html`): if the leftover check cannot be reached, or the server does not answer OK, the cleaned file is not offered for download.

- **Payslip cleaner** (`incognito.html`): PDF.js is 4.10.38, loaded and checked by hash before a payslip is read. Font programs are not compiled with `eval`. The licence list records the same version.

- **Payslip cleaner** (`incognito.html`): a page for the airline form. Personal lines are replaced in the browser. The cleaned PDF can be sent to `incognito.jetwages.com` for a leftover National Insurance number, email, or sort code. That check is not stored. The original file is not uploaded.

- **Share scheme calculator** (`shares.html`): the SAYE estimated outcome lists a **Compensation** line with the amount paid for the extra shares. BAYE / Performance stays shares × £7.15, with no compensation.

- **Share scheme calculator** (`shares.html`): the full calculation is one table. BAYE / Performance is a column next to the SAYE schemes, and the total includes shares × £7.15. Rows that only apply to SAYE (payments and compensation months) are left blank for that column.

- **Share scheme calculator** (`shares.html`): the extra-months question and the Choice B compensation rule are gone. Enter a BAYE / Performance share count instead. The two results are **SAYE** (exercise on Court Sanction, the former Choice A) and **BAYE / Performance** (shares × £7.15). Monthly SAYE amounts already saved under `saye-calc-v3` still load.

- **Sharesave calculator** (`shares.html`): the script uses ordinary names (`monthlySavings`, `paymentsAtSanction`, `compensationMonths`). The SAYE sums are unchanged. Each banner links to the App Store and Google Play.

- **Airline checker:** The landing page asks for an airline, and for a base when that airline differs by country. It says whether support works, partly works, or is not available yet. An unsupported name opens the request form with the airline filled in. The list is in `constants.js`.

- **Privacy:** A saved copy, a locked copy, and the online backup include friend nicknames. Nicknames are not sent to the Friends service. Encrypted and online backups also include the tax code, student loan, and National Insurance category. A plain backup file still leaves those tax details out. The sign-in token stays on the phone. Last updated 25 October 2026.

- **Privacy:** Encrypted and online backups include the tax code, student loan, and National Insurance category. A plain backup file still leaves them out. The sign-in token stays on the phone. Fingerprint or Face ID is optional in the app settings, for anyone, because pay stays on the phone. Last updated 29 September 2026.

- **Privacy:** Tax code, student loan, and National Insurance category stay on the phone. Pie View can download public UK rate tables from `tax.jetwages.com`; that request sends no personal details and the service stores none.

- **Terms of Use** (`terms.html`) and **Privacy & Data Policy** updated for the live app: optional JetWages account (staff number), Swap board, Friends (E2E clocks), PDF parsing, calendar/camera permissions, and store subscriptions. Creating or signing into an account means the user accepts the current terms and data policy; pay tracking still works without an account. Landing privacy cards, FAQ, and “on your device” copy no longer say there is no login.


### Day-to-day workflow
\`\`\`bash
git add .
git commit -m "message"
git push gitea main       # work-in-progress, private
\`\`\`

### Publishing to GitHub
Only push to \`origin\` when a feature is finished and ready to go live:
\`\`\`bash
git push origin main
\`\`\`
