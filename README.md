# Mariam Hassani Maumba — Portfolio Website

A premium, responsive, single-page portfolio for a Monitoring, Evaluation and Research
Professional. Pure HTML/CSS/JavaScript — no build step, no dependencies to install.

## File structure

```
mariam-portfolio/
├── index.html          All page content (Home, About, Skills, Services, Projects,
│                        Education/Experience, Testimonials, Blog, FAQ, Contact)
├── css/style.css        Design tokens, layout, dark mode, animations
├── js/script.js          Theme toggle, nav, scroll reveal, filters, search, FAQ, form
├── assets/cv/            Placeholder CV — REPLACE with your real CV PDF (same filename)
├── robots.txt            Search-engine crawl rules
├── sitemap.xml            Sitemap for SEO
└── netlify.toml            Netlify hosting config
```

## Before you publish — checklist

1. **Replace the CV.** Swap `assets/cv/Mariam-Hassani-Maumba-CV.pdf` with your real,
   up-to-date CV, keeping the exact same filename (or update the two `href` links in
   `index.html` that point to it).
2. **Real contact details.** In `index.html`, update the email, phone, and LinkedIn URL
   in the Contact section and footer (search for `hello@mariammaumba.com`,
   `+255 000 000 000`, and the LinkedIn link).
3. **Contact form.** The form currently shows a friendly confirmation message but does
   not send email (no backend). Easiest free options:
   - **Netlify Forms** (if hosting on Netlify): add `data-netlify="true"` and a hidden
     `form-name` input to the `<form id="contactForm">` tag — Netlify then emails you
     submissions automatically, no code required.
   - **Formspree** (formspree.io): change the form's `action` to your Formspree
     endpoint and method to `POST`.
4. **Photo.** The About section currently uses a styled "MHM" placeholder monogram
   instead of a photo. To add a real photo, replace `.portrait-placeholder` in
   `index.html` with an `<img>` tag pointing to a photo in `assets/img/`.
5. **Social preview image.** Add a 1200×630px image at `assets/img/og-cover.jpg` for
   link previews on LinkedIn/Twitter/Facebook (referenced in the Open Graph tags).
6. **Domain references.** Replace `https://mariammaumba.com` in `index.html`,
   `sitemap.xml`, and `robots.txt` with your actual domain once you have one.
7. **Testimonials.** Replace the three placeholder testimonials with real quotes once
   available.

## Features included

- Dark/light mode with system-preference detection and persistence
- Scroll-triggered reveal animations, animated counters, and animated skill meters
- Project filtering by category + client-side site search (skills, services, projects, articles)
- FAQ accordion, sticky/blurred nav with active-section highlighting
- Mobile-responsive hamburger navigation, back-to-top button, loading screen
- SEO: meta description/keywords, Open Graph + Twitter Card tags, JSON-LD Person
  structured data, sitemap.xml, robots.txt
- Accessibility: skip-to-content link, visible focus states, semantic landmarks,
  `aria-*` attributes on interactive components, reduced-motion support

## Local preview

No build tools needed. Just open `index.html` in a browser, or serve it locally:

```bash
cd mariam-portfolio
python3 -m http.server 8080
# visit http://localhost:8080
```

---

## Free deployment guide (GitHub + Netlify)

### Step 1 — Put the site on GitHub

1. Create a free account at [github.com](https://github.com) if you don't have one.
2. Click **New repository** → name it e.g. `mariam-portfolio` → set it to **Public** →
   click **Create repository**.
3. Upload the files: on the new repo page, click **uploading an existing file**, then
   drag in the entire contents of this `mariam-portfolio` folder (keep the folder
   structure — `css/`, `js/`, `assets/`, `index.html`, etc.). Commit the changes.

   *(Alternative, using Git on your computer:)*
   ```bash
   cd mariam-portfolio
   git init
   git add .
   git commit -m "Initial portfolio site"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/mariam-portfolio.git
   git push -u origin main
   ```

### Step 2 — Deploy on Netlify (free)

1. Go to [netlify.com](https://www.netlify.com) and sign up (you can sign up directly
   with your GitHub account — this is the fastest option).
2. Click **Add new site → Import an existing project**.
3. Choose **GitHub**, authorize Netlify, and select your `mariam-portfolio` repository.
4. Build settings: leave **Build command** empty and set **Publish directory** to `.`
   (this is a static site — nothing needs to be built). Click **Deploy site**.
5. Netlify will give you a live URL like `https://random-name-123.netlify.app` within
   about a minute. Every time you push changes to GitHub, Netlify redeploys automatically.
6. **Custom domain (optional):** In Netlify, go to **Domain settings → Add a custom
   domain**, and follow the DNS instructions if you own a domain (e.g. from
   Namecheap or Google Domains). Netlify also provides free HTTPS automatically.
7. **Enable the contact form for free:** In `index.html`, add `data-netlify="true"` to
   the `<form id="contactForm">` tag and add
   `<input type="hidden" name="form-name" value="contact">` as its first child, then
   redeploy. Submissions will appear under **Forms** in your Netlify dashboard, and you
   can turn on email notifications for free.

### Alternative: GitHub Pages (also free, no Netlify account needed)

1. In your GitHub repository, go to **Settings → Pages**.
2. Under **Source**, choose the `main` branch and `/ (root)` folder → **Save**.
3. GitHub will publish your site at `https://YOUR-USERNAME.github.io/mariam-portfolio/`
   within a few minutes.
4. Note: GitHub Pages doesn't support built-in form handling, so use Formspree (or a
   similar free form backend) for the contact form if you deploy this way.

That's it — the site is fully static, so either option hosts it for free with no
ongoing cost.
