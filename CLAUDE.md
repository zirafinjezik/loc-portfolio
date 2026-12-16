# Instructions for Claude

This is a public portfolio site for a localization operations and engineering practice (medical devices and software first, games second). Jekyll on GitHub Pages. The title "Solutions Architect" and "AI" in titles are not used anywhere on the site.

## Adding a case study

1. Create a new file in `_case_studies/` named with a short kebab-case slug, e.g. `mt-engine-eval-mmo.md`.
2. Follow the front matter schema in `_templates/case-study-template.md` exactly. Every field except `tools` is required. Also include a `date:` field (YYYY-MM-DD); the homepage sorts by it.
3. Keep the body to four sections: Context, Problem, What I built, Outcome.
4. `outcome` in the front matter appears on the homepage card. One sentence, measurable if possible.

## Writing style

- Short paragraphs, specific claims, active voice.
- No marketing buzzwords (leverage, seamless, robust, streamline, cutting-edge, innovative, and the like).
- Never invent numbers or results. If the user didn't state a metric, ask or leave it qualitative.
- Anonymize clients under NDA but keep them concrete: "AAA publisher, live-ops title" beats "a client".

## Don't

- Don't edit `_layouts/` or `assets/css/` unless explicitly asked.
- Don't change existing case studies without confirming with the user.
