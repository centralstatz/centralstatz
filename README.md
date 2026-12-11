# CentralStatz website

This repository contains the Quarto source for [CentralStatz Statistical & Data Sciences LLC](https://www.centralstatz.com/).

## Site architecture

The root site presents CentralStatz’s advisory, analytical-leadership, systems-design, and implementation work. Services and Contact remain homepage anchors; `/about/` provides a dedicated professional biography while the homepage keeps a shorter introduction.

CentralStatz Lab lives at `/lab/`. It is a complementary space for public analytical frameworks, methods, and prototypes. Lab project sources live at `lab/projects/<slug>/index.qmd` and render to `/lab/projects/<slug>/`.

Blog articles live under `blog/<slug>/index.qmd`, the blog listing at `/blog/`, and the initial Publications page at `/publications/`. The site uses one Quarto configuration, global navigation, footer, and shared `styles.scss`. Shared tokens and components live in that stylesheet; Lab-only components use `lab-` or project-specific classes. Any shared-style change should be checked on the root homepage, Lab homepage, a project detail page, and a blog article.

Shared company assets such as the logo and portrait live at the repository root. Lab-only visuals should live beside their project in `lab/projects/<slug>/`. Existing case-study assets remain beside their source pages under `case-studies/` and may be referenced by Lab projects when they are the genuine artifact.

Historical slides and project PDFs live under `archive/`. The four slide decks are preserved as rendered HTML with their local assets and libraries; `_quarto.yml` copies them as static resources during an ordinary render. Their original Quarto source, supporting files, and available frozen results are retained under `archive-source/`, which is excluded from the website render. The small `/archive/` index links the public materials without adding a primary navigation item.

## Preview and build

Install Quarto 1.7 or newer. From the repository root, preview changes and render the complete site with the usual Quarto commands:

```sh
quarto preview
quarto render
```

Blog articles inherit `freeze: true` from `blog/_metadata.yml`. Whole-project renders reuse their saved computational results in `_freeze/`, so routine builds do not need the historical R packages. Project-level preview also reused those results at startup and while editing ordinary pages, shared styles, and the blog listing in local tests.

Quarto can execute an individual frozen article when that article is rendered directly or changed while preview is running. A synthetic R article with an execution sentinel confirmed this for both metadata and prose edits. To change historical article text without running its code, stop preview, edit the article, run the whole-project `quarto render`, and restart preview. To update its computation intentionally, render that article with its required environment, inspect the output, and commit the regenerated freeze results and assets.

`scripts/render-frozen-site` remains an optional migration check: it runs a whole-project render with blocking `R` and `Rscript` commands first on `PATH`. It detects attempts to invoke those executables in that shell; it is not a general execution sandbox or part of routine preview, rendering, or publishing.

## Historical article freeze layout

For an article at `blog/<slug>/index.qmd`, keep its saved execution results at `_freeze/blog/<slug>/index/`. Copy the corresponding article assets beside `index.qmd` and any required `_freeze/site_libs/` widget libraries. Do not copy legacy `_site/` HTML as source. The `blog/_metadata.yml` file sets `freeze: true` for whole-project renders. Preserve article slugs, dates, authors, source code, and complete frozen figure directories.

An isolated Quarto 1.7.33 test confirmed that moving an article from `post/` to `blog/` together with its matching freeze directory preserves its token and figure without executing R during a whole-project render. The result also held when the HTML theme or description changed. A missing freeze result caused the optional R guard to fail. Check each newly migrated article's freeze results and assets before adding it to the site.

The blog contains all 35 historical published articles. The four representative articles from the foundation remain in place. For articles with frozen computational output, displayed code or prose can also be stored in `execute-results/html.json`; narrowly update those saved strings when a source-only link or path correction does not reach the rendered page.

The complete historical blog is now under `blog/<slug>/`. Unpublished drafts remain under `drafts/blog/<slug>/` with `draft: true`; the project render configuration excludes `drafts/` so `quarto render` produces no public draft pages. To inspect one intentionally, preview its source directly with `quarto preview drafts/blog/<slug>/index.qmd`. This single-document preview shows the draft content outside the full site layout and writes temporary `index.html` and `index_files/` beside the draft; remove them afterward. To publish a draft later, move its directory into `blog/`, remove `draft: true`, add its CentralStatz canonical URL, and review any required frozen output and assets before a whole-project render.

## Email subscription

`/subscribe/` is the permanent signup URL. It and the Blog listing contain the existing MailerLite inline form. Both pages load `_includes/mailerlite-head.html`; the form placeholder uses `data-form="mftqti"`. The homepage and shared footer link to `/subscribe/`. `blog/_metadata.yml` adds `_includes/blog-subscribe.html` after published article content, so future Blog articles inherit the invitation without article-specific markup; the Blog listing hides that invitation because it already has the inline form. Maintain form design, subscriber settings, and confirmation behavior in MailerLite. Keep the loader limited to pages with inline forms, and use the ordinary whole-project `quarto render` to propagate shared changes while reusing frozen article results.

## Lab projects

The Lab homepage listing reads project front matter and uses `_templates/project-card.ejs.md`. To add a project:

1. Run `scripts/new-lab-project project-slug "Project Title"`.
2. Replace all scaffold TODOs with supported content and set `draft: false`.
3. Add a truthful visual and provenance metadata when available.
4. Run `scripts/validate-lab-projects` and `scripts/test-lab-project-tools`.
5. Run `quarto render` and inspect `/lab/` and `/lab/projects/<slug>/`.

Full evidence, privacy, stage, status, visual, and ingestion guidance is in `docs/lab-project-ingestion.md`. Agent skills are under `.agent/skills/` and target the `lab/projects/` structure.

## Routes and checks

Primary current routes are `/`, `/lab/`, `/lab/projects/<slug>/`, `/blog/`, `/blog/<slug>/`, `/publications/`, `/about/`, `/subscribe/`, and `/thank-you.html`; Services and Contact remain root-homepage anchors. After structural changes, confirm generated files exist, inspect internal links and assets, run `git diff --check`, and check that rendered output contains no local filesystem paths.

See `docs/lab-subsite-integration.md` for the branch comparison and integration decisions.
