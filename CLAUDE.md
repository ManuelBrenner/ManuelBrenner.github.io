# Personal website of Manuel Brenner

Jekyll site built on the al-folio v1 starter (theme code lives in pinned `al_*` gems, see `Gemfile`).
Published at https://manuelbrenner.github.io by `.github/workflows/deploy.yml`, which builds `main` and pushes to `gh-pages`.

- `baseurl` must stay empty (user site). The upstream al-folio docs in `docs/` assume `/al-folio`; ignore that.
- Content lives in: `_pages/` (about, publications, cv, code, writing), `_bibliography/papers.bib`, `_data/cv.yml`, `_data/socials.yml`, `_data/repositories.yml`, `_news/`.
- Publications: `status = {published|preprint}` splits the publications page; the `note` field holds the visible one-paragraph summary; `selected = {true}` puts a paper on the home page.
- `_pages/cv.html` is a custom page driven by `_data/cv.yml` (it does not use the al_folio_cv plugin layout). Privacy switches are at the top of `_data/cv.yml`.
- `assets/css/main.scss` shadows the gem's main.scss to set the teal accent; keep it in sync when bumping `al_folio_core`.
- `protect_email: true` obfuscates the email address at build time; never write the address as plain text or a `mailto:` link in pages.
- No local Ruby on the dev machine: changes are verified through the GitHub Actions build.
