# CentralStatz website content integration assessment

December 9, 2026 · Assessment for Alexander Zajichek · No website changes proposed here have been implemented.

## Overall judgment

CentralStatz already reads as one professional website with clear but complementary purposes: the homepage explains the advisory practice, the Lab makes selected independent work inspectable, the Blog retains Alex's individual voice, Publications records scientific work, and About connects those strands without claiming that employer or collaborative work was CentralStatz consulting. The four presentation decks and older project documents have an appropriate secondary home in the archive. The main opportunity is to make a few existing connections clearer, not to restructure the site.

This assessment is based on the current Quarto sources, configuration, shared styles, navigation, and tracked `_site` pages. I read the content behind the relationships discussed below, including the relevant articles and presentation source. The rendered Blog listing contains 35 article cards. I did not re-render or execute any content. A headless browser failed before producing screenshots, so the visual observations below come from rendered HTML structure and responsive stylesheet rules rather than a completed desktop/mobile browser review.

## What is working

- **Consulting entry point.** `index.qmd` moves from the analytical partnership proposition to Evaluate, Design, Build; the philosophy explains the reasoning behind those services; the contact form stays conversation-first. The short biography already links to the fuller About page. The homepage does not need a research showcase or examples recast as client cases.
- **Honest Lab context.** `lab/index.qmd` describes hypotheses, artifacts, limits, and useful tests. The two project pages identify what exists now and where validation is still needed. The price-transparency page connects `cmsmrf` to a real, published-file walkthrough while explicitly declining unsupported price comparisons or endorsement claims.
- **Distinct professional voices.** `blog/index.qmd` is a chronological record of individual writing. `publications/index.qmd` is a bibliography, not an advertising page. `about/index.qmd` distinguishes CentralStatz work from institutional and collaborative contributions and already links writing, publications, software, talks, and the archive.
- **Restrained navigation and design.** The seven primary links in `_quarto.yml` cover the main destinations; the archive is discoverable from About without becoming a primary destination. Shared typography, palette, widths, and mobile breakpoints in `styles.scss` support the different page layouts without making them identical.

## Relationships worth exposing selectively

| Existing material | Substantive relationship | Editorial judgment |
| --- | --- | --- |
| [Managing the Readmission Risk Pool](/blog/managing-the-readmission-risk-pool/) (2024) and `lab/projects/readmission-risk-pool-platform/index.qmd` | The article frames the earlier practical problem; the current Lab page already cites it twice. | Keep the existing historical reference; no third link or article rewrite. |
| [Introducing the Readmission Risk Pool Platform](/blog/readmission-risk-pool-platform/) (November 2026) | Explains why the original `readmit` Hospital-Specific Report utilities gave way to the current risk-pool platform. | One labeled development-history link from the current Lab page would clarify the progression. It is a dated article, not the package manual. |
| [Conceptualizing the Readmission Risk Pool](/blog/conceptualizing-the-readmission-risk-pool/) (January 2026) | Explains the population currently at risk and why a static discharge score is limited. | Useful background, but the Lab page already states the central concept; no extra link needed now. |
| [Building a custom LLM-powered Shiny app for hospital readmissions](/blog/building-an-llm-powered-shiny-app-for-hospital-readmissions/) (2025), its [video](https://www.youtube.com/watch?v=YlLcxuAjgJw), and [Toggling Between Traditional and Chat-Based Data Filters in Shiny](/archive/presentations/toggling-between-traditional-and-chat-based-data-filters/slides.html) (2026) | These show a separate Wisconsin HRRP data explorer and two filtering interfaces. The talk's [video](https://www.youtube.com/watch?v=fcTKGXL7tNM) is already linked from About and the archive. | Good evidence of interface experimentation, but neither depicts the present RRP application. Do not embed either in the RRP Lab page without a compelling reason to explain that distinction. |
| [The overlap weight in survival analysis](/blog/the-overlap-weight/) (2023) and the 2024 overlap-weight statistical primer in `publications/index.qmd` | Both involve overlap weighting. The article translates a survival-analysis simulation; the paper is a statistical primer on exact covariate balance. | A real methodological connection, but not a direct explanation of that specific paper. Leave the bibliography unannotated. |
| [The Statistics Before the Statistics](/archive/presentations/statistics-before-the-statistics/slides.html) (2026) and [What decision are we trying to make, anyway?](/blog/what-decision-are-we-trying-to-make/) (2025) | Both show the problem-first reasoning behind “Structure Before Sophistication,” in a personal talk and a statistical-methods essay respectively. | About already lists the talk. A single essay link on the homepage is an optional way to let interested readers go deeper. |

The `cmsmrf` price-transparency project has a more direct example in its package website's [Aspirus walkthrough](https://cmsmrf.centralstatz.com/articles/aspirus.html) than in any published Blog article. The related machine-readable-files draft is unpublished. No Blog link or draft publication is warranted to fill that gap.

## Recommended refinements

Each item below is independent. The quoted replacement text is a proposal for review, not an instruction to apply it automatically.

### 1. Name both active Lab areas in the homepage aside

**Existing context.** `index.qmd`, Lab introduction, lines 115–121: the aside says “CURRENT AREAS OF EXPLORATION” but lists only “Readmission risk trajectories.” The Lab landing page lists two active projects.

**Proposed alteration.** Keep the current heading and replace that single line with two compact, linked lines:

> [Readmission risk trajectories](/lab/projects/readmission-risk-pool-platform/)\
> [Hospital price disclosures](/lab/projects/hospital-price-transparency-data/)

**Why.** A visitor gets an accurate, tangible preview of the Lab without adding another section or pulling experimental work into the service cards. The labels describe the questions rather than overstating maturity. **Tradeoff:** two links add a little density to a small aside; check wrapping at narrow widths when implemented. **Scope:** small editorial change, with a minor spacing adjustment only if the existing aside requires it.

### 2. Add one development-history link on the Readmission Risk Pool page

**Existing context.** `lab/projects/readmission-risk-pool-platform/index.qmd`, “Why this matters,” lines 68–72, already says, “I began exploring that idea several years ago. The original 2024 article explains the practical problem that started it.” The later article explains the change from the original HRRP report tools to RRP.

**Proposed alteration.** Immediately after the sentence linking the 2024 article, add:

> The later [account of the platform's development](/blog/readmission-risk-pool-platform/) explains how the original `readmit` tools evolved into the present risk-pool approach.

**Why.** Readers can distinguish the original idea, a discontinued implementation, and the present platform in chronological order. The package website remains the source for current instructions. **Tradeoff:** another article link increases reading options and the 2026 post uses a more personal, time-specific voice; label it as development history, not current documentation. **Scope:** one contextual sentence; no historical article edits or new resource section.

### 3. Resolve the `readmit` version wording before further RRP promotion

**Existing context.** The Lab page's “What is available today” and “Project state” sections (`lab/projects/readmission-risk-pool-platform/index.qmd`, around lines 75 and 90) present `readmit` 1.0.0 as available now. The November 18, 2026 article `blog/readmission-risk-pool-platform/index.qmd` says 1.0.0 began the new platform and that the then-current CRAN version was 1.1.0. These are inconsistent as descriptions of the current release. This assessment does not independently verify today's CRAN version.

**Proposed alteration, after Alex confirms the live release.** Preserve the historical milestone but make the current-state wording less brittle. Replace “Version 1.0.0 is the first major public release” with “Version 1.0.0 marked the first major public release; the [package website](https://readmit.centralstatz.com/) has current installation and reference material.” In the “Available now” aside, replace “`readmit` 1.0.0 on CRAN” with “`readmit` on CRAN” and retain the rest of that list. If a specific current version is important, use the verified number consistently in both places.

**Why.** The Lab is the current-facing project page and should not suggest an earlier release is current. **Tradeoff:** omitting the live version is less immediately specific, but avoids a recurring editorial update for every package release. **Scope:** small accuracy edit conditional on release verification; no code or package change.

### 4. Give Publications a present-day introduction

**Existing context.** `publications/index.qmd`, introductory paragraph at line 18, opens “This bibliography preserves the publication collection from Alexander Zajichek's previous professional site.” The paragraph under “Clinical and healthcare research” at line 22 refers to “The source bibliography.” Those phrases describe the migration process more than the page's purpose for a current visitor. The complete citation collection and accepted manuscript are valid and should remain untouched, including entries whose displayed author list does not contain Alex's name.

**Proposed alteration.** Replace only the line 18 paragraph with:

> This bibliography presents scientific publications from Alex Zajichek's professional research record. Citations preserve their listed authors and publication details. The research belongs to its authors and institutions; these publications are distinct from CentralStatz consulting work.

Replace only the second sentence of the line 22 paragraph with:

> Entries are grouped by research context and year; individual papers are not assigned to an employer where the citation does not establish that affiliation.

**Why.** The page reads as an established bibliography while retaining the important ownership and institutional distinction. **Tradeoff:** “professional research record” is broader and less explicit about the collection's provenance; the original migration provenance remains documented in repository history and assessments. **Scope:** two editorial sentences; no citation, author, link, or publication-count changes.

## Optional refinements

### A. Offer one deeper philosophy reading from the homepage

**Existing context.** `index.qmd`, “Structure Before Sophistication,” around lines 82–99, already explains clear questions, defensible logic, reproducible systems, and appropriate tools. The April 2025 essay [What decision are we trying to make, anyway?](/blog/what-decision-are-we-trying-to-make/) argues that statistical interpretation should be tied to a real decision.

**Proposed alteration.** After the principle grid, add one quiet text link: “For a deeper example of this reasoning, read Alex's essay [What decision are we trying to make, anyway?](/blog/what-decision-are-we-trying-to-make/).” **Why:** lets an interested visitor see the person behind the philosophy and a concrete methodological argument. **Tradeoff:** the essay is personal and focuses on statistical significance, so it may distract a consulting visitor; the current section is already complete. **Scope:** one optional contextual link, no article list or service-card links.

### B. Give the homepage biography a direct Publications route

**Existing context.** `index.qmd`, “Meet Alex Zajichek,” around lines 135–145, makes healthcare research experience apparent and links to About. About already links to Publications, and Publications is in the main navigation.

**Proposed alteration.** If direct evidence from the homepage is a priority, replace “[More about Alex's background and work](/about/).” with “Explore [Alex's background and work](/about/) or [scientific publications](/publications/).” **Why:** a researcher can reach the bibliography from the short biography. **Tradeoff:** the extra link may add little because the navigation and About already provide it; it should not become a publication counter or institutional-logo strip. **Scope:** one optional sentence.

### C. Trial native Quarto search if article discovery becomes a recurring problem

**Existing context.** `blog/index.qmd` shows 35 chronologically sorted articles with dates and descriptions. `_quarto.yml` sets `search: false`. A reader looking for an older method or software article may need to scan the listing.

**Proposed alteration.** As a separate, reversible experiment, change `_quarto.yml` from `search: false` to Quarto's built-in `search: true`; review the resulting search control, indexed pages, and narrow-width navigation before keeping it. **Why:** topic and title lookup across Blog, Lab, and Publications may help visitors with a specific interest. **Tradeoff:** it changes the shared header, can surface historical content without context, and adds generated search assets. Keep the existing chronological listing regardless. **Scope:** optional native Quarto setting, not a custom search system or taxonomy.

## Leave unchanged

- **Evaluate, Design, Build and the main contact path.** Existing service descriptions are clear. The RRP and `cmsmrf` projects, Cleveland Clinic work, publications, and old talks demonstrate capabilities in their own contexts; placing them as service-card examples would invite a consulting-case-study reading they do not support.
- **Lab landing page and price-transparency project structure.** Their stated stages, limitations, and participation requests are useful. The price-transparency page already links the package, worked example, data-model context, and source. No unrelated healthcare article or unpublished draft needs promotion.
- **Historical article bodies and the Publications citations.** The current pages can provide context without rewriting dated posts, changing frozen calculations, annotating every paper, or reopening attribution decisions. The overlap-weight article and primer should remain separate unless Alex wants a clearly labeled methodological cross-reference later.
- **About's overall organization and the archive's secondary position.** About already covers work history, education, software, presentations, videos, and archive access without becoming a résumé dump. The 2026 “Statistics Before the Statistics” deck supports the philosophy, but About already lists it. Archived PDFs remain properly contextualized in the archive.
- **Video placement for now.** The 2025 HRRP Shiny demo video and 2026 filter-toggle talk are about a different application from RRP; an embed on the RRP page would create more explanatory burden than value. The `riskcalc.org` and open-source talk videos are already linked from About; they need no repeat embed. A simple, explicitly historical link would be preferable if a future page has a specific reason to discuss either demonstration.
- **Visual system and primary navigation.** The rendered hierarchy and shared CSS do not reveal a reason to redesign layouts, add top-level destinations, or make the Blog corporate in tone. The homepage's calm editorial hero and the Lab's workbench hero serve different purposes within the same identity.

## Visitor paths and decisions for Alex

| Visitor | Present path | Meaningful gap or decision |
| --- | --- | --- |
| Healthcare organization considering help | Home → Services → Contact; About for experience | No structural gap. Choose whether the optional Publications link adds useful evidence. |
| Lab project reader | Lab → project → package site, code, feedback; RRP → 2024 article | Add one RRP development-history link; verify version wording. |
| Technical article reader | Blog article → primary navigation; Blog index for more writing | Decide whether native search would materially improve discovery. |
| Researcher checking scientific work | Publications → bibliography and manuscript; About for roles | Update migration-oriented introduction; keep citations and ownership boundaries. |
| Visitor seeking a package or talk | About → software, videos, slide decks; archive for earlier work | No new navigation destination needed. |

Two factual checks need Alex's input before related accuracy edits: confirm the current `readmit` release, and confirm the date/status of the Cleveland Clinic “February 2023–present (as listed in the legacy professional profile)” entry in `about/index.qmd`. After the latter check, remove the migration caveat or update the date as appropriate. This assessment does not infer employment status from the old profile. The philosophy link, direct Publications link, and search trial are matters of editorial preference; the existing site works without them.

## Assessment limits

I inspected repository sources and tracked rendered HTML, not a deployed site or live external resources. I did not audit video availability, external package versions, publication metadata, or historical applications. I did not run Quarto because this assessment must preserve generated output and avoid re-executing historical content. Desktop/mobile screenshots were not available after the local headless browser exited before capture; any proposed spacing or search-control change should receive a visual check if implemented.
