# PROVIDER · Tools & Demos

A small Jekyll landing page for the PROVIDER research project's standalone HTML applications. No JavaScript framework or custom Jekyll plugin is required.

## Publish on GitHub Pages

In the repository's **Settings → Pages**, select **Deploy from a branch**, choose the publishing branch, and select **/docs**. Push the site changes to that branch. GitHub Pages builds the Jekyll site automatically.

The site is configured for `https://provider-project.github.io`. No custom domain is configured. The classification mapping explorer lives at `/app/kg/classification-mappings.html`.

## Add an application

1. Add a standalone `.html` or `.htm` file anywhere below `docs/app/`. Keep it without YAML front matter so Jekyll copies it unchanged.
2. Push to the publishing branch. The page appears automatically in the catalogue, ordered by file path.
3. Optionally add an entry in `docs/_data/apps.yml` for a readable title, summary, tags, interface language, and preview image. Use the file path relative to `docs/`, without a leading slash, as the key.

```yaml
app/example/index.html:
  title: Example explorer
  description: A short explanation of what visitors can do.
  category: Research tool
  language: English interface
  tags: [Data, Visualization]
  # Optional image path relative to the published site root:
  # image: /assets/images/example.svg
  # image_alt: Description of the preview.
  # image_caption: Preview caption.
```

Without metadata, the catalogue uses the filename and a generic description. Use `listed: false` in a file's metadata to omit helper pages from the catalogue; this does not prevent direct access to them. Only standalone HTML files under `app/` are listed, not assets or pages elsewhere. A directory containing several HTML files creates several cards unless the helper pages are explicitly hidden.

## Preview locally

With Ruby and Bundler installed, run from the repository root:

```sh
bundle install
bundle exec jekyll serve --source docs
```

Open `http://localhost:4000`. To build without starting a server:

```sh
bundle exec jekyll build --source docs
```

## Design and maintenance

- `docs/index.html`: landing page text and sections.
- `docs/_layouts/default.html`: shared header, metadata, and footer.
- `docs/_includes/app-catalogue.html`: automatic discovery and cards.
- `docs/_data/apps.yml`: optional application metadata.
- `docs/assets/css/site.css`: responsive styles using the project's cyan/orange palette.
- `docs/_config.yml`: site URL and project/repository links.

The logo is a local copy of the existing PROVIDER website logo, sourced from <https://projekt-provider.de/wp-content/uploads/2026/01/cropped-PROVIDER_Logo_final_rgb-1.jpg>. The classification illustration is a schematic preview, not a screenshot or a representation of measured data. The landing page loads no third-party fonts, JavaScript, or analytics.

To change domains, update `url` in `_config.yml` and configure the domain in GitHub Pages. If hosting under a path, also set `baseurl` (for example `/tools`). The landing page uses Jekyll URL filters; standalone apps must handle any internal links themselves. Legal and privacy links currently point to the main project website.
