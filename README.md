# frameify-site

The website for Frameify, the iPhone app for exact Instagram layouts:
a landing page, the privacy policy and the support page. App Store Connect
links to the last two.

Plain HTML and CSS, no build step. GitHub Pages serves the `main` branch root.

| Page | URL |
| --- | --- |
| Home | https://chloespritz.github.io/frameify-site/ |
| Privacy policy | https://chloespritz.github.io/frameify-site/privacy/ |
| Support | https://chloespritz.github.io/frameify-site/support/ |

The look follows the app: every card is a print with a white border on
luster paper (`.print` and `.plate` in `assets/site.css`). Brand colours and
the logo come from the app's logo files: ink `#0E0E10`, bone `#F4F2EE`,
orange `#FF5A36`. The font is Archivo (SIL Open Font License, `assets/fonts/OFL.txt`),
served from the site so no visitor data goes to a font service.

The privacy policy matches the app's privacy manifest (no data collected,
no tracking). If the app ever changes that, update `privacy/` first.
