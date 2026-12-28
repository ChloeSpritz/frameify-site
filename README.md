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

The look is one joined sheet of rounded panels (`.sheet` and `.panel` in
`assets/site.css`): light cards joined by hairlines on full black, heavy
Archivo headlines, black and white photography and orange as the only colour.
Colours are black `#000000` behind the panels, ink `#0E0E10`, bone `#F4F2EE` and orange `#FF5A36`; text on orange
is ink. `dunes.jpg` and `dunes-orange.jpg` are generated placeholders to swap
for real photographs. The font is Archivo (SIL Open Font License, `assets/fonts/OFL.txt`),
served from the site so no visitor data goes to a font service.

The privacy policy matches the app's privacy manifest (no data collected,
no tracking). If the app ever changes that, update `privacy/` first.
