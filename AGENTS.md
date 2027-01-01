# AGENTS.md

Guidance for work on the Rio Maker Space website. The
[rebrand guide](docs/rebrand/README.md) records the current route status, Stitch
references, decisions made during implementation, and where to resume.

## Stack and route migration

- Use Zola 0.23.6 or later and Tera. Content lives in `content/`, templates in
  `templates/`, and shared configuration in `zola.toml`.
- The Home, Projects and Events (listings and details), and About pages use `templates/base.html` and
  Lism CSS 1.1.0 pinned to jsDelivr. Legacy routes use `templates/index.html` and
  Tailwind v4. Keep Tailwind out of Lism pages.
- For a migrated page, extend `base.html` and fill the `content` block. It supplies
  the shared head, RMS header and footer, one main landmark, skip link, and
  body injects. The shared head derives metadata from the page or section.
  Set an optional `extra.stylesheet` on the page or section with a path relative
  to `static/` when the page needs extra styles. Projects and Events share
  `css/catalog.css` and `partials/rms/catalog_card.html`.
- Project and event details extend `templates/detail.html`. The shared prose
  and table-of-contents styles in `site.css` also serve institutional pages.
- Keep reusable site markup under `templates/partials/rms/`. Content-authored
  Tera components live in `templates/_components/`, including `columns`,
  `foto_responsiva`, and `gallery`. Preserve these when migrating detail templates.
  Use `{% raw %}` blocks around literal Tera syntax in Markdown.
- Use the existing injects for integrations that fit them. Check the includes
  in the target layout because the legacy and RMS layouts have separate wrappers.
  In particular, preserve the analytics injects and existing tracked CTA classes.

## Lism and design

- Start with the corresponding Stitch screen when there is one. Keep its
  composition, main sections, and actions. Simplify layout rules with native
  primitives and tokens. Record intentional visual or functional departures
  in the rebrand guide.
- Check the pinned Lism CSS before using a class. Prefer native primitives,
  traits, and property classes, such as `l--stack`, `l--cluster`,
  `l--autoColumns`, `l--withSide`, `l--frame`, and `-ta:right`.
  For a 16:9 frame use `-ar:16/9`. Apply `is--wrapper` to the parent and
  `has--gutter` to its inner container so gutters count inside the width.
- Use `static/css/theme.css` for shared tokens and typography, `blocks.css` for
  reusable basic components, and `site.css` for shared regions. Reserve a page
  stylesheet for rules specific to that page. Prefer the existing scale and
  trace brand values to the Stitch config or screens.
- Reserve `b--` and `@layer lism-block` for self-contained reusable building
  blocks such as `b--btn`. Use `c--` and `@layer lism-custom` for custom regions
  and rules that need local selectors, responsive behavior, or state. Skip
  custom classes that duplicate semantics already supplied by HTML, an ID, or
  a native utility. Use camelCase, one underscore for a referenced element, and
  two hyphens for modifiers. Express interactive state with HTML or ARIA.
- Prefer intrinsic wrapping. Lism 1.1.0's responsive property classes use an
  `is--container` ancestor and thresholds of 480, 800, and 1120 CSS px.
  Use viewport queries for viewport-dependent controls, such as the site menu.
  Verify both sides of the relevant layout change.
- Keep a single H1, visible keyboard focus, meaningful link names, and real
  destinations. “Quero participar” uses `extra.contact.whatsapp_url` everywhere.
  The RMS header omits the dedicated partner button. A project proposal is a
  separate email action, and project cards use the actual project permalink.
- Prefer the existing local RMS photos. For equal-height card imagery, use
  Zola's `resize_image` with `op="fill"` and matching frame proportions and pass
  the generated dimensions to the `img`. The Home's cards use 752 × 423 WebP in
  a 16:9 frame. Keep originals in `static/images/` and generated images out of Git.

## Content and CMS

- The Home takes copy and photo paths from `extra.home`; partner data lives in
  `content/data/partners.toml`. Institutional pages use Markdown. The hidden
  `content/pages/_index.md` sets the legacy default, so pages opt into
  `institutional.html` individually. Use `page.toc` and Zola heading IDs for
  the new sumário.
- Team group headings and descriptions live in `content/pages/equipe.md`.
  Match each group ID to its key in `content/data/team.toml`. Empty groups
  are omitted and the CMS continues to manage the member profiles.
- Projects and Events are sections with one Markdown file per item. Projects
  sort by `weight`, Events by `date`. Events shows ten items per page.
  Preserve front matter, draft behavior, and existing routes when changing
  templates. Check the detail CTA fields documented in the rebrand guide
  against the CMS fields before changing how links are rendered.
- Notion sync is implemented in Python under `scripts/sync_notion/`, with
  `scripts/run_sync.sh` as the local entry point. It writes to `content/projects/`
  and `content/events/`. Editing through Sveltia at `static/admin/` is also supported.
  Its schema covers those collections and the team file at `content/data/team.toml`.
  Keep credentials in the environment or ignored `.env`. See `.env.example` for
  the variable names. Check `tests/` when modifying sync behavior.

## Validation and Git

- Run `zola build` and `zola check --skip-external-links` for Lism changes.
  Use the user's existing Zola server with Browse MCP for visual checks when
  available. Ask the user to run `zola serve` if needed. Agents do not start it.
- Verify narrow and wide layouts, keyboard access, key destinations, and any
  applicable state such as an empty list or no upcoming events. Check the pinned
  stylesheet's native classes and the browser's rendered layout.
- For changes to legacy Tailwind styles, edit `static/app.css` and run
  `bun run build` before `zola build`. `static/main.css` is tracked generated CSS.
  `scripts/build.sh` and the GitHub Pages workflow still run both builds. The
  Home and other migrated routes need only Zola to build.
- Follow `.oxfmtrc.json` and preserve unrelated worktree changes. Never commit
  automatically. Suggest a commit message and wait for the user's approval.
  Keep unrelated changes in separate commits when appropriate.
- Never deploy automatically. The user runs `./scripts/deploy.sh` when ready.
