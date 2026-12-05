# Tzmicha · צמיחה

A bilingual (English / Hebrew) learn-to-invest site with a paper-money stock simulator, a trading lab (short selling, market vs. limit orders, stop loss) and interactive charts. Everything is in **one HTML file** (`index.html`), ready for GitHub Pages.

**Language switching:** the button in the header (and in the welcome screen and Settings) switches the whole site between English (`dir="ltr"`) and Hebrew (`dir="rtl"`) instantly, without reloading. The choice is remembered in the browser. To open in a specific language, add `?lang=en` or `?lang=he` to the address. With no choice saved, the site follows the browser language. Progress is shared between the two languages.


https://github.com/user-attachments/assets/89ef3449-c8d3-404a-8f6e-4b82478b4a0b

https://github.com/user-attachments/assets/f90335ff-a2ff-409f-b528-f62de8490e2d




## Finnhub API key (optional)

No API key is stored in the code. Each user pastes their own free key in **Settings → Price source**. It is saved only in that user's browser.

- Get a key: sign up at <https://finnhub.io/register>, confirm your email, and copy the key from <https://finnhub.io/dashboard>.
- With a key you get faster, steadier quotes plus company data (P/E, EPS, dividend yield, beta, market cap, 52-week range, margin, growth, ROE) with charts.
- Without a key, prices and history come from Yahoo Finance through public CORS proxies. These can be slow or unavailable at times.
- **Never commit your key to the repository.**

## External libraries and services

- [Chart.js 4.4.1](https://www.chartjs.org/) from the jsDelivr CDN. If it can't load, simple SVG charts are shown instead.
- Google Fonts (Rubik, Assistant).
- Finnhub (`/quote`, `/stock/metric`, `/stock/profile2`, `/search`), only when the user provides a key.
- Yahoo Finance chart and search endpoints through `corsproxy.io`, `api.allorigins.win` and `api.codetabs.com`.

## Accessibility

Built and tested against the Israeli Standard **IS 5568** (based on WCAG). The target is **WCAG 2.1 AA**, which also covers the WCAG 2.0 AA legal baseline.

- Automated: axe-core 4.14 (WCAG 2.0/2.1 A + AA + best practices) on every screen and dialog, in both languages. Result: 0 violations, also with high contrast and 150% text.
- Manual: keyboard-only use, a skip link, a focus trap in dialogs with focus returned on close, reflow at 320px width with no horizontal scrolling, text alternatives for charts, and correct `lang`/`dir` handling.
- In-app: an accessibility statement (Settings → Accessibility & display, and at the bottom of the home page) plus text size, high contrast and reduce-motion options.
- To show a contact email in the statement, set `const A11Y_CONTACT = 'you@example.com';` near the top of the `<script>` in `index.html`.

## Content

The lessons, tips and coach rules are written in our own words, based on:

- *Saving and Investing*, U.S. SEC
- *Investing For Dummies*, 6th ed., Eric Tyson
- *Growing Money Wisely*, SIAS
- *The Guide Before the Money* (המדריך שלפני הכסף), Wise Academy

YouTube links point to videos by outside creators and are not endorsements.

**Educational tool only. Not investment advice.**
