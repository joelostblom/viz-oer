# Working on viz-oer

This is a Quarto textbook about data visualization, with reading pages and Reveal.js slides
generated from the same chapter sources. Examples usually pair Python/Altair with R/ggplot2.
Read `README.md` for detailed authoring conventions and troubleshooting. Treat the current
configuration and source files as authoritative when earlier conversation notes differ.

## Collaboration and scope

- Start with `git status` and inspect existing changes. The author often edits, stages, and
  commits concurrently. Reread relevant files before patching them; preserve unrelated changes,
  staged work, untracked notes, notebooks, and local editor settings.
- Keep changes focused on the request. For prose or organization changes, preserve executable
  examples, datasets, and identifiers unless their modification is necessary or requested.
- Do not stage, commit, tag, or publish unless requested.
- Preserve an active Quarto preview unless asked to stop it. Use an isolated temporary project
  outside the checkout for validation that would interfere with its caches or output.
- Keep machine-specific paths, IDE interpreter selections, and temporary validation artifacts
  out of shared configuration. Use paths relative to the project or discover installed tools.

## Repository map and stable paths

- The repository root is the Quarto, uv, and uvr project root. Run commands there.
- `index.qmd` contains the Welcome page directly; `chapters/chapter-key.qmd` explains conventions.
- `chapters/*.qmd` contains the chapters. `_quarto.yml` controls reading order, parts, and numbering.
- `data/` contains shared dataset snapshots and provenance notes.
- `assets/images/` and `assets/audio/` contain media; `assets/styles/` and `assets/scripts/`
  contain presentation styles and browser behavior.
- `src/filters/` contains Quarto Lua filters. `src/utils.py` and `src/utils.R` provide helpers.
- `src/data_processing/` and `src/export_*_figures.py` prepare data and extract lecture assets.
- `_extensions/` contains tracked Quarto extensions, including the live-code extension.
- `_book/`, `.quarto/`, `*_files/`, and `*_cache/` are generated artifacts. Edit their sources;
  do not commit generated output or remove it while another process is using it.

Use stable, descriptive chapter filenames without numeric prefixes. Reordering the book should
only require changing `_quarto.yml` and the affected narrative transitions. A title refinement
does not automatically require a filename change. Preserve cross-reference IDs such as
`sec-summaries` even when titles change. Filenames determine published URLs; do not assume
redirects exist when considering a rename.

Keep chapter sources free of leading underscores. Quarto can treat an underscored standalone
source as outside its project, bypassing project settings. The preamble uses ordinary filenames
and unnumbered headings, not special filename handling.

Path conventions inside chapters:

- Runtime Python/R paths: `data/vega-cars.csv`, `source('src/utils.R')`,
  and `from src.utils import show_df`.
- Markdown media: project-root-relative paths such as `/assets/images/example.svg`.
- Includes: source-relative paths, typically
  `{{< include ../_extensions/r-wasm/live/_knitr.qmd >}}`.
- Slide metadata: `chapter-slides: ../slides/composition.html` for `composition.qmd`.
- Output: `_book/chapters/<stem>.html` and `_book/slides/<stem>.html`; Welcome is `_book/index.html`.

## Reproducible environments on another machine

Install uv, uvr, and Quarto. Consult `.github/actions/setup-book/action.yml` for tested tool
versions and Linux setup details. Use `.python-version`, `uv.lock`, and `uvr.lock` for the actual
runtime/package pins; avoid duplicating them in new scripts. In particular, do not casually
upgrade Python: reticulate compatibility has required a specific Python pin.

The following examples use a POSIX-compatible shell, as do the Make targets:

```sh
uv sync --locked
r_version=$(uv run --locked python -c 'import tomllib; print(tomllib.load(open("uvr.lock", "rb"))["r"]["version"])')
uvr r install "$r_version"
uvr sync --frozen
uvr activate --write-shim
. .uvr/activate
```

For other shells/platforms, use the corresponding supported activation mechanism. Geospatial
R packages may need platform system libraries; uvr's `--install-system-deps` option and the CI
setup are useful references. Do not copy Linux package-install commands blindly to other systems.

- Activate uvr and run uv/Quarto in the **same shell**. Activation supplies the managed R
  executable and package library. A project `.Rprofile` is not required for this workflow.
- Use `uv run` for Python rather than the system interpreter. The virtualenv interpreter is
  `.venv/bin/python` on POSIX and `.venv/Scripts/python.exe` on Windows.
- The Altair dependency currently uses a Git branch fixing VegaFusion HTML output through
  reticulate. Preserve its locked revision unless dependency changes are part of the task.
- Update and review the corresponding lockfile when changing `pyproject.toml` or `uvr.toml`.
  Do not regenerate locks merely to get a routine render working.
- When diagnosing interpreter discovery, an explicit selection can help:
  `export RETICULATE_PYTHON="$(uv run --locked python -c 'import sys; print(sys.executable)')"`.
  Preserve the virtualenv path: resolving its symlink to the base Python can hide its packages.

Common commands:

```sh
make preview
make book
make slides
make positron

# Targeted checks after activating uvr:
uv run --locked quarto render chapters/composition.qmd
uv run --locked python src/build_chapter_slides.py --chapter composition
```

`make book` and normal preview renders already invoke the slide post-render hook. `make slides`
rebuilds all registered decks; it is not an extra prerequisite for a normal book build.

## Teaching and visualization conventions

- Introduce each technique as a response to a limitation or question raised by earlier material.
  Prefer connected examples and clear motivations over lists of chart rules or API features.
- Check prerequisites against the current book order. Explicit previews are fine; wording that
  assumes a later chapter has already been taught is not. Review introductions and conclusions
  when moving chapters between parts.
- Keep Python and R examples conceptually equivalent: use the same observations, missing-value
  handling, groups, denominators, and relevant scales. Explain genuine library differences.
- Distinguish variability of observations from uncertainty in an estimate. Label intervals and
  their interpretation explicitly. Show what summaries hide when it matters to the lesson.
- Distinguish an interaction's input, selection, and response. Details on demand is a purpose;
  a tooltip is one presentation mechanism. Interactivity serves exploration and communication.
- Prefer current Altair syntax, including `alt.when(...).then(...).otherwise(...)` for conditions.
- Preserve dataset provenance and third-party media credits. Reuse committed snapshots rather
  than introducing downloads during ordinary rendering. Preparation/export commands should be
  explicit and reproducible, not silently run by chapter builds.

## Reading pages and slides share sources

`src/build_chapter_slides.py` stages each registered chapter in a temporary project outside the
book, using `_chapter-slides.yml`. It adjusts include/media paths, executes the chapter, and
copies the finished deck and assets into `_book/slides/`. Keep this isolation: rendering decks
inside the book project has corrupted preview-format state in the past.

- `CHAPTER_ASSETS` is the authoritative deck registry and list of data/runtime dependencies.
  Register a chapter's stem there and add its `chapter-slides` metadata when introducing a deck.
  Do not assume every reading chapter has a deck; EDA is currently not registered.
- Images are discovered from chapter Markdown/HTML automatically. Data loaded by code must be
  registered explicitly. Keep browser/live-code `resources` declarations in sync where needed.
  New assets must still be committed for CI; discovery only handles staging them for rendering.
- `.slide-outcomes`, `.slide-visual`, `.slide-text`, `.slide-bullet`, and `.slide-subbullet` select
  presentation content. Unselected explanations generally become speaker notes.
- A `.slide-skip` heading omits the heading as a slide; a `.slide-skip` div omits its contents
  from slides and notes while retaining them in the reading view. Deep dives are reading-only.
- Use `slide-show: code`, `output`, or `both` for executable cells and `slide-title` for a
  presentation title. `src/_slide-chunks.qmd` is appended only to the staged knitr setup.
  The chapter must include the shared `_knitr.qmd` for these visibility hooks to run.
  Its visibility hooks must preserve `eval`; export examples with `eval: false` stay unevaluated.
- Keep synchronized language tabsets (`group="language"`) and existing fragment/reveal patterns.
  The README documents the more specialized layouts and annotations.
- `src/filters/chapter-slides.lua` constructs decks and note links.
  `src/chapter_reference_titles.py` improves chapter-reference labels in reading output.
- Matching chapter/deck filenames are important: `assets/scripts/chapter-slides.js` derives
  Escape's return URL from the deck filename and returns to a corresponding section when possible.
- Preserve `slide_render_environment()`: staged builds need the project virtualenv even when
  Quarto invokes the hook through system Python. Explicit `RETICULATE_PYTHON` overrides are
  respected, and outer Quarto project/preview environment variables must not leak into staging.
- Keep new shared slide assets in `SHARED_ASSETS` and relevant template resources/script includes.
  A targeted chapter build refreshes only that deck's HTML; rebuild affected decks after shared
  Lua/template changes rather than assuming a refreshed CSS/JS file updates their structure.

Slide-authoring pitfalls:

- Keep real headings outside text/visual selection wrappers. `.slide-fragment` keeps a heading
  on the current slide; `.slide-with-content` delays it until the first selected block reveals.
  Use a plain main heading when the title should be visible immediately on entry.
- `slide-title` on a selected cell or `.slide-visual` starts a dedicated slide. Omit it when
  keeping examples together in a comparison; use a titled `.slide-fragment` for a same-slide group.
- `slide-output-fragment: true` delays output after displayed code, normally with `slide-show: both`.
  An output-only cell already has an outer reveal, so adding this can create empty advances.
  For an immediately visible table/chart, use `slide-reveal: false` and omit the delayed-output flag.
- Inline selections require `[**Text**]{.slide-text}`, not `**Text** {.slide-text}`. Use inline
  code for literal answers or identifiers that must retain their capitalization.
- To reveal numbered items separately, put a `.slide-bullet` span in each source list item;
  wrapping the whole list in a `.slide-bullet` div reveals it together. Preserve list starts,
  styles, and skipped-item positions. Uppercase markers with periods need two spaces: `A.  Text`.
- Put `.slide-columns` and `slide-widths` on a tabset/div or first selected visual, not a heading.
  Keep a full-width main heading outside the content grid and mark column subheadings as fragments.
  In a visual-only comparison, each selected block becomes a column; three or more use equal widths.
- Tabsets are interactive by default; `.slide-tabset-flat` requests sequential headings and
  `.slide-columns` requests a comparison. Only selected content counts: one selected language
  renders directly without a tab bar, even if the book has multiple tabs.
- Tab panels deliberately use natural height. Keep selected content within the slide canvas
  rather than restoring automatic panel scrolling. Facet counts belong in the chart specification;
  the removed `slide-chart-columns` option should not be reintroduced.

Filter/browser implementation lessons:

- Preserve the `pre-ast` work in `src/filters/chapter-slide-options.lua`: callout titles and tab
  headings must be handled before Quarto consumes them. Reconstruct interactive tabs with native
  `quarto.Tabset`; browser code must wait until Tabby has assigned its roles before querying panels.
- Preserve the leading HTML comment guards in generated column/single-tab divs. Without them,
  a leading nested heading can turn the wrapper into an unintended Reveal slide section.
- `src/filters/figure-caption-links.lua` emits one caption-content wrapper to avoid Quarto skipping
  alternating links while moving caption nodes. Keep its Pandoc HTML writer body-only; a standalone
  document template can inject unrelated metadata and markup into captions.

Practical interaction/export lessons:

- Crosstalk `SharedData` keys should be character strings matching Plotly keys. Numeric/string
  mismatches can make linked filters produce empty charts.
- Filtering raw observations can recompute counts; precomputed summaries do not automatically
  recompute under arbitrary selection. Check the actual interaction, not only its initial image.
- Use Altair's `inline=True` and R's self-contained HTML export when an example promises offline
  use. Verify offline behavior instead of assuming a saved HTML file has no network dependencies.
- R Plotly dimensions use CSS pixels, whereas knitr figure dimensions use inches. Global knitr
  options use dotted names such as `out.width`; per-cell Quarto options use `out-width`.
- Ordinary mixed-language renders use knitr/reticulate. Avoid assigning to Python `_` in these
  chunks. Keep execution caching disabled: cached output does not restore Python session state.

## Positron troubleshooting

Editor execution and rendering are separate workflows. Diagnose the interpreter and working
directory inside the failing document session, not only in a standalone Console.

- Launch with `make positron` so R/Python environments are inherited. Fully quit an existing
  Positron instance first when changing environments; an existing process can retain old values.
- Set `"notebook.workingDirectory": "${workspaceFolder}"` for inline document execution.
  `_quarto.yml`'s `execute-dir: project` controls rendering, not inline kernels. Reopen/restart the
  document session after changing the setting. Do not commit machine-specific interpreter paths.
- Mixed-language inline output does not reproduce the shared knitr/reticulate rendering session.
  The first supported cell can determine the primary kernel, with the other language using Console.
- For a shared interactive session, keep knitr execution and use Console mode with
  `quarto.inlineOutput.enabled: false`, `quarto.cells.useReticulate: true`, and
  `positron.reticulate.enabled: "always"`. See the README for the full settings and workflow.
- Run Cell, Run Line, and Run All take different extension paths. Run Cell can wrap Python through
  reticulate; Run Line may need an explicitly selected Python (reticulate) Console. Run All and
  Run Above/Below have filtered cells by the first language. Run Cell and Advance or a Quarto
  render are useful checks. Recheck installed versions before assuming these limitations persist.

## Validation and publishing

Use checks proportional to the change. Documentation-only changes generally need review and
whitespace/link checks; a chapter example needs its reading and registered slide render; shared
filters, staging, JavaScript, or styles need relevant rendering/browser regressions.

When `tests/` is available, the tests use Python's `unittest` and may render Quarto fixtures:

```sh
. .uvr/activate
uv run --locked python -m unittest discover -s tests -p 'test_slide_assets.py'
uv run --locked --with playwright python -m playwright install chromium
uv run --locked --with playwright python -m unittest discover -s tests -v
```

- Inspect available tests and `git status`: some worktrees have local/untracked or historical
  regression files. Report stale tests and missing prerequisites; do not recreate removed features
  merely to satisfy an obsolete local test. Report skips as well as failures.
- For browser tests, use Playwright-managed Chromium or `PLAYWRIGHT_CHROMIUM_EXECUTABLE`.
  `QUARTO_CHROMIUM` separately selects Quarto's browser for diagrams. Discover executables on
  each machine rather than copying another developer's browser path.
- A successful exit code alone is insufficient evidence for a long render. Inspect logs for
  execution errors, warnings, and incomplete post-render hooks. Full book/deck builds can exceed
  tool timeouts; resume the missing work and distinguish a timeout from an actual render failure.
- Check generated local links, media, and unresolved cross-references. Exercise R and Python tabs,
  selections, exports, and slide return navigation when those behaviors change.
- Pair fragment/tab fixtures with the affected real chapter's click sequence. Check entry state,
  advance counts, teaching-tab restoration, nested/unequal language panels, and slide reentry.
  Pointer-selected tabs should release focus so arrows advance slides; deliberately keyboard-focused
  tabs retain their arrow/Home/End navigation.
- For tabset PDF checks, wait for `document.documentElement.dataset.slideTabsPrint === "ready"`.
  Verify all language/nested variants, canvas pixels, and SVG references, not just page counts;
  cloned pages need unique IDs and matching rewritten references.
- Test under a URL prefix such as `pull123/`, not just the site root. Use an HTTP server rather
  than file URLs for browser validation, especially with sandboxed browsers. Check offline HTML
  with networking disabled when offline functionality is part of the change.
- Finish with `git diff --check` and review the intended diff. Summarize what changed and which
  checks actually ran; do not reuse historical test counts as current evidence.

CI restores the locked environments via `.github/actions/setup-book/action.yml` and publishes
`_book/`, including slides. The PR workflow renders all changes targeting `main`; preserve that
coverage. Production cleanup preserves PR/diff snapshots, and fork PRs render without deploying.
Consult the current workflows before changing publishing behavior or assuming legacy URL support.
