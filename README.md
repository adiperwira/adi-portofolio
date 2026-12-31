# Adi Porto

A static, responsive System Analyst portfolio built with Astro and Tailwind CSS. No client-side UI framework.

## Develop

Requires Node.js 22.23.4 or newer (`nvm use` selects Node 22).

```sh
npm install
npm run dev
```

## Build and deploy

```sh
npm run build
npm run preview
```

Deploy `dist/` to any static host. The build generates the homepage and a separate HTML page for every project. There is no backend or SPA rewrite requirement.

## Personalize

Edit the **`PORTFOLIO_DATA`** object in **`src/data/site.ts`** for names, navigation, all section copy, email, social URLs, experience, project case studies, and image URLs. The biography, roles, client names, and case studies are sample content; replace them before publishing. Update the year and availability there too.

Add a portrait URL to `about.portrait` to replace the intentionally designed placeholder. Put local images in `public/images/` and reference them as `/images/filename.webp`, or use an HTTPS image URL. Case-study blueprints and gallery artifacts are generated as static SVG from `projects[].diagram` and `projects[].artifacts`. Edit node labels and index-based edges in the data object. Set `projects[].image` to use a hero image instead; add optional gallery URLs and matching `galleryAlts` for supplementary images. Keep alt text descriptive.

Fonts are progressively loaded from Google Fonts with local system fallbacks. Self-host them if offline font delivery is required. Layout and interactions work without external assets. Styling lives in `src/styles/global.css`; design tokens are at the top.

The hero graph shows the seven-stage Software Development Life Cycle: Planning → Requirements Analysis → System Design → Development → Testing & UAT → Deployment → Maintenance. A dashed feedback loop returns to Planning. Edit its labels, node roles, normalized coordinates, edges, and highlighted lifecycle paths in `PORTFOLIO_DATA.graph`. Hover or focus a node to inspect it; click, tap, or press Enter to pin it. Click again or press Escape to unpin. Node roles are also included in accessible button names.

The canvas respects reduced-motion preferences, caps pixel density, and stops when offscreen or when the tab is hidden. Native links and static content work without JavaScript. Project navigation uses Astro view transitions where supported, with standard navigation as a fallback. Email copying needs localhost or HTTPS; a mailto link and visible email remain available.

## Verification

`npm run check` checks Astro and TypeScript. With the dev server running and Google Chrome installed, `npm run test:browser` checks four viewport widths, mobile navigation, case-study routing, image decoding, clipboard feedback, graph inspection, pinning, keyboard controls, and a static canvas under reduced motion. Browser screenshots are saved to `/private/tmp/`.
