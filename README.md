# AP6YC.github.io

Sasha Petrenko's personal static website.

## Commands

Local serve:

```shell
bundle exec jekyll serve
```

Use the Ruby version in `.ruby-version` and run `bundle install` before the
first build. CI uses the same Ruby version and `Gemfile.lock` dependencies.

## Routing and deployment

- `index.md` owns `/`.
- `posts/index.html` owns `/posts/`, with five posts per page and subsequent
  pages at `/posts/page2/`, `/posts/page3/`, etc. Keep this file as HTML and
  do not add a `permalink`: Jekyll pagination depends on its location.
- `/blog/` redirects to `/posts/`. Individual post URLs remain unchanged.
- Categories and tags remain available at `/categories/` and `/tags/`.

The `Build and deploy Jekyll` workflow builds pull requests targeting `main`.
Pushes to `main` also deploy to GitHub Pages; manual runs deploy only when
run on `main`. Pull requests have read-only permissions and do not deploy.
The repository's Pages source must be set to **GitHub Actions**.

To check a production build locally:

```shell
JEKYLL_ENV=production bundle exec jekyll build --trace
```

Track existing files with LFS (after adding to gitattributes):

```shell
git add --renormalize .
```

Font Awesome icons:

- https://fontawesome.com/v5/search?p=3&o=r&m=free&s=solid

## Images

```shell
![Mount Athos (Ἅγιον Ὄρος, the Holy Mountain)](/assets/posts/mountain.jpg "Mount Athos (Ἅγιον Ὄρος, the Holy Mountain)")
*Text!*

{% include image.html url="/assets/posts/mountain.jpg" description="My cat, Robert Downey Jr." %}
```

- SIAM logo: https://www.siam.org/newsroom/logo-guide/

## Logos

<a href="https://www.flaticon.com/free-icons/lambda" title="lambda icons">Lambda icons created by Flat Icons - Flaticon</a>

- https://www.flaticon.com/free-icon/lambda_4509472
- https://www.flaticon.com/free-icon/lambda_4509473
- https://www.flaticon.com/free-icon/lambda_6008188
- https://www.flaticon.com/free-icon/lambda_6170353
- https://www.flaticon.com/free-icon/book_2436729

## Site structure and content

- **Home** (`index.md`): a brief introduction, selected projects, and the three
  newest posts. This is the starting point for new visitors.
- **Projects** (`_pages/projects.md`): an evergreen catalogue of software and
  learning resources. Edit `_data/projects.yml` to update project descriptions,
  contributions, images, and links. Set `featured: true` to feature a project on
  Home; keep the selection to about three entries. Project IDs provide stable
  anchors shared by the landing page and catalogue.
- **Publications** (`_pages/publications.md`): selected journal articles,
  preprints, conference research, and book work. Structured citations are in
  `_data/publications.yml`; conference and book context live in the page.
- **Blog** (`posts/index.html`): the chronological post archive at `/posts/`.
  Categories and tags are accessible here rather than in the main navigation.
- **About / CV** (`_pages/about.md`): the detailed professional profile, with
  research, education, experience, mentoring, talks, and contact information.
  Add verified appointment dates, degree institutions/dates, and further CV
  items here as they become available. The current page is a selected profile,
  not a claim to be a complete CV.

Keep Home focused on orientation and discovery; put career detail in About / CV.
Project and publication pages describe the lasting work, while blog posts tell
its story over time. Existing post URLs are retained when work is featured in
these new sections.
