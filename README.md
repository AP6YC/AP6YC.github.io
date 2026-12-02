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
