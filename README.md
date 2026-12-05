# Tzmicha · צמיחה

A site for learning to invest, in English and Hebrew. It has a paper-money stock simulator, a trading lab (short selling, market vs. limit orders, stop loss) and interactive charts. The whole site is one file, `index.html`, and runs on GitHub Pages as is.

## Language

The language button in the header, the welcome screen and Settings switches the site between English (`dir="ltr"`) and Hebrew (`dir="rtl"`) without a reload. The browser remembers the choice. To open the site in a set language, add `?lang=en` or `?lang=he` to the address. If nothing is saved yet, the site uses the browser's language. Your progress carries over when you switch.


https://github.com/user-attachments/assets/89ef3449-c8d3-404a-8f6e-4b82478b4a0b

https://github.com/user-attachments/assets/f90335ff-a2ff-409f-b528-f62de8490e2d




## Finnhub API key (optional)

No API key is stored in the code. Each user pastes their own free key in **Settings → Price source**. It is saved only in that user's browser.

- Get a key: sign up at <https://finnhub.io/register>, confirm your email, and copy the key from <https://finnhub.io/dashboard>.
- A key gives faster, steadier quotes and adds company data with charts: P/E, EPS, dividend yield, beta, market cap, 52-week range, margin, growth and ROE.
- Without a key, prices and history come from Yahoo Finance through public CORS proxies, which are sometimes slow or down.
- **Never commit your key to the repository.**

## External libraries and services

- [Chart.js 4.4.1](https://www.chartjs.org/) from the jsDelivr CDN. If it can't load, simple SVG charts are shown instead.
- Google Fonts (Rubik, Assistant).
- Finnhub (`/quote`, `/stock/metric`, `/stock/profile2`, `/search`), only when the user provides a key.
- Yahoo Finance chart and search endpoints through `corsproxy.io`, `api.allorigins.win` and `api.codetabs.com`.

## Accessibility

The site is built and tested against Israeli Standard IS 5568, which is based on WCAG. It targets WCAG 2.1 AA, which also covers the WCAG 2.0 AA level the law requires.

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
