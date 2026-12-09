# CentralStatz consolidation: remaining migration and integration assessment

Assessment date: 2026-12-09. This is a repository assessment, not a change to either website. Paths are relative to `centralstatz/`; `../zajichek/` is read only. The companion [remaining-content inventory](remaining-content-inventory.csv) records items that need a preservation, presentation, or redirect decision. “Verified” below means established from the checked-out sources or tracked output; it does not establish what is live on either domain.

## 1. Executive summary

The main migration is in place. CentralStatz has its advisory homepage, Services and Contact, two Lab projects, 35 published blog articles with frozen computational results, eight excluded blog drafts, the 45-entry bibliography and accepted manuscript, and an About page. The current branch is `feature/website-consolidation-foundation` at `7903dd1` (`Added pubs and about`); both working trees were clean before this assessment. Commits `fc01190` and `1ca1b6a` contain the preceding blog and foundation work. No further article, publication, or biography migration is indicated by this inventory.

**The remaining dependency is concentrated in historical materials.** About links to four slide decks and the project index on `www.zajichekstats.com`. One blog article links to the historical `apps.zajichekstats.com` Shiny server. The four deck sources and tracked HTML exist in the legacy repository; none has been brought into CentralStatz. Nineteen published legacy project/presentation landing pages, 13 associated older PDF documents, and five topic hubs also lack CentralStatz destinations. Their absence does not break the current site's local links, but it prevents retiring the old host while preserving all referenced material and useful deep links.

Recommended order: preserve the four decks and their presentation context without running historical code; decide which older PDFs and project pages merit a small archive; replace the About domain dependencies; confirm the Shiny-server reference's intended treatment; then audit candidate redirects. Keep broader navigation, search, editorial and visual refinements until the technical destinations are settled.

## 2. Current consolidation status

| Status | Repository evidence | Consequence |
|---|---|---|
| Migrated | `index.qmd`, `lab/`, `blog/`, `publications/index.qmd`, `about/index.qmd`, and tracked `_site/`. There are 35 `blog/*/index.qmd` sources and 35 article HTML files. `_site/blog/index.xml` has 35 items. `publications/index.qmd` has 45 citations; the accepted-manuscript PDF exists in both `publications/` and `_site/publications/`. | Keep these implementations; no restart or replacement is needed. The four entries without Alex in their displayed author line are valid publications and remain included. |
| Migrated with old-domain dependency | `about/index.qmd:62-68` contains four slide URLs and the old project-index URL. `blog/low-cost-ways-to-build-and-deploy-apps/index.qmd:172` mentions and links to `apps.zajichekstats.com`. | Resolve their destinations or editorial treatment before old-domain retirement. |
| Represented through independent external hosts | About links to GitHub/package pages, a Statistical Rethinking book on GitHub Pages, and three YouTube talk videos. Published blog videos still use their original YouTube embeds. | These are third-party dependencies, not dependencies on the ZajichekStats host. Availability was not externally tested. |
| Not migrated | `../zajichek/presentations/` has 20 landing-page sources, four `slides.qmd` decks, 13 PDFs attached to older projects, and presentation images/GIFs. `../zajichek/topics/` has five topic pages. | Selective preservation and a redirect map are needed; not every item warrants a main-site page. |
| Intentionally unpublished | `drafts/blog/` holds eight drafts and the render list excludes it. `../zajichek/presentations/finding-the-best-bracket/index.qmd` is a draft dated 2027-03-10. | Keep these out of public archive and redirects unless Alex later approves publication. |

`_quarto.yml` explicitly lists renderable source paths, retains one global navigation/theme, sets `site-url` to CentralStatz, and disables search. `README.md` documents the native `quarto preview` / `quarto render` workflow and the frozen-article caution. This assessment did not render or execute any historical content.

## 3. Remaining technical dependencies and local integrity

A case-insensitive scan of source, includes, styles, scripts, `_freeze/`, and generated output found seven legacy-domain URL targets on six lines in two source files. No `_freeze/` file contains that domain string. Generated copies occur in `_site/about/index.html`, the Shiny article HTML, the full-content RSS feed, and `_site/search.json`; these are consequences of the two sources, not four additional migration jobs. No bare `zajichekstats.com` main-host variant was found in current source; the only other variant is the `apps.` subdomain.

| Source and URL | What it requires | Existing equivalent / recommended treatment |
|---|---|
| `about/index.qmd:62` → `https://www.zajichekstats.com/presentations/statistics-before-the-statistics/slides.html` | Kattan Symposium 2026 deck | Legacy source and HTML exist; archive deck and point About at its CentralStatz URL. |
| `about/index.qmd:63` → `https://www.zajichekstats.com/presentations/toggling-between-traditional-and-chat-based-data-filters/slides.html` | R/Medicine 2026 deck | Its YouTube video is already linked independently; archive slides and change only the slide link. |
| `about/index.qmd:64` → `https://www.zajichekstats.com/presentations/riskcalc-a-repository-of-risk-calculators-for-medical-decision-making/slides.html` | Cleveland Clinic / R/Medicine 2025 deck | About already links one YouTube recording; archive the deck with institutional context. |
| `about/index.qmd:65` → `https://www.zajichekstats.com/presentations/the-value-of-open-source/slides.html` | Cleveland Clinic talk deck | About already links its YouTube recording; archive the deck. |
| `about/index.qmd:68` → `https://www.zajichekstats.com/presentations.html` | Legacy table of projects and presentations | No equivalent index exists. Replace with a small archive listing only after deciding which items to publish. A generic GitHub profile does not replace the old PDF and slide links. |
| `blog/low-cost-ways-to-build-and-deploy-apps/index.qmd:172` → `http://apps.zajichekstats.com/` and `/shinydemo-aws/` | Historical live Shiny Server example, repeated in generated HTML, RSS, and search JSON | No local app source or deployed equivalent was found in CentralStatz. Check whether the service still exists; retain the historical statement with a dated note or use the linked GitHub issue as evidence if the server has ended. This is not solved by migrating website HTML. |

The old-domain URLs in the Shiny article are historical prose as well as clickable links. The old-domain URLs in About are functional hosting dependencies. This distinction matters when editing or redirecting them. The tracked RSS is about 3.8 MB because it contains full articles; its old-domain string comes from that article's body, not its channel or item URLs. The generated `search.json` is about 692 KB although `website.search: false`; its existence does not mean a search interface is enabled.

Read-only local-output checks found 43 CentralStatz HTML pages and 43 sitemap entries, 35 RSS items, no rendered draft pages, no missing local `href`/`src` target, no missing local HTML fragment target, and a canonical link on every HTML page. No absolute local filesystem path was found in generated HTML, XML, or JSON. These checks do not validate external destinations, JavaScript behavior, live deployments, form submission, or the eventual hosting configuration. The manuscript PDF is already present at `_site/publications/OW_AcceptedManuscript_20240830.pdf`; no further manuscript decision is needed here.

## 4. Presentation and media inventory

The legacy `presentations.qmd` lists `presentations/*/index.qmd`. There are 20 landing-page sources: 19 published and one draft. Four published pages embed a separately rendered Reveal.js deck. Their source configuration inherits `freeze: true` from `../zajichek/presentations/_metadata.yml`. The table distinguishes landing pages from deck HTML; the latter is the actual presentation experience.

| Deck and context | Legacy source/output and requirements | Current CentralStatz representation |
|---|---|---|
| **The Statistics Before the Statistics**, 2026-09-30, Kattan Symposium / Cleveland Clinic | `presentations/statistics-before-the-statistics/{index,slides}.qmd`; tracked `slides.html` (45 KB). No executable code or freeze result in this deck. Uses its own `styles.scss`, portrait, Reveal.js, and legacy `timeline` extension; output references shared `site_libs` and contains old-domain links. | About links only to the legacy slides; no video is listed in the landing source. |
| **Toggling Between Traditional and Chat-Based Data Filters in Shiny**, 2026-05-07, R/Medicine 2026 / Cleveland Clinic | `presentations/toggling-between-traditional-and-chat-based-data-filters/{index,slides}.qmd`; tracked `slides.html` (8.0 MB) has `embed-resources: true`. Current source shows R examples as static code, but a saved freeze JSON exists. Custom theme, `img/` assets, GIF, and hard-coded old-domain footer/link need review. | About links to the old slides and YouTube `fcTKGXL7tNM`; relevant to the readmission Lab project. |
| **riskcalc.org**, 2025-06-12, R/Medicine 2025 / Cleveland Clinic | `presentations/riskcalc-a-repository-of-risk-calculators-for-medical-decision-making/{index,slides}.qmd`; tracked `slides.html` (29 KB). No executable code or freeze JSON; custom SCSS, images/GIF, Reveal.js and shared `site_libs`; deck contains an old-domain link. Landing page embeds two YouTube IDs. | About links to the old slides and `4mo5V_rjUhM`; `riskcalc` is correctly attributed as Cleveland Clinic software. |
| **The value of open-source**, 2025-02-27, AI Innovations at Work / Cleveland Clinic | `presentations/the-value-of-open-source/{index,slides}.qmd`; tracked `slides.html` (3.9 MB). Two executable R chunks and matching freeze JSON; custom SCSS, images/GIF, Reveal.js and shared `site_libs`; old-domain links in slides. | About links to the old slides and YouTube `CECjcQ2hMb0`. |

The legacy landing pages supply titles, dates, event context, an embedded slide preview and, for three talks, videos. They are distinct from the slide files. Two landing-page “Full screen slideshow” links point to `slides.qmd` in source, while their embed points to `slides.html`; use the rendered HTML URL in any future archive. The `riskcalc` landing page embeds a second, unlabeled YouTube ID (`zUS89jbF0Jg`); identify its subject before featuring it elsewhere.

**Media:** No local MP4/WebM was found in the legacy sources. The three talks above use YouTube embeds; the open-source slide deck also embeds `YB_VyRV5wwQ`. Ten published legacy articles have 12 YouTube embeds (11 distinct IDs); the same embeds occur in the migrated `blog/` sources. Each row below refers to `../zajichek/post/<slug>/index.qmd` and its current `blog/<slug>/index.qmd` counterpart. The hosting platform is YouTube, so these are already represented on CentralStatz without a ZajichekStats media-hosting dependency.

| Associated article slug | Embedded YouTube ID(s) |
|---|---|
| `ai-assisted-shiny-development-in-positron` and `building-an-llm-powered-shiny-app-for-hospital-readmissions` | Both embed `YlLcxuAjgJw`; the former also links to a separate external webinar, `TrN-FMcOsOA`. |
| `can-you-have-a-model-without-data` | `bUerkVsCwtA` |
| `getting-started-with-the-hhs-medicaid-spending-dataset` | `w-WCl5TlwgU` |
| `how-to-assess-the-proportional-odds-assumption` | `9q_0tWT89W4` |
| `low-cost-ways-to-build-and-deploy-apps` | `vttykZnwIbA`, `-fzwm4ZhVQQ`, `HWCPLURWYgY` |
| `making-an-ai-statistical-consultant` | `WKB548RjE9o` |
| `reconciling-regression-equation-spline-terms` | `HXTjssAYCdw` |
| `simple-example-why-statistical-significance-is-insufficient` | `IWWONFhgVY4` |
| `ways-to-ensure-success-of-statistical-project` | `blO16Uuo68E` |

Four GIFs from published posts are present under `_site/blog/`: two `readmit_app.gif` copies, `MedicaidWIAppScreenRecord.gif`, and `livechatapp.gif`. The GIF in legacy draft `why-an-estimand-for-flux` remains unpublished. Slide-specific GIFs and images remain in the legacy presentation folders. YouTube availability and playback were not checked externally; the extra riskcalc video's identity is also unresolved.

## 5. Historical project dispositions

The six software landing pages (`readmit`, `riskcalc`, `carecompare`, `cheese`, `zildge`, `JNaiveBayes`) mostly supply a title and links. Their software identities are already covered on About and/or Lab. Keep repository or package links; do not create six duplicate Lab projects. The `JNaiveBayes` landing page also hosts a locally held paper, and its Tyler Olson/Alex Zajichek authorship should travel with any archived copy. `journey-through-statistical-rethinking` is already represented on About through its independently hosted working book and source repository; its legacy link-only page need not be recreated.

Nine older academic/sports sources have unique local PDF materials, 13 files total. A compact archive entry with title, date, original authors, and document links is more useful than importing the old iframe-heavy pages. Preserve the PDFs together where redistribution and collaborator context permit:

| Legacy project | Material and suggested disposition |
|---|---|
| `an-analysis-of-binary-classification-methods-via-simulation-and-application` | Collaborative 2016 `final_report.pdf`; archive with the five credited authors after collaborator/rights review. |
| `an-assessment-of-non-traditional-regression-models-for-count-data` | 2018 `NonTraditionalCountRegression.pdf`; archive as a historical talk. |
| `estimating-player-contribution-in-hockey` | 2017 `hockeyPresentation.pdf`; archive with its external original-paper link. |
| `gibbs-sampler-in-python` | Collaborative 2016 slides and `writeUp.pdf`; archive both, preserving Tyler Olson credit. |
| `introduction-to-sql-server-rodbc-ggplot2-with-pitchfx-data` | Collaborative 2015 `projectSlides.pdf`; archive with Sam Justice and Tyler Olson credit. |
| `midwest-home-price-index` | 2017 slides and paper PDFs; archive as historical analytical work. |
| `modeling-probability-of-nhl-goal` | 2017 slides and creative-component paper; archive with the existing GitHub Shiny-source link. Do not imply that a live app has been preserved. |
| `predicting-the-2016-ncaa-mens-basketball-tournament` | Collaborative 2016 slides and report; archive with Tyler Olson and Tom Tran credit. |
| `JNaiveBayes` | Collaborative 2017 `JNaiveBayes.pdf`; keep About's software link and consider archiving the paper alongside its credited source. |

The remaining legacy `finding-the-best-bracket` page is explicitly a draft with a future 2027 date and no attachment. The legacy repository also tracks its generated HTML, although it is absent from the tracked sitemap and presentation listing; keep it out of CentralStatz production unless Alex chooses to publish it. Five legacy `topics/*.qmd` pages are curated listings of articles already migrated, with short introductory text. They are not unique article content; their old URLs need redirect decisions, but rebuilding five topic pages is optional. Do not use age alone as a reason to remove the PDF projects. Check collaborator credit and public redistribution context before copying the collaborative PDFs. The old presentation index is a directory of these items, not a substitute for preserving the documents it links to.

## 6. Recommended archive architecture and visibility

Use a small `archive/` namespace only for material that needs a CentralStatz-hosted destination: for example, `archive/presentations/<slug>/slides.html` with a short `index.qmd` where title/context is needed, and `archive/projects/<slug>/index.qmd` with PDFs beside it. One optional `/archive/` listing can replace the old project index. Existing About, Lab, and Blog pages can link to selected entries; keep Archive out of primary navigation. Software pages with durable GitHub/package destinations and the Statistical Rethinking book can stay as external references without duplicate archive pages.

**Recommended visibility:** a selected talk may be linked from About or a related Lab page; older work can appear in a small secondary listing; a standalone deck can be reached by its known URL. Rendered public pages are public even if unlisted. By default give published archive pages accurate CentralStatz canonicals and allow the normal sitemap; decide `noindex` only for a specific reason. Keep drafts and any material with unresolved permission or privacy context in the repository and outside `_quarto.yml`'s render scope. Avoid a new database, navigation section, search service, or mandatory build wrapper.

`_quarto.yml` currently has an explicit render list, so adding archive `*.qmd` later would require an explicit pattern. Static HTML/PDF assets should be declared or linked so ordinary `quarto render` copies them. Slide HTML from three decks has relative `../../site_libs/` dependencies and neighboring images; simply copying one HTML file would break it. The Toggling deck is largely embedded in its 8 MB HTML but still has hard-coded old-domain links and external YouTube/media references.

| Preservation option | Fit and tradeoff |
|---|---|
| Package the tracked `slides.html` with its referenced assets and an isolated subset of legacy `site_libs` | **Recommended first pass.** Preserves the existing Reveal.js experience without running historical R. Inspect the full dependency closure, adjust old-domain links and relative paths, and declare static resources in the same ordinary Quarto project. The three non-embedded decks need local library/image copies; the embedded Toggling file is large. Future slide editing would require a deliberate rebuild from preserved source. |
| Move `slides.qmd`, custom SCSS/images and matching `_freeze/presentations/...` into the Quarto render scope | More maintainable when actively editing slides, but relocation changes freeze paths. The Kattan deck also needs the legacy `timeline` extension. The open-source deck has two executable R chunks, so rendering it individually or editing it during preview risks execution. Test this only in a controlled later implementation pass. |
| Keep only external YouTube links | Useful for three talks, but videos do not preserve slides, speaker notes, or the Kattan deck, which has no listed video. |
| Leave slides on ZajichekStats | Works only while the legacy host remains available; it does not meet the self-containment goal. |

For the static option, a small `archive/site_libs/` subset can keep legacy Reveal.js assets separate from CentralStatz's current `site_libs`; copy only files actually referenced by the decks. Preserve presentation-specific styling and the original `slides.qmd` outside the render scope as an editing source if static HTML is the public artifact. Correct old-domain links and any metadata in the published copy, verify relative resources and Reveal.js interaction, then verify a normal whole-project render leaves the archive intact. No historical slide code was executed during this assessment.

## 7. Technical migration work recommended next

1. **Proceed without another editorial decision:** build a controlled archive proof for the four referenced slide decks, package all local resources, preserve event/institutional credit, update About's four links, and inspect each deck in a browser. The Kattan deck's `timeline` extension and the open-source deck's frozen R output are the two special cases. Keep the native Quarto commands.
2. **Decide before copying:** select which of the 13 older PDFs and brief landing pages should be public, especially collaborative reports and papers. Source can be preserved while rights and presentation are decided. Decide whether the old project index gets a small archive listing or redirects to About.
3. **Investigate the Shiny-server reference:** determine whether `apps.zajichekstats.com` and its demo are still public and whether the underlying app deserves independent hosting. A historical note or code link may be sufficient; a website redirect cannot reproduce a running app.
4. **After destinations exist:** scan old-domain references again, validate local resources, frozen output, canonicals, RSS and sitemap, and prepare a URL-by-URL redirect table. Redirects and hosting changes are a later task. Avoid installing historical computational environments or executing old talks to achieve preservation.

## 8. Website integration and contextual opportunities

The common navigation, footer, charcoal/gold/blue palette, and shared stylesheet make the major sections structurally cohesive. The homepage remains advisory-oriented; the Lab pages carry project status and limits; Blog is personal writing; Publications is a bibliography; About connects the individual to the practice without claiming employer work. No fundamental rebrand is indicated. The largest current gap is discoverability of relationships, not a missing top-level section.

| Source → related content | Why and suggested mechanism | Timing |
|---|---|---|
| `lab/projects/readmission-risk-pool-platform/index.qmd` → `blog/conceptualizing-the-readmission-risk-pool/`, `blog/introducing-the-readmit-r-package/`, and the Toggling talk/video | These show the idea, package, and interface evolution. The Lab page already links the original `managing-the-readmission-risk-pool/` article; a short “Related work” list could supply the rest. A video link is safer and lighter than an automatic embed. | After slide destination exists; editorial selection. |
| `about/index.qmd` riskcalc software entry → archived riskcalc talk and `4mo5V_rjUhM` | Makes the institutional software contribution inspectable while retaining Cleveland Clinic attribution. A compact text link is sufficient. | After archive migration. |
| `blog/the-overlap-weight/` ↔ the 2024 overlap-weights citation in `publications/index.qmd` | A clear method-to-paper relationship. A short link outside the citation list, or a careful article note, is enough. The article has frozen execution output, so source-only edits require the documented whole-project workflow and rendered-output inspection. | Editorial pass after technical migration. |
| `about/index.qmd` → selected archive items and independent GitHub/book links | About can remain concise while offering a route to older papers and talks. | Once the archive scope is chosen. |

The hospital price-transparency Lab page has no equally direct published historical article in the current blog; `whats-in-these-machine-readable-files` is an unpublished draft. Do not link or publish it merely to fill a related-content section. YouTube embeds already appear where they are integral to blog articles. For new placements, prefer a labeled video link or user-initiated responsive embed with a descriptive title, transcript/captions where available, and awareness of third-party loading. No automatic wall of videos is warranted.

## 9. Navigation, editorial, and visual observations

The current Home, Services, Lab, Blog, Publications, About, Contact order is understandable and should remain stable during technical migration. Services and Contact are homepage anchors; About, Blog and Publications have full pages and global navigation links. The homepage bio links to About. Archive should be secondary or contextual, not another primary item. Once the archive exists, reconsider `website.search: false`: native Quarto search could help visitors find 35 articles and 45 citations without a new service, but test its index size, result quality, and draft exclusion before enabling it. Search is optional and does not block self-containment.

Shared `styles.scss` has page-specific rules for article width and overflow, publication year headings/citations, and About lists. The previous Publications/About pass visually checked both new pages at desktop and narrow widths; this assessment did not repeat browser inspection or test interactive behavior. The source and output scan found no broken local target or anchor. Potential refinements, after migration, are a restrained related-resources treatment on Lab/About, easier scanning of the long bibliography (for example, a small year jump list), and a compact archive index. These are editorial/usability opportunities, not confirmed defects. Preserve the root editorial hero and Lab workbench distinction and keep all new material within the shared design system. Any later slide or PDF embed should have a direct download/full-screen link and responsive dimensions.

## 10. Future legacy-domain transition

The tracked legacy sitemap has 67 entries and old `site-url`/canonical metadata; the current CentralStatz sitemap has 43 entries. Candidate redirects should cover both pretty paths and `index.html` forms where used. Repository output is not evidence of current hosting controls or live URL behavior.

| Legacy route family | Candidate destination / decision |
|---|---|
| `/post/<slug>/` for 35 published articles | Direct `/blog/<slug>/` redirects, preserving fragments where possible. Eight draft routes require explicit nonpublication treatment. |
| `/publications.html`, `/about.html` | Direct `/publications/`, `/about/`. The accepted manuscript's old root PDF URL should map to `/publications/OW_AcceptedManuscript_20240830.pdf`. |
| `/presentations/<slug>/` and `/presentations/<slug>/slides.html` | Direct to a matching archived page/deck when preserved; otherwise to a relevant About/software/external resource only after deciding what the old page contributed. Document filenames deserve separate mappings. |
| `/presentations.html` | Small `/archive/` listing if built, or another chosen curated destination. |
| Five `/topics/<slug>.html` hubs | Articles already exist; choose `/blog/`, a future filtered/search route, or a small curated equivalent. Avoid pretending that a generic blog index exactly reproduces a topic hub. |
| `/index.xml` | `/blog/index.xml`, if the new RSS feed is the desired successor. |
| Legacy homepage `/` | Editorial decision: old home is a blog landing while new `/` is consulting-oriented. `/blog/` is the closer content equivalent, but brand-transition goals may favor `/`. |
| `apps.zajichekstats.com/*` | Investigate separately from static website redirects; a running app may have no static equivalent. |

The legacy navbar also points to an external MailerLite Subscribe form; `../zajichek/subscribe.html` is source only and absent from tracked legacy output. CentralStatz has no subscription flow. This is a separate product decision, not a blocker to preserving the identified articles, slides, and PDFs.

Before implementation, confirm domain/hosting and redirect authority, live deep-link and asset behavior, external backlinks/traffic where available, and any desired period of parallel hosting. The current task did not inspect hosting settings, DNS, analytics, Search Console, or live deep URLs. Do not change either live site or the legacy repository from this assessment.

## 11. Open decisions and limits

Alex's input is needed on (1) which older PDFs and brief project pages to republish, particularly multi-author work; (2) whether to create a small public archive index; (3) whether the unlabeled second riskcalc video has a useful distinct role; (4) whether the historical Shiny server should remain a link, become a dated note, or have a separately hosted replacement; (5) where the legacy homepage and topic hubs should redirect; and (6) which archive items, if any, should be excluded from indexing. The four publications without Alex's displayed name and the accepted manuscript are settled and are not open decisions.

This is a static repository assessment. It did not perform a whole-site render, re-execute code, verify external video/site availability, inspect browser visuals anew, assess PDF redistribution rights, or confirm deployment/redirect control. The recommended archive structure and redirect destinations are proposals, not existing routes. Only this document and its CSV companion were added; no source, configuration, frozen results, or generated output was changed.
