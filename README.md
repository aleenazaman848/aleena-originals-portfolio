# ALEENA ORIGINALS – Portfolio Website

Personal portfolio of Aleena Bibi. A static website (HTML, CSS and JavaScript only). There is no build step, so it deploys on Vercel as it is.

## Project structure

```
index.html     page shell (head, header, empty <main>)
styles.css     all styling and animations
script.js      all content and behavior (pages are rendered from here)
assets/        hero.jpg, about.jpg, creative.jpg, Aleena_CV.pdf
favicon.svg    browser tab icon
vercel.json    Vercel settings (caching and security headers)
package.json   optional, only for the local preview command
```

## Run it locally

Open `index.html` in a browser, or run a local server:

```
npm run dev
```

(or `python3 -m http.server 3000` and open http://localhost:3000)

## Deploy on Vercel (recommended: through GitHub)

1. Create a free account at https://github.com and a new **public** repository, for example `aleena-portfolio`.
2. Upload all files of this folder to the repository (**Add file > Upload files**, drag the contents of the folder, **Commit changes**). `index.html` must be at the top level of the repository, not inside another folder.
3. Create a free account at https://vercel.com (you can sign in with GitHub).
4. Click **Add New > Project**, choose your repository and click **Import**.
5. Leave the settings as they are:
   - Framework Preset: **Other**
   - Build Command: leave empty
   - Output Directory: leave empty
   - Root Directory: `./`
6. Click **Deploy**. After about a minute you will get a public link like `https://aleena-portfolio.vercel.app`.
7. Every time you change a file in GitHub, Vercel redeploys automatically.

### Alternative: Vercel CLI

```
npm i -g vercel
vercel        # first deployment (preview)
vercel --prod # production deployment
```

## How to edit

- **Email, bio, education, projects, internships:** `script.js` (search for the text you want to change).
- **Project progress bars and sensor status:** the `CFG` object at the top of `script.js`.
- **Skill labels:** the `S` list at the top of `script.js`. Tags: `p` = project experience, `a` = academic experience, `l` = currently learning.
- **LinkedIn and GitHub buttons:** add them in the `contact` page in `script.js`, for example:
  `<a class="btn" href="https://www.linkedin.com/in/your-name">LinkedIn</a>`
- **Photos:** replace `assets/hero.jpg`, `assets/about.jpg`, `assets/creative.jpg` (keep the same file names).
- **CV:** replace `assets/Aleena_CV.pdf` (keep the same file name).
- **Colors:** the variables at the top of `styles.css` (`--red`, `--bg`, and so on).

## After deployment

- Open the link in a private window and on your phone, and click through every page.
- Optional: add a social preview image. Add this line inside `<head>` in `index.html`, using your real address:
  `<meta property="og:image" content="https://YOUR-SITE.vercel.app/assets/hero.jpg">`
- Optional: add a custom domain in Vercel under **Settings > Domains**.

## Notes

- Pages use hash links such as `/#millguard`, so no extra routing configuration is needed.
- The dashboard values on the project page are sample DEMO DATA, not live readings.
- Fonts (Bebas Neue and Figtree) load from Google Fonts, so the site needs an internet connection.
