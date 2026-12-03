# thethumbsupguy.github.io

Jacob Ross's portfolio, served at jacobdross.com (`CNAME`): one static page, `index.html` (Tailwind from the CDN), plus old demos (`space-station-run.html`, `games/`). No build step.

## Deploy

`.github/workflows/pages.yml` uploads the whole repo to GitHub Pages on every push to `main`, with no Jekyll and no exclude list. Every committed file except `.git/` and `.github/` is served (`/CLAUDE.md` and `/.claude/settings.json` included), so a `docs/` file would be a public page too. The workflow runs only on `main`: a PR gets no checks.

## Project memory

Durable facts about this repo (copy conventions, wording limits, decisions) go in this file, by PR, not in auto-memory: auto-memory stays on one machine and never reaches cloud sessions. The repo is public and the site serves this file, so career status, job-search notes and anything said in confidence stay out.

## Copy conventions

The site, LinkedIn and the résumé tell one story; change them together.

- **Title:** the header and meta description say "Senior Software Engineer", the same string as the LinkedIn headline and the résumé title.
- **Detail lives on the résumé.** Older roles (Intel, AngelVision, Darkwater) stay a line or two here.
- **Contract periods** show the client plus "Contract", never the staffing agency. Nike is one title with the sub-line "Contract Jan 2016 – Mar 2017, full-time after. Remote since Mar 2020."
- **Style:** no em-dashes (Jacob: "That's not how I write"); use commas, colons or periods. En-dashes in date ranges are fine. Name standard tech (AWS, Node.js, Jenkins); generalize proprietary architecture and internal tooling, and don't tie systems to specific shipped features. Okta is the one internal vendor named, by Jacob's choice. Impact metrics are welcome when they expose nothing proprietary ("7-week release cycle to under 60 seconds"); no revenue, traffic or internal-architecture numbers.
- **Claims stay at the published wording.** Reuse the sentences already on the site rather than rewording them. A stronger verb is a new claim: ask Jacob first, and ask when his share of something is ambiguous.
  - Tour The Top: decision and direction verbs (lead, direct, ship through the AI-agent workflow), as the entry reads now. Tap to Pay is "verified end to end with live payments", nothing stronger. No fee rates, account ids or customer names.
  - Nike: the asset delivery client SDK is his own build; the Next.js wrapper SDK, if it is ever added, is "Contributed to". Okta stays at SSO over OIDC/OAuth2, as written.

# Scotty — core tier (config-only tiering, 2026-08-29)
@~/.scotty-vault/core/memory/MEMORY.md
