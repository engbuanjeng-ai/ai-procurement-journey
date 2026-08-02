# AI Procurement Journey

A personal blog documenting one procurement professional's journey learning AI — courses, tools, prompt engineering, and career lessons. Built with [Astro](https://astro.build) as a fully static site (no backend, no database).

## Project structure

```
src/
  components/        Nav, Footer, Hero, PostCard, AboutSection, ContactSection
  content/
    blog/             Blog posts (Markdown files)
  content.config.ts   Blog collection schema (title, date, category, description)
  layouts/
    BaseLayout.astro  Shared <head>, SEO/Open Graph tags, fonts
  pages/
    index.astro       Home page (hero, latest posts, about, contact)
    blog/
      index.astro     Blog listing page (/blog)
      [slug].astro    Individual post page (/blog/your-post-slug)
  styles/
    global.css        Design tokens (colors, fonts, spacing) and shared styles
public/               Static assets (favicon, og-image.svg)
```

## Adding a new blog post

1. Create a new Markdown file in `src/content/blog/`, e.g. `src/content/blog/my-new-post.md`.
   The filename (without `.md`) becomes the post's URL slug, so `my-new-post.md` → `/blog/my-new-post`.
   Use lowercase, hyphen-separated filenames.

2. Add frontmatter at the top of the file, then write your post in Markdown below it:

   ```markdown
   ---
   title: "My New Post Title"
   date: 2026-07-08
   category: "AI Tools"
   description: "One or two sentences summarizing the post — used on cards and for SEO."
   ---

   Your post content goes here, written in normal Markdown:
   headings with `##`, **bold**, *italic*, lists, links, etc.
   ```

   Frontmatter fields:
   - `title` — the post title (required)
   - `date` — publish date, `YYYY-MM-DD` (required, used for sorting — newest first)
   - `category` — a short label shown as a tag, e.g. "Case Study", "AI Tools", "Prompting" (required)
   - `description` — short summary shown on post cards and in search engine results (required)
   - `draft` — set to `true` to hide a post from the site while you're still writing it (optional, defaults to `false`)

3. Save the file. The post automatically appears on the home page (if it's one of the 3 newest) and on `/blog`, with no other code changes needed.

4. Run `npm run dev` to preview it locally before publishing.

## Setting up the contact form

The contact form on the home page (`/#contact`) posts to [Formspree](https://formspree.io), a free service for handling form submissions on static sites, with a `mailto:` fallback if the request fails.

1. Create a free account at [formspree.io](https://formspree.io) and create a new form.
2. Copy your form ID (the part after `/f/` in the endpoint URL Formspree gives you).
3. Open `src/components/ContactSection.astro` and replace `YOUR_FORM_ID` with your real form ID:

   ```js
   const formspreeId = 'YOUR_FORM_ID';
   ```

Until you do this, submissions will fail silently over the network and the form will automatically fall back to opening the visitor's email client addressed to `eng.buan.jeng@gmail.com` instead.

## Local development

```bash
npm install
npm run dev
```

Visit `http://localhost:4321` to view the site. Astro will hot-reload as you edit files.

```bash
npm run build    # builds the static site into dist/
npm run preview  # serves the built dist/ folder locally, to sanity-check the production build
```

## Deploying for free

This is a static site (`npm run build` outputs plain HTML/CSS/JS into `dist/`), so it can be hosted for free on either Netlify or Vercel.

### Option A: Netlify

1. Push this project to a GitHub (or GitLab/Bitbucket) repository.
2. Go to [app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**.
3. Connect your Git provider and select the repository.
4. Netlify auto-detects Astro. Confirm these build settings if asked:
   - **Build command:** `npm run build`
   - **Publish directory:** `dist`
5. Click **Deploy**. Netlify gives you a free `*.netlify.app` URL immediately; you can attach a custom domain later under **Domain settings**.

### Option B: Vercel

1. Push this project to a GitHub (or GitLab/Bitbucket) repository.
2. Go to [vercel.com/new](https://vercel.com/new) and import the repository.
3. Vercel auto-detects Astro and sets:
   - **Build command:** `npm run build`
   - **Output directory:** `dist`
4. Click **Deploy**. Vercel gives you a free `*.vercel.app` URL; add a custom domain later under **Project Settings → Domains**.

Either way, every push to your main branch automatically triggers a new deploy — you don't need to run any deploy command by hand.

### Before your first deploy

- Update `site` in `astro.config.mjs` to your real deployed URL (used for SEO canonical links and Open Graph tags):

  ```js
  export default defineConfig({
      site: 'https://your-real-domain.com',
  });
  ```

- Replace `YOUR_FORM_ID` in `src/components/ContactSection.astro` as described above so the contact form actually delivers messages.
- Optionally replace `public/og-image.svg` with a real 1200×630 PNG/JPG image for richer link previews on social media and messaging apps.
