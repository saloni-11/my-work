# Home page redesign brief

Saloni sketched the layout she wants. Follow it exactly. Earlier ideas (embedding map, drifting seed, hallucination game, "Right now" block) are dropped.

## Layout, top to bottom

```
Saloni Samant                                   [Get in touch]
Intro paragraph ("…like a puzzle…")
Background line (small)

PUZZLES I’VE WORKED ON
PUZZLE 01
How do you stop a chatbot from making things up?
┌──────────────── tinted mat ──────────────────┐
│    ┌────────────────────────────────────┐    │
│    │   screenshot, rising from bottom   │    │
└────┴────────────────────────────────────┴────┘
Project title  (Hit@3 0.33 → 0.96)
One-line summary

PUZZLE 02
...

Experience (tiny)
dates          role, company
dates          role, company
dates          role, company
More about me

Contact: email, LinkedIn, GitHub
Footer
```

## Header

- Name on the left, large: Newsreader, `clamp(2.8rem, 7vw, 5rem)`, weight 400, tight letter-spacing. It is the biggest text on the page.
- "Get in touch" on the right as a dark pill button, vertically centred on the name. Links to `#contact`.
- Under the name: `intro` from `src/site.ts` (max width about 38rem, with `introHighlight` marked in a soft accent tint), then `background` in smaller muted text.
- Name, bio and every section below share one left edge. Nothing is centred.
- The site nav (Work, About, Resume) stays, but small and quiet so it doesn't compete with the name.

## Project cards ("Puzzles I’ve worked on")

Each project is framed as a puzzle I solved, picking up the intro: intro → puzzle → how I solved it → result.

- Section heading "Puzzles I’ve worked on", in the small uppercase label style. About 4rem below the intro (3rem on mobile).
- One card per project with `featured: true`, sorted by `order`. Full content width, stacked, about 4.5rem apart (3rem on mobile). No dividers between cards.
- The whole card is one link to `/work/<slug>`. Its accessible name is the project title.
- Card, top to bottom:
  1. Label "PUZZLE 01", "PUZZLE 02"… numbered by position: 0.75rem, letter-spaced, faint ink.
  2. The `puzzle` question (frontmatter, max 80 characters) in Newsreader, about 1.35rem, ink.
  3. Image mat: 20px rounded panel filled with `tint` (frontmatter hex colour, fallback `--tint`), padding `2.25rem 2.5rem 0` (`1.25rem 1.25rem 0` on mobile), overflow hidden, aspect ratio 16:7 (4:3 on mobile). The screenshot sits at the bottom with 10px rounded top corners, shadow `0 8px 24px rgba(0,0,0,0.08)`, `object-fit: cover`, `object-position: top`, like a window rising out of the mat.
  4. Title row: title in Newsreader (about 1.5rem), then a small pill badge right after it: accent-tinted background, accent text, 0.8rem. The badge shows only `headline.value`; `headline.label` stays for the project page. It wraps under the title on narrow screens; never right-aligned.
  5. `summary` below, soft ink, 1.05rem.
- Hover: screenshot lifts 4px, title gets an underline. Visible focus ring on keyboard focus. No motion when `prefers-reduced-motion` is set.
- Dark mode: the mat is mixed about 80% with the dark paper colour so it doesn't glow.
- If the card has no `puzzle`, the label and question are left out.

### Images

- Saloni adds images to `src/assets/projects/`, named after the project file:
  - `study-companion.jpg`
  - `lixi-glossary-rag.jpg`
  - `present-perfect.jpg`
- Accept `.jpg`, `.jpeg`, `.png` or `.webp` with the same base name. Find them with `import.meta.glob` keyed by slug, so no frontmatter edit is needed when an image is added.
- Render with Astro's `<Picture>` (`astro:assets`): WebP and AVIF, widths 800, 1600 and 2400, `sizes` matching the content width. Re-encoding strips camera and location metadata; keep it that way.
- Add an optional `coverAlt` string to the content schema. Use it as the alt text, falling back to "<title> project image".
- If a project has no image yet, show a placeholder panel (project title and `kind`) in the screenshot's place, on the same mat. The build must not fail.
- Show the same mat-and-screenshot cover at the top of each project's own page, above the title.
- Screenshots should show the app doing something (an answer with sources; a feedback report with scores), captured at 125–150% browser zoom without browser chrome, saved as PNG about 2000px wide.

## Experience (tiny)

- Heading "Experience", then three rows: dates on the left (about 12rem column, muted), "Role, Company" on the right. One line each, no descriptions.
  - Aug 2025 – now: Analyst Developer, LIXI
  - Sep 2024 – Jul 2025: IT Business Analyst Intern, BallR Hub
  - Feb 2021 – Jan 2024: Software Developer, DbCom Systems Software
- A "More about me" link to `/about`.
- Rows stack on narrow screens.

## Contact

- Section with `id="contact"`: a short line ("Email is the best way to reach me."), the email address as visible text that is also a `mailto:` link, then LinkedIn and GitHub. Values come from `src/site.ts`.

## Remove from the home page

- The portrait (keep `Portrait.astro`; it can be used on `/about`).
- The wave divider, the "Right now" block, and the old `ProjectRow` list on the home page. `ProjectRow` can stay for `/work` if it's still used there.

## Look

- Off-white background, quiet and calm, with tones taken from nature. Update the tokens in `src/styles/global.css`:
  - paper `#fbfbf8`, raised `#ffffff`, ink `#1c2420`, soft ink `#4c5751`, faint ink `#737d77`, rule `#e1e5de`, accent (links, focus) `#2f6b4f`, placeholder tint `#eef2ec`
  - Dark mode keeps the same structure: paper `#141815`, raised `#1b201c`, ink `#e6ebe7`, soft `#b4beb8`, faint `#8d978f`, rule `#2c332e`, accent `#8cc5a5`, placeholder tint `#202822`
- Fonts: Schibsted Grotesk for the home page name, intro, section labels and body text. Newsreader for the puzzle questions and project titles on the cards, and for case-study long-form text.
- No gradients or decorative animation. The only shadow is the soft one under screenshots on their mats; the only motion is the 4px lift on card hover.

## Also fix

- The live domain is `salonisamant.com`. Set `site` in `astro.config.mjs` and the `Sitemap:` line in `public/robots.txt` to it, if not already done.
- Update the "Design direction" section of `CLAUDE.md` to match this brief.

## Done when

- `npm run build` passes with and without the three images present.
- The page has no horizontal scroll at 375px wide, and looks right in light and dark mode.
- Every card is reachable and clearly focused with the keyboard.