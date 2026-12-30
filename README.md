# Muhammad Faiz Portfolio

A static, responsive portfolio for Muhammad Faiz, presenting backend engineering and practical DevOps experience.

## Project files

- `index.html` contains the portfolio sections and content.
- `css/colors.css` and `css/style.css` provide the existing visual theme and custom styles.
- `js/main.js` handles the theme toggle, typewriter, project filters, project details modal, mobile navigation, and contact form.
- `assets/images/{icons,logos,certs}/` contains the profile image, project screenshots, and NexVolt logo used by the page.
- `cv/Faiz_CVV.pdf` is the current downloadable CV.

## Run locally

Open `index.html` in a browser, or serve the project directory with a local static HTTP server. The page loads Tailwind, Font Awesome, and Google Fonts from their CDNs.

## Deploy

Netlify copies `index.html`, `css/`, `js/`, `assets/` and `cv/` into `dist/` and publishes that folder. When you add a new top-level file or folder to the site, add it to the build command in `netlify.toml` too.
