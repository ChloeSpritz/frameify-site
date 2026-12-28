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
Archivo headlines, and orange as the only colour outside the photographs.
Colours are black `#000000` behind the panels, ink `#0E0E10`, bone `#F4F2EE` and orange `#FF5A36`; text on orange
is ink. The photographs (`helmet.jpg`, `shadow.jpg`, `stairs.jpg`, `sunset.jpg`) are
Chloe Spritz's, resized for the web without their metadata. The two
`-slide.jpg` files also went through the app's Slide 100 film and Silver 3200 grain. The font is Archivo (SIL Open Font License, `assets/fonts/OFL.txt`),
served from the site so no visitor data goes to a font service.

The privacy policy matches the app's privacy manifest (no data collected,
no tracking). If the app ever changes that, update `privacy/` first.

When `site.css` changes, raise the number in `site.css?v=3` on all three pages.
Browsers keep the old file for a while, and the new pages look broken with it.
