# Mac Studio AI

News blog on LLM technology for Apple Silicon / Mac Studio owners — personal and business. Static HTML, GitHub Pages. No build step.

- **Live:** https://alcyone53.github.io/mac-studio-ai/ (custom domain pending — Porkbun)
- **GitHub:** alcyone53/mac-studio-ai
- **Publish flow:** edit/add HTML → `git add && git commit && git push` from this repo = publish (~30–60s Pages lag). There are no hooks or cron auto-publishing.

## Conventions

- Filenames: kebab-case slugs (`mlx-metal-update.html`).
- **Relative links only** (`about.html`, `./`) — the site lives at a github.io subpath until the custom domain is wired; absolute `/` paths would break there.
- `index.html`: newest week first — add `<div class="digest-date">Week of …</div>` at the top of `<main>` for a new week; never re-date older sections. Each entry is an `article.item` (tag, source line, h2 link, `.summary`, `.take`).
- `article-template.html`: canonical starting point for new entries (dark theme, green accent `#3fb950`; includes table + sources-block styles). Not linked from the homepage.
- Voice rules: plain and direct, jargon explained inline, every claim sourced to a primary source, single-source details flagged or dropped, never invent quotes. Full workflow lives in the Hermes skill `mac-studio-ai-publishing`.

## TODO

- [ ] Wire Porkbun domain: add `CNAME` file with the domain, set it as the GitHub Pages custom domain, point DNS (CNAME → alcyone53.github.io), then update canonical links from github.io URLs to `https://<domain>/…`.
- [ ] Favicon / logo.
- [ ] X profile link + handle in footer/about once confirmed; contact email.