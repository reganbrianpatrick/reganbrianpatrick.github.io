# eightlake.com

Brian Regan's personal site. A plain Jekyll site with no theme, published by GitHub Pages.

## How it's published

- GitHub Pages builds the site itself (legacy Jekyll build) from the **`deploy`** branch.
- Workflow: work on `dev` → merge to `main` → merge to `deploy`.
- `CNAME` holds `eightlake.com`. **Do not delete it**, or the domain detaches.
- Other repos with Pages turned on appear under this domain, for example `eightlake.com/cu-online-training-preview/`. Don't create folders with those names here.

## Where things live

| To change | Edit |
|---|---|
| Name, role, location, email, links, About text | `_data/settings.yml` |
| Portfolio partners | `_data/partners.yml` (keep in sync with service.vc/partners) |
| Career table | `_data/career.yml` |
| Substack posts list | `_data/substack.yml` (add new posts at the top) |
| Products built on Fias | `_data/products.yml` (section and menu link appear once it has an entry) |
| Home page layout | `index.html` |
| Header / footer | `_includes/header.html`, `_includes/footer.html` |
| Styles | `assets/site.css` |
| Guides (blog posts) | `_posts/` — URL is `/<file name without date>` |

To hide a post without deleting it, add `published: false` to its front matter. The Strake post is hidden this way.

Old addresses (`/about/`, `/contact/`, `/tags/`, `/authors/`, `/admin.html`, `/elements/`, `/page/2/`, `/page/3/`) forward to the home page through `jekyll-redirect-from`.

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
