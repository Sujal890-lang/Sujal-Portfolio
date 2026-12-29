# Sujal Kumar — Developer Portfolio

A responsive Next.js portfolio and project hub for AI/ML, data analytics, and software development.

## Included

- Responsive dark portfolio layout
- Hero, about, featured CounterPoint AI placeholder, project grid and category filters
- Skills and internship experience sections
- GitHub, LinkedIn, and email links
- Resume-ready navigation (add the real PDF when available)
- Contact form that prepares an email in the visitor's default mail app
- SEO metadata and custom 404 page

## Requirements

- Node.js 20.9 or newer
- npm
- GitHub account
- Vercel account for deployment

## Run locally

```bash
npm install
npm run dev
```

Open http://localhost:3000.

## Production build

```bash
npm run build
npm start
```

## Personalize before publishing

Edit `src/data/portfolio.ts` to update your details and project links.

1. Replace the hero photo placeholder with your approved photograph. A simple way is to put an optimized image at `public/images/profile.jpg`, then update `Hero.tsx` to use `next/image`.
2. Add the verified CounterPoint AI demo and repository URLs in `projects` and update `ProjectGrid.tsx` to show working links.
3. Replace the AI Judge placeholder with the real judge summary. Do not invent results or scores.
4. Add your resume PDF at `public/resume/Sujal-Kumar-Resume.pdf`, then add a Resume link in `Navbar.tsx` or `Hero.tsx`.
5. Add the verified IPL and Mutual Fund project URLs when available.
6. Check all project descriptions and internship details for accuracy.

## Deploy to Vercel

### Option A — GitHub import (recommended)

1. Create a new GitHub repository named `sujal-portfolio`.
2. Extract this ZIP.
3. In the project folder, run:

```bash
git init
git add .
git commit -m "Build personal portfolio"
git branch -M main
git remote add origin https://github.com/Sujal890-lang/sujal-portfolio.git
git push -u origin main
```

4. Sign in to Vercel and choose **Add New → Project**.
5. Import `Sujal890-lang/sujal-portfolio`.
6. Keep the detected Next.js framework and default build settings.
7. Click **Deploy**.
8. After deployment, open the generated `*.vercel.app` URL and test every section and link.

### Option B — Vercel CLI

```bash
npm install -g vercel
vercel
vercel --prod
```

Follow the CLI prompts and link the project to your Vercel account.

## Connect a custom domain

1. Buy or use a domain you own from a domain registrar.
2. In Vercel, open the project → **Settings → Domains**.
3. Enter your domain, for example `sujalkumar.dev` (only if you own it).
4. Follow the exact DNS records Vercel displays. DNS values depend on your registrar and domain setup; do not copy guessed records.
5. Verify the domain in Vercel and wait for DNS propagation.
6. Set the preferred primary domain in Vercel and test HTTPS.

## Contact form note

The current form uses `mailto:` and opens the visitor's email app. It does not store or send messages through a server. For a hosted form endpoint, configure a provider/server route and store private credentials in Vercel Environment Variables. Never expose private API keys in browser code.

## Before sharing with recruiters

- Add a real profile photo and resume PDF.
- Confirm CounterPoint AI information before enabling its links or judge summary.
- Test on mobile and desktop.
- Check the deployed domain, social links, email, and project demos.
- Run `npm run build` before pushing changes.
