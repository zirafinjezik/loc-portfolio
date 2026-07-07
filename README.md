# Localization portfolio

Jekyll site for GitHub Pages. Content is Markdown; each case study is one file.

## Publish

1. Create a GitHub repo named exactly `loc-portfolio` (the `baseurl` in `_config.yml` depends on it).
2. Upload these files to the `main` branch.
3. Repo Settings > Pages > Source: Deploy from a branch > `main` / root.
4. Live at `https://zirafinjezik.github.io/loc-portfolio/` in about a minute.

No build setup needed; GitHub Pages runs Jekyll natively.

## Add a case study

Copy `_templates/case-study-template.md` into `_case_studies/`, rename it to a short slug, fill it in. The homepage list updates automatically. `CLAUDE.md` holds the schema and style rules so entries stay consistent.

## Custom domain later

To serve this at a subdomain of zirafinjezik.hr: add the domain under Settings > Pages, add the CNAME record at the DNS host, and set `baseurl: ""` in `_config.yml`.
