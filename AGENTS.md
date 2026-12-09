# AGENTS.md: Crossroads Convening website

Guidance for AI coding agents (and people) working on this repo. Read this before changing anything.
Last updated: 2026-12-08.

> **This file is public.** GitHub Pages serves every file in the repo, so this one is readable at
> crossroadsconvening.org/AGENTS.md. Never add email addresses, private notes, or anything not meant for the public.

## What this is

- The website for **Crossroads: A Transportation Equity and Justice Convening**. It's live at **https://crossroadsconvening.org**.
- It's hosted on GitHub Pages from `aakarner/crossroads-convening`, deploying the `main` branch from the root folder. Every push to `main` goes live in about 1–2 minutes.
- The maintainer is **Alex Karner** (GitHub `aakarner`), one of the event organizers. Content decisions come from the organizing team, often relayed by Dana Rowangould.
- The site was migrated from Google Sites and redesigned in October 2026.

## Stack and files

The site is plain static HTML, CSS and JS, with no build step, no dependencies and no framework.

| File | What it is |
|---|---|
| `index.html` | Home page: hero, objective and goals, who we welcome, event organizers, the road to 2028 (timeline), a short 2026 summary, stay in touch |
| `2026.html` | The 2026 Convening: overview and stats, photo gallery, recordings, program, sponsors |
| `proceedings.html` | The 2026 conference report. **Generated**; see Proceedings below |
| `assets/css/styles.css` | All styles (one file) |
| `assets/js/main.js` | Mobile menu, proceedings table of contents and scroll tracking, print button, photo viewer, click-to-load YouTube |
| `assets/img/` | Logos, the hero photo, the site icon (`mark.svg`), and `photos/` for the gallery |
| `tools/serve.ps1` | Local preview server (Windows PowerShell) |
| `tools/build-proceedings.ps1` | Converts the proceedings Word file into `proceedings.html` |
| `CNAME` | Custom domain for GitHub Pages. **Do not delete** |
| `.nojekyll` | Tells GitHub Pages to serve the files as they are |
| `README.md` | Human-facing how-to: editing, proceedings, preview, publishing, domain |

## Design system

- **Motif:** a transit map. Four lines, red, yellow, green and blue, meet at one station (the "crossroads"). The motif appears in the logo (`mark.svg`), the hero graphic, the topbar stripe, the timeline, and the goal lines.
- **Colors:** tokens in `:root` in `styles.css`. The palette is `--asphalt` (dark), `--paper`, `--red`, `--yellow`, `--green` and `--blue`, plus darker `*-text` variants used for text on light backgrounds.
- **Fonts** (Google Fonts): **Archivo** for display, used condensed, bold and uppercase for headings, and **Public Sans** for body text.
- **Sections** alternate dark, paper and white bands. Each section starts with a `kicker` label, then an `h2`.
- **Components:** `btn` (variants: `btn--yellow`, `btn--dark`, `btn--ghost` on dark, `btn--outline` on yellow), `kicker`, `callout`, `route`/`stop` (timeline), `goal-line` (themed goals), `people` (organizer grid), `link-card`, `stats`, `gallery` with the `lightbox` viewer, and `video-card` (YouTube facade).
- **Colors carry meaning in the goals.** Learn is red, Connect is yellow, Include is green, and Stay independent is blue. A colleague pointed out that decorative color implies relationships that don't exist, so keep color meaningful.
- **Responsive breakpoints:** the nav collapses at 820px, the timeline turns vertical at 980px, the goal lines turn vertical at 760px, and the gallery drops to 2 columns at 860px. Always check a phone width (375px).

## Content rules and decisions (important)

1. **Objective and goals** (`index.html`, `#about`)
   - **Source:** the organizers' objective statement, with all tracked changes accepted.
   - **Two goals reworded for grammar** (approved): "Encourage participants to learn from, and be challenged by, people whose expertise and experience differ from their own" and "Convene people who value equity in transportation and the right of all to move safely through public space."
   - **Themes:** the four theme names and groupings are site labels, approved by Alex, not part of the official statement.
   - **Style:** propose wording edits rather than rewriting the committee's text.
2. **Event organizers** (`index.html`, `#organizers`)
   - **Format:** 18 people, alphabetical by last name, written as `Name, <span>Affiliation</span>`.
   - **Who can be listed:** only people who have opted in. Confirm every addition, removal, or affiliation change with Alex before publishing.
   - **Spellings and affiliations to keep exactly:** **Syndney Tate** (this spelling is correct, not "Sydney"), High Street Consulting. Adonia Lugo's "affiliation" is her title, "Urban Anthropologist & Mobility Justice Strategist". Lindiwe Rennert: The Lab @ DC (corrected from "The Lab @ DDOT" in December 2026). Naomi Doerner: Naomi Doerner Strategies. Djoulissa Louis-Jean: Trust for Public Land.
   - **Advisory committee:** Naomi Doerner and Lindiwe Rennert are on it, but everyone is listed together as event organizers, with no separate labels.
   - **Not currently listed:** people who haven't opted in, and people who have stepped back from planning. Don't add anyone without confirmation.
3. **Affiliation disclaimer (required, site-wide).** This exact text must stay in the footer of **every** page and under the organizers list:
   > Organizational affiliations are listed for identification purposes only and do not imply endorsement by those organizations.

   Treat every organizer's affiliation as identification only: show it next to the person's name, but don't use that organization's logo, describe it as a sponsor or partner, or mention it in promotional, registration, or social content. Only the organizations on the sponsors list are sponsors.
4. **Sign-up links.** There are two, kept separate:
   - **Email updates:** https://crossroadsconvening.eo.page/yxfrn (an EmailOctopus sign-up form). It's used in `index.html`: the timeline's "Now" stop and the first "Stay on the line" button.
   - **Volunteer or sponsor:** https://forms.gle/WN1tqSvrnoCo23718 (the "Crossroads Interest Survey" Google Form). It's used in `index.html` (the "Now" stop and the second "Stay on the line" button) and in `2026.html` (the sponsor ask).
   - **LinkedIn:** https://www.linkedin.com/company/crossroads-transportation-equity. It's in the footer of every page and under the "Stay on the line" buttons.
5. **Timeline:** the next convening is planned for **spring 2028**, with webinars in the meantime. Dates and location are TBA. Edit the `<li class="stop">` items in `index.html`: `stop--done` marks past stops, `stop--now` the current one, and `stop--terminal` the last.
6. **Proceedings** (`proceedings.html`)
   - **Generated file:** it's built from the Word file *Crossroads Convening Summary.docx* (in the organizers' Google Drive) by `tools/build-proceedings.ps1`. **Never hand-edit between the `BEGIN`/`END` marker comments**: edit the Word file and re-run the script (see `README.md`).
   - **Credits are historical:** the "About this report" credits list the **2026** organizing committee. Don't change them to match the current organizers.
7. **Photos** (`2026.html`, `#photos`)
   - **Files:** 9 photos in `assets/img/photos/`, each as `name.jpg` (1600px wide) and `name-sm.jpg` (800px wide), re-encoded with camera and location data stripped.
   - **Sources:** the organizers' shared Google Photos album "Crossroads (1/15/2026)" and Alex's own photos.
   - **Credit:** the photographers aren't known yet. Add a credit if Alex provides names.
   - **Alt text** describes the scene and doesn't identify people.
   - **To add a photo:** create both sizes, strip metadata, and copy a `<li class="gallery__item">`.
8. **Sponsors** (`2026.html`): Union of Concerned Scientists is the foundational sponsor, and there are five additional sponsors. Logos are in `assets/img/`.
9. **Public contact email:** info@crossroadsconvening.org (replaced crossroadsconvening@gmail.com in December 2026). This is the only email address that belongs on the site. It appears in every page's footer, under the organizers list, and in the sponsor ask on `2026.html`.

## Hosting and domain

- **GitHub Pages:** deploys from the `main` branch, root folder. The custom domain is `crossroadsconvening.org`, HTTPS is enforced, and the domain is verified on the `aakarner` account.
- **DNS** is at **NearlyFreeSpeech.NET**:
  - apex: A records `185.199.108.153`, `.109`, `.110`, `.111`, and AAAA records `2606:50c0:8000::153` through `8003::153`
  - `www`: a CNAME to `aakarner.github.io.` (NFSN needs the trailing dot, or it appends the domain)
  - TXT record `_github-pages-challenge-aakarner`: the domain verification. **Keep it.**
- **If the HTTPS certificate ever fails to issue,** remove and re-add the custom domain in the repo's Settings → Pages to restart it. That's what worked in October 2026.
- **Leftovers that can be retired:** the old NFSN "crossroads" redirect site and the original Google Site still exist. Nothing points to either.

## Working on the site

- **Preview:** run `powershell -ExecutionPolicy Bypass -File tools\serve.ps1 -Port 8090`, then open http://localhost:8090. Any static server works, for example `python -m http.server`.
- **Before calling a change done:**
  - check desktop and phone (375px) widths, with no sideways scrolling
  - check that the browser console has no errors
  - check that internal links and `#anchors` resolve and images load
- **After pushing:** confirm the Pages deploy finished (`gh run list` / `gh run watch` on the repo), then fetch the live page to verify the change.
- **Notes for Alex's Windows machine:**
  - Windows PowerShell 5.1 breaks `git commit -m` messages that contain double quotes, so write the message to a file and use `git commit -F <file>`.
  - Python and Node aren't installed.
  - Headless Edge (`msedge --headless=new --screenshot=...`) works for full-page screenshots.

## Working with Alex

- **Ask before every commit and push.** Alex approves each one.
- **Confirm names and affiliations** before publishing anything about people.
- **Never play audio or video while testing.** The YouTube embeds autoplay when clicked, so test them by checking the DOM, not by playing them.
- Keep the committee's wording, and suggest edits for review.

## Open items (as of 2026-12-08)

- **Photo credit:** waiting on photographer names.
- **Old sites:** the NFSN redirect site could be deleted and the old Google Site unpublished. Both are optional.
- **Objective statement:** the committee's master copy may still have the two goals' old wording.
- **Contacts sheet:** some people now listed were approved in Slack after the sheet's "on website?" column was last updated, so the sheet may need reconciling.
