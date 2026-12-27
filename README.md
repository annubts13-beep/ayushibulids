# Ayushi Kumari: portfolio

Personal portfolio of Ayushi Kumari, web developer (React, Next.js, WordPress, Shopify, Webflow) and AI and automation enthusiast.

## Stack

- Next.js (App Router) and TypeScript, statically rendered
- GSAP ScrollTrigger for scroll scenes, Lenis for smooth scrolling
- Matter.js for the contact tag pit (loaded only when it comes into view)
- Plain CSS with custom properties

## Run locally

Needs Node.js 20 or newer.

```bash
npm install
npm run dev
```

Open http://localhost:3000. Before pushing, run `npm run typecheck` and `npm run build`.

## Edit the content

All text, jobs, skills, projects and links are in `lib/data.ts`. Images are in `public/images`.

To give a project a screenshot, save a 1280 px wide image in `public/images` and set `image` on that project. Projects without `image` show a typographic `poster` instead.

## Structure

```
app/           page, layout, SEO files, contact API route
components/    one file per section, plus shared Heading, DevCard, TagPit
lib/data.ts    all content
public/images  photo and project screenshots
```

## Contact form

The form works without setup: it opens the visitor's email app with the message filled in. To have messages delivered straight to an inbox, create a [Resend](https://resend.com) API key and set the variables from `.env.example` in Vercel.

## Deploy

The repository is meant to be connected to a Vercel project with the default Next.js settings. Pushes to `main` deploy to production, and other branches get preview URLs.

To set it up elsewhere: import the repository at vercel.com/new and deploy. No environment variables are required.

## Accessibility

Keyboard navigable, with visible focus states. Visitors who prefer reduced motion get a still version of each scene.
