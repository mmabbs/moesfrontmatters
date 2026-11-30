# Changelog

## 2026-11-30

### How I Use LLMs merged into the AI page (commit `54035cb`, merged and deployed)

- Planned with `/impeccable shape ai`: case studies stay first, then a new "How I Use LLMs" section with all 13 tools in their four groups, as plain lists lighter than the case-study callouts.
- `content/ai.md`: added the section with a new bridge paragraph. `aliases: [digital-garden/how-i-use-llms]` redirects the old address. Checked on the live site.
- Removed `content/digital-garden/how-i-use-llms.md` from git. A copy is in `archive/how-i-use-llms.md`.
- Link check: no new broken links. The one broken link (`ai.html` → draft `projects/ins-intake`) was already there.

### Light-mode contrast fixes (same commit)

Found by running `impeccable detect` against the rendered pages on the dev server.

- Tag chips: text moved from `--text-tertiary` (3.06:1 light, 3.75:1 dark) to `--text-secondary`.
- Listing dates: overrode the folder, tag and recent-notes plugins' 0.6 opacity on `.meta` (was 2.5:1).
- Table of contents: overrode the plugin's 0.35 / 0.75 opacity. The entry in view is marked by primary text instead.

### Impeccable

- Updated the skill from v4.8.2 to v4.12.0 (engine 0.1.32). Its doctor flagged a dead image path in DESIGN.md (`site-assets/me-grey-bg.webp`) and the file's length; both left open.
- `.impeccable/config.json` (local only): the detector now skips `public/**`, the build output, so builds no longer resurface old findings every turn. Also ignores the `design-system-font` value `zilla`, since Zilla Slab is the documented display font.
- The `cream-palette` warning is still standing. A task to explore other light-mode backgrounds is in the task note.

### Local only (not committed)

- `.claude/rules/drafting.md` retired at Moe's request, moved to `~/.claude/archive/moesfrontmatters-rules/2026-11-30-drafting.md`. Claude may now write in live pages.
- DESIGN.md `tag-chip` token now uses `stone`. `.impeccable/design.json` regenerated from DESIGN.md (20 colours, 10 components) with the same tag chip change.
- Draft `content/private/ai-merge-draft.md` is still in place and no longer needed.

## 2026-11-16

### AI page restructure and linked headings (PR #89)

- Moe restructured `content/ai.md`. The case study names (Insurance Intake, Script Assistant) are linked `h3` headings.
- New rule in `quartz/styles/custom.scss`: an `h2`–`h4` whose name is a link gets cream text with an ochre underline (3px offset), and ochre text on hover, matching `.project-link`. Quartz's heading anchor icons (`role="anchor"`) are excluded.
- `content/games.md`: the "New Dog, Old Tricks" title opened with `<h3>` and closed with `</h4>`. Fixed.
- `content/digital-garden/how-i-use-llms.md` rewritten around current tools; `on-creative-gen-ai.md` has working edits. Both stay `draft: true`.
- DESIGN.md and `.impeccable/design.json` refreshed for linked headings (both are local only, excluded from git).

### Git email and branch cleanup

- GitHub refused a push because commits carried Moe's Gmail address. The global git email is now his GitHub noreply address, and the two unpushed commits were re-signed with it.
- Deleted 20 merged local branches and 13 of their GitHub copies. Kept `config/recent-writing-homepage-plugin` and `style/foreground-ai-domain`, which hold unmerged work.

## 2026-11-15

### Site-assets cleanup (branch `content/site-assets-unused-cleanup`)

- Removed 12 files from `content/site-assets/` that no published or draft page uses. Checked against every committed page, the config, the stylesheets, the local plugins and the built site. Copies are in `archive/`.
  - In git before: `dashboard-portfolio-after-demo-run.png`, `n8n-feedback-loop-nodes.png`, `gmail-e05-forwarded-thread.png`, `gmail-e07-pink-slips.png`, `q-for-you-almond.png`, `samsara-tree.jpg`, `tos_brand_img.png`, `scroll-unfurled.svg`, `gourmade-poster.webp`.
  - Never in git: `gourmade-poster-2.png`, `gourmade-poster.jpg`, `harriet-poster.png`.
- Kept `tos-deck-pg-05/10/12/18.png`. The draft Otter Side page uses them.
- Moe renamed the top-level `archived/` folder to `archive/`. `.gitignore` now ignores `archive/`. Older entries below keep the old name.

### Local only (not committed)

- `CLAUDE.md`: the top-level folder description names `archive/` instead of `archived/`.

## 2026-11-10

### Companion pages (PR #71, merged and deployed)

- Moved the Script Asst run log from `digital-garden/` to a new `companion-pages/` folder. An alias redirects the old `/digital-garden/run-2026-10-16-0931-migration` address. Checked on the live site.
- Added `companion-pages/index.md` so the folder's list page has a title and intro.
- Removed `projects/index.md` and the `loglines/` folder. The Games (Howard) and Marketing (Otter Side) logline links now point to the project pages.
- Fixed the Script Asst "Full run log" link. A link written as just the filename resolved to the site root, so it uses the full path now.

### Security fixes (PRs #72, #73, #74, merged and deployed)

- `source-map-js` 1.2.1 → 1.2.2 in `package-lock.json` (alert 66).
- `minimatch` 10 → 11 in `package.json` (Dependabot PR #73, alert 192). Upstream Quartz is still on 10, so expect a one-line conflict on the next upstream merge. Keep 11.
- npm `overrides` in `footer`, `og-image` and `section-nav` that force the lint tool's minimatch to ^11.0.1 (alerts 193–195). The plugins' `dist/` files are unchanged.
- 0 open Dependabot alerts. og-image still has 2 moderate `npm audit` warnings in `fflate` (via `satori`). It's build-time only, and Moe chose to leave it.

### Local only (not committed)

- Moe removed the `content/drafts/` folder (never tracked by git). Its two pages moved to `content/private/`.
- `.claude/rules/drafting.md`: Claude's drafts now go to `content/private/`.
- `.claude/scripts/check-links.py`: tests every internal link on the built site and source links on draft pages. `.claude/rules/live-site-verification.md` now says to run it after any structural change.
- `CLAUDE.md`: the content folder list names `companion-pages/` instead of `loglines/`.

## 2026-10-29

On `main`, pushed and deployed (`1ca9128`). Checked on the live site.

- `quartz.config.yaml`: moved About to second place in the section nav, between Home and AI.

## 2026-10-28

Branch `style/footer-updates`, merged into `main`, pushed and deployed (`37f60af`, `eed0586`). The branch is deleted.

- Footer: removed the section row (AI, Games, Marketing, Digital Garden). The email moved next to LinkedIn as plain text, in the same 14px secondary tone as the links, with no "Get in touch:" label. It no longer uses the site-wide `.contact` class, which made it ochre mono. Home still hides it there. Removed the dead `.footer-nav` styles.
- Phone menu: on screens 800px and below, the section nav hides behind a 44px menu button. It opens a full-screen native `<dialog>` with the six sections stacked in Zilla 36px. Esc, the close button, or tapping a link closes it. Focus stays inside, and the page behind doesn't scroll. Desktop and tablet keep the sidebar list. The script ships as a string module (`plugins/section-nav/src/components/scripts/section-menu.ts`), because the build's `.inline.ts` loader broke the type build.
- `quartz.config.yaml`: section-nav is no longer `desktop-only`. The phone-only `spacer` is off, and the footer's `nav` and `contactLabel` options are gone.
- Updated the stale Navigation, Typography and Layout lines in `DESIGN.md`, and its sidecar `.impeccable/design.json` (both local only).
- Tested a fresh clone of the branch through the deploy workflow's steps before merging. Both commits built clean.

## 2026-10-27

Claude setup only. No site changes. None of these files are in git. Backups are in `archived/` with a `2026-10-27-` prefix.

- Rewrote `.claude/rules/impeccable.md`. It now picks the Impeccable stage from the kind of request (`shape`, `init`, the bare menu, new-work, `critique`, the fix and refine commands, `live`, `document`, `doctor`), and keeps the old run-time rules.
- Added `.claude/rules/tool-adoption.md`: map a tool from its own source before any rule, memory or hand-off routes Claude to it.
- Emptied the `rules` list in `.claude/context-injector.json`. The hook still reads the file.
- `CLAUDE.md`: "Design and Brand" points at the Impeccable rule instead of the global reference. "Rules That Bite" points at the tool-adoption rule.
- Moved `~/.claude/references/impeccable-design-commands.md` into `archived/`. Nothing else names it.
- Added `.claude/scripts/route-test.sh` and `route-prompts.txt`. Two passes on the new rule scored 8/8. A control run with the old rule scored 2/8.

## 2026-10-22

Branch `style/explore-sh-style` (not merged or pushed), plus one hotfix on `main` (`80d8bd7`, pushed and deployed).

- **Hotfix on `main`:** the About page collapsed on phones. Its 3-column grid had no breakpoint, so at 390px the page rendered 480px wide with a 0px text column. The grid now applies on desktop only, and the photo stacks above the text on tablets and phones. Checked from 320px to 1440px on the live site.
- Created `style/explore-sh-style` and merged `style/font-test-zilla-satoshi` into it.
- Swapped the palette to Scout & Harness's: warm charcoal `#24211d` base with cream `#f1eadf` text (flipped in light mode), one ochre accent (`#c9913b` dark, `#76531b` light), and pine `#5e7d68`. Variable names are unchanged; only values moved. Every text colour passes WCAG AA.
- Adopted S&H's flat rule: removed the gradient wash, hover glows and decorative gradients. Image scrims stay, retinted to charcoal.
- Ochre at rest now marks only "Frontmatters", award boxes and the contact email. The role line, PDF badges, film meta labels, warning callouts and the RSS bar went neutral. The accolade moved from rose to ochre.
- Links are cream (charcoal in light mode) with an ochre underline in running text.
- Callouts read theme colours instead of hardcoded hex, so every type passes contrast in both modes. Removed the light-mode blue overrides.
- Home: removed the "Portfolio & Digital Garden" eyebrow. The role line is now sentence case at body size. The title scales from 48px to 96px and reads "Moe’s" with a curly apostrophe.
- Reading width: a new `--measure` of 34rem keeps prose near 74 characters per line (it was around 104). Callout boxes match it.
- Section headings on Games, Film & TV and Marketing are cream and one size. A leftover rule had turned them grey. "New Dog, Old Tricks" (Games) and the Otter Side case study (Marketing) are staged as larger lead pieces.
- Focus ring and text selection now use the palette, and the focus ring no longer morphs on keypress. Removed unused colour tokens and a dead decorative hatch.
- Content: placeholder for the home page's gen-AI stance sentence (not ready to publish), and removed the stance callout from home.
- `DESIGN.md` and `PRODUCT.md` still describe the old lichen/slate palette. Update them before merging.

Later the same day, still on `style/explore-sh-style` (not merged or pushed):

- One text edge: prose, the home role line, callout boxes and award boxes all stop at the 34rem measure. About's "On LLMs" callout lines up with its text column (`d085f5d`).
- Film & TV: each poster has a caption with title, year and role, visible on every device. The details overlay also opens on keyboard focus. Clicking a poster now reaches its link; an invisible overlay had been catching the click.
- Touch screens: small controls get an invisible 44×44px tap area without changing how they look. Mouse users are unaffected (`facaffc`).
- Footer: a local plugin in `plugins/footer/` replaces Quartz's. Every page ends on an AI · Games · Film & TV · Marketing nav, "Get in touch:" with the email, and GitHub · LinkedIn. "Created with Quartz" is gone. The footer was removed from `quartz.lock.json` because the build links the local plugin itself (`2ade745`).
- Backlinks are hidden on Home, AI, Games, Film & TV, Marketing and About.
- The 404 page sits in the page grid with the site's heading and footer. Short pages no longer leave a gap above the footer (`4c84917`).
- "Spec Only" badges on game project pages are a quiet grey label instead of a pulsing ochre pill. Heading levels no longer skip on project pages and Bonafides. Removed unused hero-banner styles (`1447af9`).
- Marketing's NDA note is a note callout instead of a warning (`287c9cd`).
- The Table of Contents heading matches the Backlinks heading. Fixed the sidebar list overflow that showed a scrollbar under both (`4381c73`).
- Re-critique: 23/32 (was 22/32). Full findings are in `claude-files/2026-10-22-critique-run-4-full-findings.md` for review.

## 2026-10-21

Branch `content/ai-projects-and-coming-soon`, fast-forwarded into `main` and deployed (`0680e38`). The `style/font-test-zilla-satoshi` branch is pushed to GitHub but not merged.

- Moved the uncommitted content work off the font branch onto its own branch cut from `main`, so the font test stays content-free.
- Added project pages `eval-suite`, `ins-intake` and `script-asst`, the `coming-soon-ai` page, 17 screenshots in `site-assets/`, and the SamSara's Edge PDF at `site-assets/artifacts/sse-cinematic.pdf`.
- Pointed SamSara's Edge's PDF button at the new PDF. It had linked to `/coming-soon`, which no longer exists.
- Retired the `bark`, `harriet` and `prom-night` writing samples, and edited the homepage, About Me, AI, Games, Marketing, the coming-soon pages, four project pages and several digital-garden pages.
- Set How I Use LLMs to `draft: true` while it's being reworked. Pages that link to it will lead nowhere until it's back.
- Moved `pop-ups.md` from `digital-garden/` to the top level of `content/`, so it no longer shows in the digital-garden listing. Its links use the `[[pop-ups#^…]]` form and still resolve. Cleared its `aliases`.
- Build skip rules: added `drafts/` to `.gitignore`, which the build honours. The build doesn't read `.git/info/exclude`, so that alone didn't hide the folder. `ignorePatterns` keeps the folder rules `private`, `templates` and `.obsidian`, plus filename rules including `**/*draft*.md`. Dropped `draft-pages` (no such folder) and the `coming-soon` and `pop-ups` rules that had hidden pages other pages link to. Tested with the build's own matcher: it publishes the same 71 files as before, and none come from `drafts/`, `private/` or `.trash/`.
- `content/.trash/` (Obsidian's trash) stays uncommitted on purpose.

## 2026-10-20

Branch `style/font-test-zilla-satoshi` (not merged or pushed).

- Swapped the type system: Zilla Slab (500, 600) for headings and Satoshi (400, 500, 700) for body text. Zilla Slab and JetBrains Mono load from Google Fonts via `quartz.config.yaml`; Satoshi loads from Fontshare via `@font-face` in `quartz/styles/custom.scss`. Playfair Display and Bricolage Grotesque are no longer loaded.
- Made heading sizes fluid between 375px and 1280px windows: `h1` and hero title 32→60px (600), `h2` and `.section-title` 24→36px (500), `h3` 18→24px (500). Removed the fixed phone sizes for `h1`, `h2` and the hero title.
- Body text line height 1.65 → 1.6.
- Moved project-page meta labels (13px/500), meta values (15px/400), status badges (13px/500) and the footer (14px/400) to Satoshi.
- Hero role line ("AI Automation Specialist | …"): Satoshi 700 at 12px, uppercase, with 32px of space above and below at every width.
- Hid Quartz's heading link icon inside the hero title. It was wrapping onto its own empty line and adding about 55px under the headline.
- Removed the hover side-bar accents from `.nav-card` and `.artifact-card-link`. Neither card is used on a published page.
- Updated `DESIGN.md` typography to match (the file is excluded from git, so the change is local only).
