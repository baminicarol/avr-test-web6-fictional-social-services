# AGENTS.md

## What this project is

A deliberately plain static website for a fictional social-services agency ("Harbour Light
Community Services"), used as test data for a 211-directory website scanner. Accuracy of repeated
facts matters more than code sophistication.

## Architecture

- `site/` is the publish directory (set in `netlify.toml`). Eight hand-written HTML pages plus
  `robots.txt`. No framework, bundler, package.json, JavaScript, forms, or external assets. Each
  page has one small inline `<style>` block; layouts are nearly identical across pages.
- `test-key.md` (project root, not published) maps every listing field to its on-site value, page,
  and expected scanner result. Scenario: everything matches.

## Critical conventions

- Any fact that appears on more than one page (phones, email, addresses, hours, eligibility,
  intake, documents, website URL) must be **word-for-word identical** everywhere. Reuse the exact
  sentence; never rephrase, re-punctuate, or change capitalization or spacing.
- Only these contact points may exist: main phone 250-475-6600, site phones 250-598-2147 and
  250-753-9082, email bamin+serviceprovider1@icarol.com, website https://avr-test-web6.netlify.app.
  Never add another phone, email, or address.
- Do not add scripts, trackers, forms, `<base>` tags, meta refresh, or CSS that hides content.
- Editing content? Check `test-key.md` first and keep it in sync with the site.
