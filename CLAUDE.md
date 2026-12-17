# homedefensespear.com

Affiliate and review site about spears for home defense. Single static `index.html`, no build step, hosted on GitHub Pages.

Note: the domain is **singular** (`homedefensespear.com`). The old folder name was plural.

## Deploy
- Repo `rousegavin/homedefensespear.com`, Pages serves branch `master` from the root, custom domain in `CNAME`.
- **Pushing to `master` makes the change live** within about a minute. `_config.yml` keeps repo-only files from being served. Everything else you commit is public.

## State
- Affiliate links are placeholders (`https://amzn.to/...`) until Amazon Associates approval comes through.
- Dark theme: background `#0a0a12`, text `#e8e6e3`, Cinzel headings, Source Sans body, JetBrains Mono. Read the `:root` block before restyling.

## Working rules
Same as gavinrouse.com: small edits go straight to `master`, design changes go through a PR, and use Python or the Edit tool, not `sed`, for non-ASCII text.
