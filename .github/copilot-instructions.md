# Repository Instructions

## Project overview

- This is a personal academic website built with Jekyll 4.3 and the HTML5 UP Forty theme.
- GitHub Pages is the target deployment platform. Keep the site compatible with Jekyll and Liquid on GitHub Pages.
- The repository primarily contains Markdown content, HTML/Liquid layouts and includes, Sass, images, and vendored JavaScript.
- `_config.yml` defines site-wide values such as the title, email, description, tile source/count, plugins, and URL settings.

## Key paths

- `_config.yml`: site settings and global Jekyll configuration.
- `_layouts/`: page-level HTML/Liquid templates.
- `_includes/`: reusable templates for the head, header, menu, tiles, and footer.
- `_posts/`: dated Jekyll posts. Filenames must use `YEAR-MONTH-DAY-title.MARKUP`.
- Top-level `*.md` files: main pages such as About, Research, and Teaching.
- `assets/images/`: site images.
- `assets/css/main.scss`: Sass entry point. Theme styles are in `_sass/`.
- `assets/js/`: vendor scripts and theme JavaScript.

## Content and front matter

- Use YAML front matter at the top of Markdown and landing pages.
- Preserve each page's established `layout`, `title`, `description`, `image`, and `nav-menu` fields unless the requested change explicitly requires otherwise.
- Use `layout: home` for the homepage, `layout: landing` for banner-style pages, and `layout: page` or `layout: post` only when those templates fit the content.
- Set `nav-menu: true` for pages that should appear in the main menu.
- Set `show_tile: false` when a page should not be included in the homepage tile section.
- Homepage tiles are controlled by `_config.yml` (`tiles-source` and `tiles-count`) and `_includes/tiles.html`.
- Keep scholarly and personal details accurate. Do not invent publications, dates, roles, degrees, course details, or links.
- Preserve academic terminology, citation formatting, DOI links, and the owner's existing naming and voice.
- Markdown may contain inline HTML, especially `<dl>`, `<dd>`, `<table>`, and `<span>`. Prefer the existing structure for that page rather than rewriting it wholesale.

## Liquid, URLs, and assets

- Use Jekyll/Liquid URL helpers for site assets and pages:
  - Prefer `{% link assets/images/example.jpg %}` in page content.
  - Prefer `relative_url` or `absolute_url` in templates.
- Do not hard-code `/_site`, `baseurl`, or generated CSS paths.
- Put new images in `assets/images/` and provide meaningful `alt` text.
- Reuse existing assets and theme components before introducing a new dependency or library.
- Do not edit generated `_site/` output or Jekyll cache files. They are ignored by Git.

## Styling

- Make theme style changes in `_sass/` or `assets/css/main.scss`, not in generated CSS.
- Use the existing Sass variables and mixins from `_sass/libs/`.
- Follow the existing Forty breakpoints and component organization.
- Preserve responsive behavior and the existing HTML5 UP structure.
- Maintain keyboard and screen-reader accessibility: use semantic headings, labels, alt text, and `aria-label` for icon-only links.
- Preserve `rel="noopener noreferrer"` on external links that open a new tab.

## HTML and JavaScript conventions

- Keep Jekyll/Liquid output valid and minimally indented consistently with the surrounding file.
- Avoid unnecessary JavaScript for static content. Theme interactions already use jQuery and the vendored scripts in `assets/js/`.
- If JavaScript behavior changes, keep it compatible with the existing no-build-browser setup and test it on both menu/mobile and desktop layouts.

## Dependencies and commands

- Use Ruby/Bundler for Jekyll dependencies:
  - Install dependencies: `bundle install`
  - Build the site: `bundle exec jekyll build`
  - Local preview: `bundle exec jekyll serve`
- If the environment reports a Bundler mismatch, restore the Bundler version declared in `Gemfile.lock` before diagnosing the site.
- Do not add npm tooling or a separate build system unless the task specifically requires it.
- Do not commit `_site/`, `.sass-cache/`, `.jekyll-cache/`, or `.jekyll-metadata/`.

## Validation

- Before finishing a content or template change, run `bundle exec jekyll build`.
- For layout, navigation, Sass, or JavaScript changes, also run `bundle exec jekyll serve` and inspect the affected page in a browser.
- Check desktop and mobile widths and verify:
  - The menu and tile navigation work.
  - Images and Liquid links resolve.
  - YAML/front matter is valid.
  - The Sass/CSS build has no warnings or errors.
- When a visual change is limited to one component, test that page plus a landing page and the homepage.
- Report build or preview failures explicitly; do not report success unless validation completed.
