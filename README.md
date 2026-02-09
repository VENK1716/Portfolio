# Portfolio

A simple, fast portfolio site — no build step required.

## Run locally

- **Option 1:** Open `index.html` in your browser (double-click or drag into Chrome/Edge/Firefox).
- **Option 2:** Use a small local server for best behavior (e.g. live reload, correct paths):
  - With Python: `python -m http.server 8000` then visit http://localhost:8000
  - With Node: `npx serve .` then visit the URL it prints

## Customize

1. **Your name & copy** — Edit `index.html`: hero title, about text, and footer.
2. **Skills** — Update the list in the “Skills & tools” section.
3. **Projects** — Replace the three placeholder cards with your real projects; set the “Live” and “Code” links.
4. **Contact** — Change the email and add your GitHub and LinkedIn URLs in the Contact section.
5. **Styling** — Tweak colors and fonts in `styles.css` (see the `:root` variables at the top).

## Put your portfolio on the web

Your site is just HTML, CSS, and JS—no build step—so any static host works. Two simple options:

### Option A: Netlify (easiest, no Git required)

1. Go to **[netlify.com](https://www.netlify.com)** and sign up (free).
2. Drag and drop your **portfolio folder** (the one that contains `index.html`) onto the Netlify dashboard.
3. Netlify will give you a URL like `https://random-name-123.netlify.app`. You can change it in **Site settings → Domain management → Edit site name** (e.g. `surya-portfolio.netlify.app`).
4. Optional: Under **Domain management** you can add a custom domain (e.g. `www.yourname.com`) if you own one.

No build command or build output directory needed—Netlify serves your files as-is.

### Option B: GitHub Pages (free, good if you use Git)

1. Create a **GitHub** account if you don’t have one, then create a **new repository** (e.g. `portfolio`).
2. On your PC, open a terminal in your portfolio folder and run:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
   git push -u origin main
   ```
   Replace `YOUR_USERNAME` with your GitHub username.
3. On GitHub: open the repo → **Settings** → **Pages**.
4. Under **Source** choose **Deploy from a branch**.
5. Branch: **main**, folder: **/ (root)**. Save.
6. After a minute or two, your site will be at:  
   `https://YOUR_USERNAME.github.io/portfolio/`

### After it’s live

- Share the URL on your resume, LinkedIn, and with recruiters.
- To update the site: edit files locally, then either drag the folder again on Netlify or run `git add .`, `git commit -m "Update"`, `git push` for GitHub Pages.

Enjoy your portfolio.
