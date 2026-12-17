# eightlake.com

Brian Regan's personal site. A plain Jekyll site with no theme, published by GitHub Pages.

## How it's published

- GitHub Pages builds the site itself (legacy Jekyll build) from the **`deploy`** branch.
- Workflow: work on `dev` → merge to `main` → merge to `deploy`.
- `CNAME` holds `eightlake.com`. **Do not delete it**, or the domain detaches.
- Other repos with Pages turned on appear under this domain as `eightlake.com/<repo>/`. Don't create folders with those names here.

## Where things live

| To change | Edit |
|---|---|
| Name, role, location, email, links, About text | `_data/settings.yml` |
| Portfolio companies (homepage list and /investments/) | `_data/partners.yml` (keep in sync with service.vc/partners) |
| Career table | `_data/career.yml` |
| Topics and topic pages | `_data/topics.yml`, `_topics/` |
| Content types (writing, research, interviews, demos) | `_data/kinds.yml`; posts go in `_posts/<folder>/` |
| Series | `_data/series.yml` |
| Glossary | `_data/glossary.yml` |
| "Currently" block | `_data/currently.yml` |
| Products built on Fias | `_data/products.yml` (section and menu link appear once it has an entry) |
| Home page layout | `index.html` |
| Header / footer | `_includes/header.html`, `_includes/footer.html` |
| Styles | `assets/site.css` |
| Essays | `_posts/writing/` — URL is `/writing/<file name without date>/` |
| AWS guides (archived) | `_posts/` — each has a fixed `permalink` |

To hide a post without deleting it, add `published: false` to its front matter. The Strake post is hidden this way.

Old addresses (`/contact/`, `/tags/`, `/authors/`, `/admin.html`, `/elements/`, `/page/2/`, `/page/3/`) forward to the home page through `jekyll-redirect-from`.

## Preview locally

GitHub Pages uses the `github-pages` gem, so preview with the same gem:

```sh
cat > /tmp/gp-Gemfile <<'EOF'
source "https://rubygems.org"
gem "github-pages", group: :jekyll_plugins
gem "webrick"
EOF
BUNDLE_GEMFILE=/tmp/gp-Gemfile bundle install
BUNDLE_GEMFILE=/tmp/gp-Gemfile bundle exec jekyll serve
```

Then open http://localhost:4000. Google Analytics only loads in production builds.
